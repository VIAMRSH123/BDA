# BDA — Big Data Analytics Lab Record

Lab record for **Big Data Analytics (23CS6PCBDA)**, B.M.S. College of Engineering, Bengaluru
(Department of CSE, VTU), submitted by Viamrsh Buyyani (1WA23CS039). The cover prints the term as
February 2025 – July 2025.

This repository holds **write-ups, not a runnable source tree**: PDFs, Word documents and a
screenshot. The Java and Python code appears only as printed listings inside the record.

## Files

`1WA23CS039.pdf` is the complete submitted record (35 pages): cover, certificate, index, and
programs 1–10 with commands, code and output screenshots. The other files appear to be the
per-lab working documents (the record is the authoritative version).

| # | Program (from the record's index) | Standalone file |
|---|---|---|
| 1 | MongoDB CRUD operations, shown with Atlas and with the Ubuntu terminal | `Lab 2.pdf` |
| 2 | Cassandra: keyspace `Employee`, table `Employee_Info`, batch insert, update, sort by salary, add a set column `Projects`, 15-second TTL | `Cassandra 1 lab 2.pdf` |
| 3 | Cassandra: keyspace `Library`, counter column, batch insert, counter query, CSV export and import | `Lab 3.pdf` |
| 4 | HDFS commands (minimum 10) | `Lab 5 HDFS and Wordcount.pdf` |
| 5 | WordCount on Hadoop | `Lab 5 HDFS and Wordcount.pdf` |
| 6 | NCDC weather data: (a) average temperature per year, (b) mean and max temperature per month | `LAB6-Avg-MeanMax-Temp.pdf` |
| 7 | MapReduce: top 10 most frequent words, listed alphabetically | `LAB7-TOPN.docx` |
| 8 | Scala: print 1 to 100 with a `for` loop | `LAB8-SCALA-Print(1-100).docx` |
| 9 | Spark RDD + `flatMap` word count; words with count strictly greater than 4 | `LAB9.png` |
| 10 | Spark program that cleans text (whitespace/punctuation, stop words, lemmatization); open-ended question | `LAB10-Spark_Streaming_Program.pdf` |

File names do not always match program numbers (for example `Lab 2.pdf` is program 1 and
`Lab 5 HDFS and Wordcount.pdf` covers programs 4 and 5). They are left as submitted.

## Tools shown in the record

- **MongoDB** — Atlas and the Ubuntu terminal (program 1).
- **Apache Cassandra 4.1.4** via `cqlsh 6.1.0` (CQL spec 3.4.6), single node "Test Cluster" at
  127.0.0.1:9042 (programs 2–3).
- **Hadoop HDFS and YARN**, started with `start-dfs.sh` / `start-yarn.sh`, checked with `jps`;
  `hdfs dfs` commands and `hadoop jar` (programs 4–7).
- **Java MapReduce**:
  - program 5 uses the old `org.apache.hadoop.mapred` API (`WCDriver`, `WCMapper`, `WCReducer`);
  - programs 6 and 7 use the newer `org.apache.hadoop.mapreduce` API: package `temp`
    (`AverageDriver/Mapper/Reducer`), package `meanmax` (`MeanMax*`) and package `samples.topn`
    (`TopNDriver`, `WordCountMapper/Reducer`, `TopNMapper/Reducer`, a two-job chain).
- **Scala and Spark shell** (programs 8–9, shown as screenshots).
- **PySpark + NLTK** (program 10): `SparkSession`, `StopWordsRemover`, and NLTK's
  `WordNetLemmatizer` wrapped in a UDF.

## Notes

- Several labs (3, 6, 7, 8, 9) are screenshots with no text layer, so their output cannot be
  searched or diffed.
- The program 10 listing in the record builds a DataFrame from four hard-coded sentences rather
  than reading a socket stream, although the question asks for a stream on a port. This is noted
  as found; the submission is not altered.
- The NCDC dataset for program 6 is the one linked in the record's index
  (`github.com/tomwhite/hadoop-book`, `input/ncdc/all`).
- The index dates (Jan–Apr 2026) disagree with the cover's 2025 term.

This is submitted coursework, kept unmodified. Backlog of planned documentation work:
[`docs/COMMIT_BACKLOG.md`](docs/COMMIT_BACKLOG.md).
