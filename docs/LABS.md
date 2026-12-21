# Per-lab notes

Notes on what each of the ten programs in the BDA lab record asks for and what the submitted
material shows. Sources: the record `1WA23CS039.pdf` (text layer and page images) and the
standalone working files listed in the [README](../README.md). Nothing here is re-run; everything
is read from the documents. Where a screenshot was too small to read reliably, that is said.

Question wording is copied from the record's index.

## 1. MongoDB CRUD (`Lab 2.pdf`)

- **Asked:** "MongoDB- CRUD Operations Demonstration (Practice and Self Study)".
- **Shown:** queries on database `employee`, collection `employee_info`: `createCollection`,
  `insertMany` of five employees (Emp_Id 120-124), `updateOne` (Emp_Id 121 renamed David, moved
  to ECE), `find().sort({ Salary: 1 })`, `$set` of a `Projects` array per employee, and an
  inserted record (Emp_Id 125) with an `expireAt` field plus
  `createIndex({ expireAt: 1 }, { expireAfterSeconds: 0 })` as the 15-second TTL. The record shows
  the same work in Atlas and in the Ubuntu terminal. Many outputs are screenshots.
- **Concepts:** document model, batch insert, update operators, sort, TTL index.

## 2. Cassandra: Employee (`Cassandra 1 lab 2.pdf`)

- **Asked:** keyspace `Employee`; table `Employee-Info` (Emp_Id primary key, Emp_Name,
  Designation, Date_of_Joining, Salary, Dept_Name); batch insert; update name and department of
  Emp-Id 121; sort by salary; add a `Projects` set column and fill it; a 15-second TTL.
- **Shown:** `cqlsh 6.1.0 | Cassandra 4.1.4 | CQL spec 3.4.6` on "Test Cluster" at 127.0.0.1:9042.
  `CREATE KEYSPACE ... SimpleStrategy, replication_factor 1`, `BEGIN BATCH ... APPLY BATCH` with
  five inserts, an `UPDATE` (121 becomes David / ECE), `ALTER TABLE ... ADD Projects set<text>`,
  and `INSERT ... USING TTL 15` followed by `SELECT TTL(Emp_Name)`.
- **Observation:** the "sort by salary" step is shown as `SELECT * ... ALLOW FILTERING`, and the
  printed rows are not in salary order (Cassandra cannot order by a non-clustering column). This is
  recorded as found.

## 3. Cassandra: Library (`Lab 3.pdf`, image-only, 3 pp)

- **Asked:** keyspace `Library`; `Library-Info` with Stud_Id, a Counter column, Stud_Name,
  Book-Name, Book-Id, Date_of_issue; batch insert; show/increase the counter; show student 112
  took "BDA" 2 times; export to CSV; import a CSV.
- **Shown (viewed):** because a counter column cannot sit in an ordinary table, the work uses two
  tables: `Library_Info` (primary key `(Stud_Id, Book_Id)`) and `Book_Count`
  (`Counter_value counter`, primary key `(Stud_Id, Book_Name)`). A batch inserts Rahul (112, BDA)
  and Anita (113, ML), `UPDATE Book_Count SET Counter_value = Counter_value + 1` runs twice for
  (112, BDA), and `SELECT` shows `counter_value` 2, then 3 after a third update. The CSV export and
  import use `docker exec -it my-cassandra cqlsh -e "COPY Library.Library_Info TO/FROM
  '/tmp/library.csv' WITH HEADER = true;"` with `docker cp` to move the file; each reports 2 rows.
  The last page is the CSV opened in Excel.
- The Cassandra install path visible in the shell is a Windows `apache-cassandra-4.1.10` folder
  with a Docker container, a different setup from program 2.

## 4. HDFS commands (`Lab 5 HDFS and Wordcount.pdf`)

- **Asked:** "Execution of HDFS Commands for interaction with Hadoop Environment. (Minimum 10
  commands to be executed)".
- **Shown:** services started with `./start-dfs.sh`, `./start-yarn.sh`, checked with `jps`. Commands
  used: `hdfs dfs -mkdir`, `-ls`, `-put`, `-cat`, `-copyFromLocal`, `-get`, `-getmerge`,
  `-copyToLocal`, `hadoop fs -mv`, `hadoop fs -cp`. The test file is five lines starting "hi how
  are you".

