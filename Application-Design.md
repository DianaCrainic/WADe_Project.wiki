# Architecture

## Description

The application architecture is based on microservices, with two microservices: _**Cryptocurrencies service**_ and _**News service**_.

1. _**Cryptocurrencies service**_  is a service whose responsibility is to manage cryptocurrencies. It consists of an [AWS Lambda](https://aws.amazon.com/lambda/) function that performs various SPARQL queries (e.g. `SELECT`, `INSERT`, `DELETE`) on an [Amazon Neptune](https://aws.amazon.com/neptune/) database. The database contains RDF triples that model knowledge about existing cryptocurrencies and their (meta-)data. These RDF triples are loaded into the database through [Amazon Neptune Bulk Loader](https://docs.aws.amazon.com/neptune/latest/userguide/bulk-load.html) (an external file uploaded to an [Amazon S3](https://aws.amazon.com/s3/) bucket will be loaded). Both the lambda function and the database runs within the same VPC (security reasons).
2. _**News service**_ is a service whose responsibility is to manage news about cryptocurrencies. It consists of an [AWS Lambda](https://aws.amazon.com/lambda/) function that performs various SPARQL queries (e.g. `SELECT`, `INSERT`, `DELETE`) on an [Amazon Neptune](https://aws.amazon.com/neptune/) database, like _**Cryptocurrencies service**_. The database contains RDF triples that model knowledge about crypto news. Both the lambda function and the database runs within the same VPC (security reasons).

The execution of the lambda functions associated with the microservices is triggered by calling the GraphQL API provided by [AWS AppSync](https://aws.amazon.com/appsync/). Depending on the query or mutation that was called, the lambda function of the corresponding microservice will be executed. See [GraphQL API: Schema](https://github.com/DianaCrainic/WADe_Project/wiki/GraphQL-API#schema) for the schema structure of the GraphQL API.

A React client will call the GraphQL API and display the received data in a Single Page Application. An [Amazon S3](https://aws.amazon.com/s3/) bucket is used to store the static files built from the React application. The bucket is enabled for static hosting and is made public so the files can be accessed by the website endpoint. The website is served through an [Amazon CloudFront](https://aws.amazon.com/cloudfront/) distribution (a content delivery network (CDN) service built for high performance, security, and developer convenience). 

The access to the application's features is controlled using [Amazon Cognito](https://aws.amazon.com/cognito/). See [Application-Design: Users & Use Cases](https://github.com/DianaCrainic/WADe_Project/wiki/Application-Design#users--use-cases) to learn more about the user types of the application as well as the features they can access.

## High-level diagram

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/architecture/Architecture.png|alt=Architecture]]

***

# Main Modules

## C4 Diagrams

### Level 1

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/c4/C4_diagram-Level1.png|alt=C4DiagramLevel2]]

### Level 2

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/c4/C4_diagram-Level2.png|alt=C4DiagramLevel2]]

### Level 3

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/c4/C4_diagram-Level3.png|alt=C4DiagramLevel3]]

***

# Users & Use Cases

There are 2 types of users: the **unauthenticated user** and the **admin** (which it is an authenticated user with more permissions).
The final user, which in this case is an **unauthenticated user** can:
- visualize the list of the existing cryptocurrencies, action which includes the following:
    - compare 2 desired cryptocurrencies based on various criteria
    - view the volume of the desired cryptocurrency
    - view the relevant news about the desired cryptocurrency
- export the data in the desired format

The **admin** can perform the following actions, in addition to those that the unauthenticated user can do:
- create a new desired cryptocurrency
- update the desired cryptocurrency
- delete the desired cryptocurrency
- create a piece of news about a cryptocurrency
- update a piece of news about a cryptocurrency
- delete a piece of news about a cryptocurrency

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/use-case/UsersUseCaseDiagram.png|alt=UsersUseCaseDiagram]]


***

# I/O Data Formats

## Description

For the Cryptocurrency Service, a file in the format <strong>n-triples</strong> (with extension <em>.nt</em>) is loaded from an Amazon S3 bucket in Amazon Neptune. The lambdas query Neptune using <strong>SPARQL</strong> and receive the result as <strong>RDF</strong> and/or <strong>JSON</strong>. The front-end sends <strong>JSON</strong> with a GraphQL query to AWS AppSync. AppSync then sends the query further, to the corresponding lambda of the operation. The lambda sends back to the client <strong>JSON(-LD)</strong>. The webpage presents to the user data in <strong>JSON-LD</strong>, <strong>RDFa</strong> formats and allows them to export it as a <em>.csv</em> file.

***

# Data/Task Flows

The first data flow diagram describes how a user gets to view data about a cryptocurrency, which was previously created by an admin.

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/data-flow-diagram/DataFlowDiagram1.png|alt=DataFlowDiagram1]]

In the second data flow diagram, it can be depicted the process by which a user gets to read the news associated with a cryptocurrency, news that has been added by an admin.

[[https://github.com/DianaCrainic/WADe_Project/blob/main/diagrams/data-flow-diagram/DataFlowDiagram2.png|alt=DataFlowDiagram2]]

