# Issue #2019: `_name` and `boost` lost during query rewrites

**Upstream:** [opensearch-project/neural-search#2019](https://github.com/opensearch-project/neural-search/issues/2019)
**Type:** Bug
**Reported against:** OpenSearch 3.8.0

## Summary

The `neural` query accepts a `_name`, but a search hit does not report that name in `matched_queries`. For example, a named `neural` query is expected to add its name (and, with `include_named_queries_score=true`, its score) to the hit, but the response omits `matched_queries`. Wrapping the query in a named `bool` is a reported workaround.

The reporter suspects the name is parsed and stored by `NeuralQueryBuilder`, then lost when the query is rewritten into a `NeuralKNNQueryBuilder` or `KNNQueryBuilder`. A maintainer confirmed the bug and noted that `boost` is also dropped in rewrite paths involving `KnnBuilder`, `NeuralQueryBuilder`, and `NeuralSparseQueryBuilder`. The issue comment recommends propagating both properties through every applicable rewrite path. It also suggests using the OpenSearch API specification to validate consistency between query definitions and their builders.

## Expected behavior

Rewritten neural and KNN queries preserve the original query name and boost. Named queries should therefore be discoverable in `matched_queries`, with scores when requested, and boost should continue to affect scoring as specified by OpenSearch query semantics.

## Suspected cause and reported locations

The issue points to `NeuralQueryBuilder.Builder#build` and `NeuralQueryBuilder#createKNNQueryBuilder`: the source builder retains `_name`, while a generated query builder may be constructed without carrying the name forward. The maintainer's follow-up broadens investigation to `KnnBuilder` and `NeuralSparseQueryBuilder`, so the fix must account for all rewrite branches rather than just the reported neural dense path.

## Reproduction outline

Run a `neural` query inside a `bool` clause with `_name: "neural"` and request `include_named_queries_score=true`. The matching hit is returned, but `matched_queries` is absent. The issue reports that naming an enclosing `bool` does show that wrapper's name.

## Fix scope to investigate

- Trace where `_name` and `boost` are parsed, stored, copied, and emitted across neural, neural sparse, and KNN query rewrite paths.
- Preserve the properties on each generated query builder, including alternate branches and early-return paths.
- Add regression coverage for named queries and boost preservation at the builder rewrite level and, if existing test infrastructure supports it, at search-response/scoring level.
- Compare affected query builders with the OpenSearch API specification for `_name` and `boost` consistency, as suggested in the issue.

## Code investigation — 2026-12-05

Investigated branch `name-and-boost` at commit `c9c5864`. This section records static code analysis, including inspection of the locally cached OpenSearch and k-NN 3.10 snapshot bytecode. The checkout currently defaults to OpenSearch 3.11.0-SNAPSHOT; the cached dependencies are supporting evidence, not a verified build of that configuration. OpenSearch's 3.8 source was also checked for the reported version's base rewrite behavior. No implementation or test files were changed, and no tests or live searches were run.

### The initial rewrite diagnosis needs qualification

Parsing does retain both properties. `NeuralQueryBuilder.parseQueryParams` reads `_name` and `boost` at lines 644–647, and `Builder.build` applies both at lines 356–357. `NeuralSparseQueryBuilder.parseQueryParams` likewise retains both at lines 368–371.

The public `AbstractQueryBuilder.rewrite(...)` calls `doRewrite(...)`, then inherits the source name if the returned builder is unnamed and the source boost if the returned builder still has the default boost. Its `toQuery(...)` applies the boost and registers the name with the shard context. This behavior exists in the [OpenSearch 3.8 base builder](https://raw.githubusercontent.com/opensearch-project/OpenSearch/3.8/server/src/main/java/org/opensearch/index/query/AbstractQueryBuilder.java) and was confirmed in the cached 3.10 dependency.

Consequently, a missing explicit copy inside `doRewrite(...)` is not sufficient evidence that the production rewrite loses these properties:

| Path | Local construction | Result through public `rewrite(...)` |
| --- | --- | --- |
| Dense inference copy: `NeuralQueryBuilder.createNeuralQueryBuilder`, lines 983–1011 | Creates a new neural builder without explicitly copying name/boost | Base class inherits both onto the returned builder. |
| Dense final rewrite: `NeuralQueryBuilder.createKNNQueryBuilder`, lines 949–979 | Creates a `NeuralKNNQueryBuilder` or, for older clusters, a `KNNQueryBuilder` | Base class inherits both onto the returned builder. For `NeuralKNNQueryBuilder`, this is the outer wrapper. |
| Semantic dense/sparse: `NeuralQueryBuilder.rewriteQueryForSemanticField`, lines 782–846 | Returns a dense/sparse builder, optionally inside `NestedQueryBuilder` | Base class inherits both onto the returned outermost builder. |
| Sparse inference: `NeuralSparseQueryBuilder.doRewrite`, lines 412–439 | Creates a sparse builder without explicitly copying name/boost | Base class inherits both. Raw-token and analyzer paths return the existing builder. |
| Inner KNN rewrite: `NeuralKNNQueryBuilder.doRewrite`, lines 384–389 | Wraps a changed inner KNN builder in a new wrapper | The public rewrite preserves outer metadata; the cached k-NN implementation also preserves its own metadata when rebuilding. |

The maintainer's `KnnBuilder` reference concerns KNN construction in this flow; there is no separate `KnnBuilder` class in this checkout. Both the dense and sparse locations mentioned in the discussion were examined.

### Concrete defect found: metadata changes owners during transport

`NeuralKNNQueryBuilder` stores query metadata at two possible levels: on itself, through `AbstractQueryBuilder`, and on its inner `KNNQueryBuilder`. Its transport writer and reader disagree about which level owns that metadata:

1. Inherited `AbstractQueryBuilder.writeTo(...)` writes the **outer wrapper's** boost and name first.
2. `NeuralKNNQueryBuilder.doWriteTo(...)`, lines 314–318, writes the inner KNN payload through `KNNQueryBuilderParser.streamOutput(...)`. That helper does not write the inner builder's boost/name header.
3. `NeuralKNNQueryBuilder(StreamInput)`, lines 329–335, does not call `super(in)`. Instead it calls `new KNNQueryBuilder(in)`, whose superclass constructor consumes the header into the **inner builder**. The outer wrapper remains unnamed with boost `1.0`.
4. If that deserialized wrapper is serialized again, the writer emits its default outer metadata and omits the nondefault inner metadata. The name and boost are then lost.

For a normally rewritten neural query, the state follows this sequence directly from the read/write code:

| State | Outer name / boost | Inner KNN name / boost |
| --- | --- | --- |
| Before transport | `"neural"` / `2.0` | `null` / `1.0` |
| After one write/read cycle | `null` / `1.0` | `"neural"` / `2.0` |
| After a second write/read cycle | `null` / `1.0` | `null` / `1.0` |

The first cycle can still execute with the intended properties: `NeuralKNNQueryBuilder.doToQuery`, lines 400–402, calls the inner builder's public `toQuery(...)`, which applies/registers them. The second cycle loses them before query conversion. If metadata is already only on the inner builder, the next cycle is enough to lose it.

This is a concrete code-level mechanism for losing both properties. Once the name is absent from both builders, neither registers it, and the fetch phase has no corresponding named query to report. [OpenSearch's matched-query fetch code](https://raw.githubusercontent.com/opensearch-project/OpenSearch/3.8/server/src/main/java/org/opensearch/search/fetch/subphase/MatchedQueriesPhase.java) reads the names registered in the parsed query.

**Limit:** this investigation has not established that the original issue's single `bool` + `neural` request undergoes two serialization cycles. The transport defect is supported by static analysis, but identifying it as the cause of that exact reported response requires a reproduction or a trace of that request's execution path. The report does not include enough cluster or request-processing detail to establish that link from code inspection alone.

### Related rendering defect has already been addressed in this checkout

Before commit `3f98170` (PR #2074), `NeuralKNNQueryBuilder.doXContent` rendered only the inner KNN builder. Metadata copied onto the wrapper by core rewrite was therefore missing from the rendered query. That commit added the handling now at lines 354–373, including the effective boost and name. Its commit message explicitly mentions preserving a named neural query's `matched_queries` entry inside a container leg in fused hybrid searches.

That existing change addresses rendering and the related fused-hybrid path. It does not change the transport writer or constructor described above. The original issue's reproduction does not use a hybrid query, so this is related history rather than a demonstrated explanation for that reproduction.

### Sparse two-phase copying does not independently prove boost loss

Both `NeuralQueryBuilder.prepareTwoPhaseQuery` (lines 1316–1323) and `NeuralSparseQueryBuilder.prepareTwoPhaseQuery` (lines 207–216) copy the name without directly copying the boost. However, their production caller, `NeuralSparseTwoPhaseProcessor`, calculates the accumulated boost at line 211 and assigns it to the copied query at lines 146–148. These omissions therefore do not by themselves establish that two-phase search drops the user's boost.

### Existing coverage and implications for a later fix

- Dense and sparse rewrite tests commonly call protected `doRewrite(...)` directly, bypassing the base class's metadata inheritance. Those calls must be distinguished from the production `rewrite(...)` contract when interpreting a failing assertion.
- `NeuralKNNQueryBuilderTests.assertRendersAsAfterATransportRoundTrip`, lines 387–404, explicitly checks that a single transport cycle moves the wrapper's name/boost onto the inner builder. It does not check a second cycle.
- Parsing coverage already checks the original neural and sparse builders' metadata; parsing is not the loss point identified here.
- A later fix needs consistent ownership of name/boost across transport and rewriting. Copying boost onto both wrapper and inner query without accounting for their execution would multiply it twice. Chunked semantic queries also require care because metadata currently belongs to the outer nested query.

The strongest finding is the inconsistent metadata ownership in `NeuralKNNQueryBuilder` transport serialization. The broader claim that every omitted name/boost copy in a rewrite factory causes a production bug is not supported by the base rewrite behavior.

## Metadata ownership and proposed constructor fix

### Why the metadata exists in two objects

The current implementation composes two complete query builders:

```text
NeuralKNNQueryBuilder extends AbstractQueryBuilder
    contains KNNQueryBuilder extends AbstractQueryBuilder
```

`KNNQueryBuilder` supports standalone KNN queries, so it inherits its own `queryName`, `boost`, serialization, and query conversion behavior. `NeuralKNNQueryBuilder` wraps that complete builder to reuse its KNN behavior and attach neural information such as `originalQueryText`. Since the wrapper also extends `AbstractQueryBuilder`, both objects inherit separate metadata storage.

For the normal neural-to-KNN rewrite, there should be one authoritative name and boost. The proposed ownership rule is:

| Object | Responsibility | Metadata state |
| --- | --- | --- |
| Outer `NeuralKNNQueryBuilder` | Own the neural query's name and boost | Original `_name` and `boost` |
| Inner `KNNQueryBuilder` | Supply KNN fields and query behavior | Name `null`, boost `DEFAULT_BOOST` (`1.0`) |

The wrapper already inherits the `queryName()` and `boost()` getters and their setters. These methods are `final`, so adding delegating overrides like `k()` or `fieldName()` is not possible. Adding duplicate fields would create additional state without changing the inherited serialization and query conversion behavior. Adding options to the nested `Builder` class could make construction more convenient, but would not repair deserialization.

### Proposed change to the deserialization constructor

Keep the existing KNN reader, then restore the ownership rule immediately after it reads the query:

1. Construct the inner query with `new KNNQueryBuilder(in)`, as today.
2. Transfer its name and boost to the wrapper through the inherited setters. The header was written from the wrapper's fields, so these values belong to the wrapper.
3. Reset the inner query's name to `null` and boost to `DEFAULT_BOOST`.
4. Continue reading `originalQueryText` with the existing version check.

After every serialization cycle, a query named `"neural"` with boost `2.0` would retain that metadata on the outer wrapper, while the inner builder would remain unnamed with boost `1.0`. Subsequent writes would therefore emit the original metadata again.

Resetting the inner boost is essential: the inner builder's public `toQuery(...)` and the wrapper's public `toQuery(...)` each apply their own boost. Leaving `2.0` on both would produce an effective boost of `4.0`.

This proposal preserves the existing byte layout and keeps the KNN reader introduced by the radial-search fix in commit `ee46c9b` (PR #1393). Simply adding `super(in)` before the current `new KNNQueryBuilder(in)` would consume the metadata header twice and misread the stream.

### Validation status before implementation

At this stage, the constructor change was still a proposal. A unit regression test, `NeuralKNNQueryBuilderTests.testSerialization_whenNamedAndBoosted_thenPreservesQueryAcrossTwoRoundTrips`, was added to check the effective query after each of two serialization cycles. The initial Gradle runs did not reach test execution: the offline run lacked snapshot dependencies, and the online run encountered a snapshot dependency download timeout. The user then ran the test locally.

If the constructor change is implemented, the existing single-cycle helper's assertions must also be updated to expect metadata on the wrapper and defaults on the inner builder. The link between the serialization defect and the original issue's exact HTTP request remains unverified.

## Constructor change implemented — 2026-12-05

The saved unit test report confirms the baseline defect: after transport round trip 2, the expected `_name: "neural"` was absent and boost had changed from `2.0` to `1.0`.

`NeuralKNNQueryBuilder(StreamInput)` now transfers the name and boost read by `KNNQueryBuilder(in)` back to the wrapper, then resets the inner builder's metadata to defaults. The stream layout, KNN payload reader, and version check for `originalQueryText` are preserved.

Constructor Javadoc explains the metadata ownership, the reason for resetting the inner boost, and why adding `super(in)` before the KNN reader would consume the header twice. The rendering Javadoc now describes the corrected ownership after transport. The existing single-cycle test helper now asserts that metadata stays on the wrapper and that the inner builder has default metadata; the two-cycle regression test continues to check the effective query.

Validation: all 17 tests in `NeuralKNNQueryBuilderTests` passed with JDK 25 and the cached OpenSearch 3.11 snapshot dependencies, including the two-cycle regression and the existing radial-search serialization cases. The run used capped heaps and one Gradle worker, with native compilation excluded and no OpenSearch node started. `git diff --check` also passed. Reproduction of the original issue's exact HTTP request remains unverified.

## Search-response regression coverage — 2026-12-07

### Existing integration tests to reuse

The project already has REST integration tests that provide the required fixtures and assertions:

| Existing test | Relevant coverage |
| --- | --- |
| `NeuralQueryIT.testQueryWithBoostAndImageQueryAndRadialQuery` | Deploys a model, indexes a vector, runs neural radial queries, and checks boosted hit scores. |
| `HybridQueryFusedModeMatchedQueriesIT.testFusedHybrid_topOnly_includeNamedQueriesScore_matchesClassic` | Passes `include_named_queries_score=true` as a URL parameter and checks the returned name-to-score object. |
| `HybridQueryFusedModeKnnTailIT.testFusedKnnTail_whenAnnLegIsNamed_thenTheMaterializedSubstituteKeepsTheName` | Checks that a KNN query's name reaches each applicable hit's `matched_queries`. |
| `NeuralSparseQueryIT.testBasicQueryUsingQueryText` | Runs sparse inference and checks that boost affects the expected hit score. |

`BaseNeuralSearchIT.search` already accepts additional REST request parameters. Its model, index, inference, and document helpers can also be reused. `integTest` starts an OpenSearch test cluster with the required plugins; Docker is not required for this task. The CI workflow runs the integration suite on both single-node and three-node clusters.

### One integration test added

Added `NeuralQueryIT.testBooleanNeuralQuery_whenNamedAndBoosted_thenPreservesNameAndScore` in `src/test/java/org/opensearch/neuralsearch/query/NeuralQueryIT.java`.

The test deploys the existing small dense model once and indexes the vector it produces for the test query text. Searching for that same text gives an unboosted L2 similarity score of `1.0`, providing a direct scoring expectation. The request follows the reported shape: an unnamed `bool.must` containing a `neural` query with `_name: "neural"`, `min_score: 0.83`, and `include_named_queries_score=true` supplied as a URL parameter.

Within this single test method, the query runs with boost `1.0` and then `2.0`. Each response must return the indexed document, report exactly the name `"neural"`, and return the expected score (`1.0` or `2.0`) in both `_score` and `matched_queries["neural"]`. These assertions detect missing names, lost boosts, and boosts applied twice. The test exercises the normal REST search pipeline without forcing extra serialization cycles. It adds dense search-response coverage; no additional sparse or KNN integration tests were added in this change.

### Execution and interpretation

The new integration test has not been run as part of this change. The user separately reported that `NeuralQueryBuilderRewriteTests.testRewrite_whenQueryNameAndBoostSet_v3_0_0_thenPreserveQueryNameAndBoost` passes; that unit test covers the public rewrite contract without deserialization.

Run the new integration test on a machine capable of hosting the test cluster, or through CI:

```bash
./gradlew integTest \
  --tests 'org.opensearch.neuralsearch.query.NeuralQueryIT.testBooleanNeuralQuery_whenNamedAndBoosted_thenPreservesNameAndScore' \
  --no-daemon --max-workers=1
```

To establish that the constructor change resolves the reported search failure, run the same integration test with the original constructor and with the fixed constructor, keeping other code and test settings identical. A failure before the fix and success afterward would connect the confirmed transport defect to the user-visible response. If both versions pass, this request has not reproduced the constructor defect, and its relationship to the original issue remains unverified. The existing two-cycle unit test remains the direct regression test for that transport defect.
