## Ciprian Daniș

### Design & Architecture
* Created and structured a public GitHub Wiki for recording the project progress.
* Contributed to the technical report: C4 diagrams for levels 1, 2 and 3, data sources, linked data principles, I/O data formats.

### Solution
* `news-service`
  * Implemented get news by cryptocurrency id query, with ordering by date of publishing (`publishedAt` property)
  * Implemented get news by id query (not exported in the schema, but used by mutations)
  * Implemented create news mutation
  * Implemented update news mutation
  * Implemented delete news mutation
  * Implemented get news count query (used for pagination in UI)
* `cryk-ui`
  * Implemented fetching and pagination of news in cryptocurrency details page
  * Created components for handling news service mutations
  * Implemented input validation for create and update news mutations
  * Added sanitization for `title` and `body` fields when creating/updating a new news card
* Technical report
  * Considerations regarding the designed/reused RDF-based knowledge model(s)
  * Pragmatic use of external data/knowledge sources, plus several non-trivial SPARQL queries of interest
* Added new technical report sections and resources to wiki

## Diana-Isabela Crainic

### Design & Architecture
* Created the technical report, designed it, and contributed to the sections: Abstract, Introduction, Used Technologies, Diagrams, and Conclusions.
* Created Use Case Diagram and Data Flow Diagrams.

### Solution
* Initialized the React project `cryk-ui`
* `cryk-ui`
  * Created the Cryptocurrencies, Cryptocurrencies Information, 404 pages
  * Implemented fetching and pagination of cryptocurrencies on the cryptocurrencies page
  * Implemented validations for displaying information on the cryptocurrencies information page
  * Created components for handling cryptocurrency service mutations
  * Implemented input validation for create and update cryptocurrency mutations
  * Integrated delete cryptocurrency mutation in cryptocurrency card
  * Implemented searching on `symbol` field for the Cryptocurrencies page
  * Implemented sorting on `dateFounded` field for the Cryptocurrencies page
  * Implemented date range filtering on `dateFounded` field for the Cryptocurrencies page
* `cryptocurrency-service`
  * Implemented get cryptocurrencies information query
  * Updated the queries for the searching and filtering options
* Technical report
  * Project progress with respect to the initial goals, requirements, and projected outcome
  * User guide of the developed solution

## Ioan Sava

### Design & Architecture
* Designed the service-oriented architecture of the web application to be developed.
* Created the schema for the GraphQL API provided by the project, including various usage examples and pragmatic case studies.
* Contributed to the technical report: architecture and libraries.

### Solution
* Initialized the nodejs services (`cryptocurrency-service` and `news-service`)
* `cryptocurrencies-service` 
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
    * Area Chart containing the historical prices of a cryptocurrency as well as the results of a DCA investment for that cryptocurrency
  * Authentication
* Infrastructure
  * Created an Amazon Lambda Function for `cryptocurrencies-service` that query an Amazon Neptune Database via a SPARQL endpoint
  * Created an Amazon Lambda Function for `news-service` that query an Amazon Neptune Database via a SPARQL endpoint
  * Created an AWS AppSync to expose the GraphQL API (the previously created lambda functions are called behind the scenes)
  * Uploaded the React application in an S3 bucket and hosted the website
  * Served the website through an Amazon CloudFront distribution
  * Implemented authentication through Amazon Cognito
* Technical report
  * Video demonstration
  * Technical aspects concerning the implemented API(s) according to the proposed Web system architecture