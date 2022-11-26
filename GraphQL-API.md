## Description

_TODO: Add a short description of the GraphQL API_

## Schema

```graphql
# https://doacc.github.io/doacc.xml#ProtectionScheme
type ProtectionScheme {
    id: ID!
    description: String
}

# https://doacc.github.io/doacc.xml#DistributionScheme
type DistributionScheme {
    id: ID!
    description: String
}

# https://doacc.github.io/doacc.xml#Cryptocurrency
type Cryptocurrency {
    id: ID!
    symbol: String!
    description: String
    blockReward: String
    blockTime: Int
    totalCoins: String
    source: String
    website: String
    protectionScheme: ProtectionScheme
    distributionScheme: DistributionScheme
}

input CreateCryptocurrencyInput {
    id: ID!
    symbol: String!
    description: String
    blockReward: String
    blockTime: Int
    totalCoins: String
    source: String
    website: String
    protectionScheme: ProtectionScheme
    distributionScheme: DistributionScheme
}

input UpdateCryptoCurrencyInput {
    id: ID!
    description: String
    blockReward: String
    blockTime: Int
    totalCoins: String
    source: String
    website: String
    protectionScheme: ProtectionScheme
    distributionScheme: DistributionScheme
}

# https://schema.org/NewsArticle
type CryptoNews {
    id: ID!
    title: String!
    body: String # https://schema.org/articleBody
    about: [Cryptocurrency!]!
}

input CreateCryptoNewsInput {
    id: ID!
    title: String!
    body: String!
    about: [Cryptocurrency!]!
}

input UpdateCryptoNewsInput {
    id: ID!
    title: String
    body: String
    about: [Cryptocurrency!]
}

type Query {
    cryptocurrency(id: ID!): Cryptocurrency!
    cryptocurrencies: [Cryptocurrency!]!

    cryptoNews(cryptocurrencyId: ID!): [CryptoNews!]!
}

type Mutation {
    createCryptocurrency(createCryptocurrencyInput: CreateCryptocurrencyInput!): Cryptocurrency!
    updateCryptoCurrency(updateCryptoCurrencyInput: UpdateCryptoCurrencyInput!): Cryptocurrency!
    removeCryptocurrency(id: ID!): Cryptocurrency!

    createCryptoNews(createCryptoNewsInput: CreateCryptoNewsInput!): CryptoNews!
    updateCryptoNews(updateCryptoNewsInput: UpdateCryptoNewsInput!): CryptoNews!
    removeCryptoNews(id: ID!): CryptoNews!
}
```

## Usage Scenarios

_TODO: Describe a few cases in which the API is used and what would that entail_

## Case Studies

_TODO: Detail a few pragmatic case studies_