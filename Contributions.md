## Ciprian Daniș

* Created and structured a public GitHub Wiki for recording the project progress.
* Contributed to the technical report: C4 diagrams for levels 1, 2 and 3, data sources, linked data principles, I/O data formats.


## Diana-Isabela Crainic

* Created the technical report, designed it, and contributed to the sections: Abstract, Introduction, Used Technologies, Diagrams, and Conclusions.
* Created Use Case Diagram and Data Flow Diagrams.

### Solution
* Initialized the React project `cryk-ui`
* `cryk-ui`
  * Created the Cryptocurrencies page
  * Created the Cryptocurrencies Information page
  * Integrated get cryptocurrency by id query
  * Created pagination on the Cryptocurrencies page
* `cryptocurrency-service`
  * Implemented get cryptocurrencies information query

## Ioan Sava

### Design & Architecture
* Designed the service-oriented architecture of the web application to be developed.
* Created the schema for the GraphQL API provided by the project, including various usage examples and pragmatic case studies.
* Contributed to the technical report: architecture and libraries.

### Solution
* Initialized the nodejs services (`cryptocurrency-service` and `news-service`)
* `cryptocurrency-service` 
  * Implemented get cryptocurrency by id query
  * Implemented get cryptocurrencies query
  * Implemented create cryptocurrency mutation
  * Implemented update cryptocurrency mutation
  * Implemented remove cryptocurrency mutation
* `cryk-ui`
  * Displayed visualizations
    * Pie Chart that includes the distribution of cryptocurrencies by protection scheme
    * Line Chart that includes a timeline with the number of coins founded over time
    * Bar Chart containing the total number of coins for each cryptocurrency on the current page
    * Bar Chart containing the block time for each cryptocurrency on the current page