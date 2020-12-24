* Java 11
* [Lombok](https://projectlombok.org/)
* [MapStruct](https://mapstruct.org/)
* [JUnit 5](https://junit.org/junit5/)
* [AssertJ](https://joel-costigliola.github.io/assertj/index.html)
  * [AssertJ Assertions Generator](https://joel-costigliola.github.io/assertj/assertj-assertions-generator.html)
* MySQL
* Spring Boot — for JPA
* [FreeMarker](https://freemarker.apache.org/)
* Maven
* [Jackson](https://github.com/FasterXML/jackson) — java objects from/to JSON conversion.
* [Apache POI](https://poi.apache.org/) — export from Java to Excel. Very low-level (we have to export all cells)
* [Zip4j](https://github.com/srikanth-lingala/zip4j) — useful Java library for simply zipping/unzipping files. Used to zip Excel (XLSX) files.
* [AWS EC2](https://aws.amazon.com/ec2/) instance — to execute the data downloading requests
* [AWS S3](https://aws.amazon.com/s3/) — [to host the static web pages](https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html) of the statistics.
* [Chart.js](https://www.chartjs.org/) — JS diagrams on the front-end. 

❗ Technologies of old legacy KgParser:
* [Kefir](https://github.com/dmitry-weirdo/pda-kefir) — we need to get rid of this and replace it with standard libraries. This will also simplify the CI cycle (no need to clone kefir from other GitHub repo).
* [Firebird](https://firebirdsql.org/) — should be replaced with MySQL.