## HDFS

Project: https://github.com/blaze/hdfs3  
Documentation: http://hdfs3.readthedocs.org/en/latest/

- [x] Create an intuitive Python interface to HDFS that supports efficient, data-local reads and snappy data management.
   - [x] Build packages for libhdfs3
   - [x] Build packages for hdfs3
   - [x] Test basic functionality
   - [ ] Exhaustively test functionality
   - [x] Write basic documentation
   - [ ] Write extensive documentation
   - [x] Use hdfs3 in support of efficient distributed computation
   - [x] Kerberos: Tested with a Kerberized HDFS cluster
   - [ ] Ensure concurrency support
- [x] Explore other options to connect to for libhdfs3, including cython and c-extensions

## S3

- [x] Intuitive Python interface to S3 (already exists with [boto](https://github.com/boto/boto3))
- [ ] Integrate into dask+distributed
  - [x] Read support
  - [ ] Chunked read support
  - [ ] Write support

## Resource Management

Project: https://github.com/blaze/knit  
Documentation: http://knit.readthedocs.org/en/latest/

- [ ] YARN:
   - [x] Distributed shell functionality for launching jobs (e.g., Distributed scheduler/workers)
   - [ ] Log fetching for remote jobs (partially working -- needs UI bits)
   - [x] Resource allocation of containers (e.g., CPU, memory)
   - [ ] Deploy conda environments via YARN job submission 
   - [ ] Kerberos integration
   - [ ] Container restart/dynamic allocation
- [ ] Mesos

Older work with Protobufs: https://github.com/quasiben/py-yarn (work with Auberon Lopez)

## Storage Formats

- [x] Flat files (CSV, JSON, Text):  Support through typical Python libraries (pandas, json, ...)
- [ ] Avro: Support through [fastavro](https://github.com/tebeka/fastavro/) or [cyavro](https://github.com/maxpoint/cyavro)
  - [x] Read support
  - [ ] Write support
- [ ] Parquet