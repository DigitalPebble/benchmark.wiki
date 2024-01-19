
| Run name  | Description | Branch | Lucene version | Average docs indexed per sec | Change relative to baseline (A) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| A | Elasticsearch 7.17.16 | master | 8.11.1 | 46826 | 0% |
| B | Same as A but no replication | master | 8.11.1 | 63137 | +34.83% |
| C | Elasticsearch 8.10.4 | elasticsearch-8 | 9.7.0 | 44084 | -5.85% |
| D | Elasticsearch 8.10.4 - no replication | elasticsearch-8 | 9.7.0 | 62956 | +34.44% |
| E | OpenSearch 2.11.0 | opensearch | 9.7.0 | 50273 | +7.36% |
| F | OpenSearch 2.11.0  - no replication | opensearch | 9.7.0 | 65851 | +40.62% |
| G | OpenSearch 2.11.0  - segment based replication | opensearch | 9.7.0 | 52769 | +12.69% |