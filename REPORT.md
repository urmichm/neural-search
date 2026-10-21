# Neural query rewrite investigation

## Why the test fails

`testRewrite_whenQueryNameSet_v3_0_0_thenPreserveQueryNameAndBoost` calls `doRewrite(null)`. This calls the rewrite hook directly and bypasses the OpenSearch step that copies `_name` and `boost` onto the returned builder. In the working tree, `NeuralKNNQueryBuilder.Builder.build()` sets both values on the inner `KNNQueryBuilder`. The outer `NeuralKNNQueryBuilder` has its own fields, so its getters return `null` and `1.0f`. The public `rewrite()` method fills those outer fields when they still hold their defaults. [Test call](src/test/java/org/opensearch/neuralsearch/query/NeuralQueryBuilderRewriteTests.java#L269) · [Wrapper construction](src/main/java/org/opensearch/neuralsearch/query/NeuralKNNQueryBuilder.java#L294) · [OpenSearch rewrite](../OpenSearch/server/src/main/java/org/opensearch/index/query/AbstractQueryBuilder.java#L305)

The saved test run stops at the boost assertion before reaching the name assertion. JUnit's two-argument floating-point `assertEquals` throws even when both values are `1.75f`. A three-argument comparison with a delta of `0.0f` would expose the boost mismatch. [Test result](build/test-results/test/TEST-org.opensearch.neuralsearch.query.NeuralQueryBuilderRewriteTests.xml#L5)

## Public rewrite and scoring

The probe compared the working tree with checked-in commit `36bbe41` using the same supplied vector, a mocked 3.0.0 cluster version, and a one-document Lucene index. The unboosted score was `1.0`.

| Path | Wrapper name / boost | Inner name / boost | Lucene score |
| --- | --- | --- | ---: |
| Working tree, `doRewrite()` | `null` / `1.0` | `query-name` / `1.75` | `1.75` |
| Working tree, `rewrite()` | `query-name` / `1.75` | `query-name` / `1.75` | **`3.0625`** |
| Working tree, `rewrite()` after one transport round trip | `null` / `1.0` | `query-name` / `1.75` | `1.75` |
| Checked-in code, `rewrite()` | `query-name` / `1.75` | `null` / `1.0` | `1.75` |

Switching the test to `rewrite()` alone would make the getter assertions pass while hiding a double boost. The inner builder applies `1.75` during Lucene conversion, then the wrapper applies it again. Both levels register the same name, and the wrapper's registration wins in the shard's named-query map. The probe measured `3.0625` for both the hit and the registered named query. [Lucene conversion](src/main/java/org/opensearch/neuralsearch/query/NeuralKNNQueryBuilder.java#L416) · [Boost and registration](../OpenSearch/server/src/main/java/org/opensearch/index/query/AbstractQueryBuilder.java#L140) · [Named-query map](../OpenSearch/server/src/main/java/org/opensearch/index/query/QueryShardContext.java#L393)

## Transport behavior

The writer emits the wrapper's boost and name, followed by the k-NN payload. The reader consumes that header into the inner builder. Values stored only on the inner builder disappear on the first round trip. Values initially on the wrapper survive one round trip and disappear on a second. The second-hop behavior also reproduces on the checked-in code. [Transport implementation](src/main/java/org/opensearch/neuralsearch/query/NeuralKNNQueryBuilder.java#L330) · [Existing round-trip test](src/test/java/org/opensearch/neuralsearch/query/NeuralKNNQueryBuilderTests.java#L387)

## Other rewrite paths and verification scope

The 2.19 fallback returns a plain `KNNQueryBuilder` and carries one copy of the metadata. The working-tree chunked semantic paths place metadata on both the outer nested query and a descendant, so they have the same double-application risk. [2.19 fallback](src/main/java/org/opensearch/neuralsearch/query/NeuralQueryBuilder.java#L970) · [Chunked semantic rewrite](src/main/java/org/opensearch/neuralsearch/query/NeuralQueryBuilder.java#L782)

The unit test isolates metadata placement. The REST regression in issue #2019 concerns whether `matched_queries` appears on the actual hit. That v3.8 REST reproduction remains unverified. All probes ran outside the repository. [Issue #2019](https://github.com/opensearch-project/neural-search/issues/2019)