## 5. WordCount (`Lab 5 HDFS and Wordcount.pdf`; code in the record)

- **Asked:** "Implement Wordcount program on Hadoop framework".
- **Shown:** `WCDriver`, `WCMapper`, `WCReducer` on the old `org.apache.hadoop.mapred` API, packed
  into `wordcount.jar`. Run with `hadoop jar ... WCDriver /inputbda/sample.txt /outputbda`.
  Output: are 1, brother 1, family 1, hi 1, how 5, is 4, job 1, sister 1, you 1, your 4. The
  working file also shows a first run failing with "JAR does not exist", then the jar being found.

## 6. NCDC weather (`LAB6-Avg-MeanMax-Temp.pdf`, image-only, 2 pp; code in the record)

- **Asked:** from the NCDC data in `tomwhite/hadoop-book` (a) average temperature per year, (b)
  mean max temperature per month.
- **Code (record):** package `temp` (`AverageDriver/Mapper/Reducer`): year from characters 15-19,
  temperature from 87-92, kept if not 9999 and quality matches `[01459]`, reducer outputs the
  integer mean. Package `meanmax` (`MeanMax*`): month from 19-21, reducer writes
  `mean=<int> max=<int>`. Integer division is used, so means are truncated.
- **Shown (viewed):** page 1 runs `hadoop jar` with `AverageDriver` against `/weather` into
  `/avgoutput`; a Java class-file-version exception appears before the run that completes. Page 2
  is headed MEANMAX, runs the `meanmax` job and ends with `hdfs dfs -cat` of the part file listing
  month keys 01 to 12 with values. The console text is too small at page resolution to transcribe
  the numbers, so they are not copied here.

## 7. Top 10 words (`LAB7-TOPN.docx`; code in the record)

- **Asked:** sort content alphabetically, listing only the top 10 most frequent words.
- **Code (record):** package `samples.topn`, a two-job chain. Job 1 is word count (lower-cases,
  replaces punctuation with spaces). Job 2 swaps to count to word, and `TopNReducer` keeps the ten
  highest counts in a descending `TreeMap`, then sorts those ten alphabetically in `cleanup`.
- **Shown (viewed):** the DOCX has three screenshots. The one showing the run builds `TopN.jar`
  containing `TopN`, `TopNCombiner`, `TopNMapper`, `TopNReducer` and `utils/MiscUtils`, which is
  **not** the `samples.topn` layout printed in the record. One run fails with
  `FileAlreadyExistsException` for `/topnoutput`; the following `-cat` lists how 5, your 4, is 4,
  and brother, are, hi, sister, family, you, job at 1. That output is in count order, not
  alphabetical. Both points are recorded as found.

## 8. Scala 1 to 100 (`LAB8-SCALA-Print(1-100).docx`)

- **Asked:** print 1 to 100 with a `for` loop.
- **Shown (viewed):** `scala -version` reports Scala code runner 2.12.18, `nano PrintNumbers.scala`,
  `scala PrintNumbers.scala`, then 1 to 100 one per line. The source is not visible in the images.

## 9. Spark RDD + flatMap (`LAB9.png`)

- **Asked:** count how often each word appears and list words with count strictly greater than 4.
- **Shown:** a spark-shell session; counts spark 6, hello 4, java 3, python 2, world 1; the filter
  `_._2 > 4` keeps `(spark,6)`.

## 10. Spark text-cleaning stream (`LAB10-Spark_Streaming_Program.pdf`, image-only, 2 pp)

- **Asked:** receive text on a port, clean it (whitespace, stop words, lemmatization), print it.
- **Shown (viewed):** two different programs exist. The standalone PDF is a **Scala** spark-shell
  session (Spark 4.1.1, Scala 2.13.17) reading `readStream.format("socket")` on localhost:9999,
  lower-casing, stripping punctuation, dropping a short stop-word list, naively trimming `ing`/`ed`
  suffixes, and writing to the console sink. A PowerShell TCP listener on port 9999 supplies the
  input sentences, and batches print such as "he walk talk teacher". The **record** instead prints
  a PySpark + NLTK listing over four hard-coded sentences (no socket). The two do not match.
