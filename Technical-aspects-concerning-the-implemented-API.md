The GraphQL API implemented within the application is provided through [AWS AppSync](https://aws.amazon.com/appsync/), a fully managed GraphQL API layer developed by Amazon Web Services. AppSync allows developers to build GraphQL APIs without much of the usual work; it handles the parsing and resolution of requests as well as connecting to other AWS services like AWS Lambda, NoSQL and SQL data stores, and HTTP APIs to gather backend data for the API.

As far as the current project is concerned, any call to the API determines the invocation of a lambda function (either the function associated with the cryptocurrencies service, or the function associated with the news service) since each query or mutation is connected to a lambda function data source.

The mapping between the lambda function that is called and the operation is the following:

* __*cryptocurrencies-service-lamda*__
  * Queries
    * __cryptocurrency__ - used to retrieve details about a specific cryptocurrency (e.g. symbol, description, total coins)
    * __cryptocurrencies__ - used to retrieve details about multiple cryptocurrencies
    * __cryptocurrenciesInfo__ - used to retrieve additional information about cryptocurrencies (e.g. how many they are)
  * Mutations
    * __createCryptocurrency__ - used to create a new cryptocurrency
    * __updateCryptocurrency__ - used to update an existing cryptocurrency
    * __removeCryptocurrency__ - used to remove a cryptocurrency
* __*news-service-lambda*__
  * Queries
    * __cryptoNews__ - used to retrieve news associated with a cryptocurrency
    * __cryptoNewsInfo__ - used to retrieve additional information about news associated with a cryptocurrency (e.g. how many they are)
  * Mutations
    * __createCryptoNews__ - used to create a new piece of news related to a cryptocurrency
    * __updateCryptoNews__ - used to update an existing piece of news related to a cryptocurrency
    * __removeCryptoNews__ - used to remove a piece of news related to a cryptocurrency

This GraphQL API is called by the React application through [Apollo Client](https://www.apollographql.com/docs/react/) library. Apollo Client is a comprehensive state management library for JavaScript that enables you to manage both local and remote data with GraphQL. Use it to fetch, cache, and modify application data, all while automatically updating your UI.

The React application takes full advantage of the features brought by this library. For example, the cryptocurrencies displayed on an accessed page are cached. Therefore, upon subsequent access to the same page, the cryptocurrencies that will be displayed will not be obtained through a call to the API, but will be retrieved from the cache. Another example which is worth mentioning: the library will automatically call the API to get the updated state of the page when a cryptocurrency is deleted from the current page.