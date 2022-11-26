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
    cryptocurrencies(limit: Int, offset: Int): [Cryptocurrency!]!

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

### Retrieve all details about a cryptocurrency with the given id

#### Query

```graphql
query GetAllDetailsAboutCryptocurrency($id: ID!) {
    cryptocurrency(id: $id) {
        id
        symbol
        description
        blockReward
        blockTime
        totalCoins
        source
        website
        protectionScheme {
            id
            description
        }
        distributionScheme {
            id
            description
        }
    }
}
```

#### Variables

```json
{
    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f"
}
```

#### Result

```json
{
    "data": {
        "cryptocurrency": {
            "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
            "symbol": "EDGE",
            "description": "EDGE: A I2P-Centric Gaming Crypto-Currency v.1.0",
            "blockReward": "100",
            "blockTime": 60,
            "totalCoins": "1000000",
            "source": "https://github.com/EDGE-dev/EDGE",
            "website": null,
            "protectionScheme": {
                "id": "D77046ffc-8771-4a19-b23d-2118bbfbd901",
                "description": "Interest"
            },
            "distributionScheme": {
                "id": "Dc10c93fb-f7ec-40cd-a06e-7890686f6ef8",
                "description": "Dissemination via proof of work"
            }
        }
    }
}
```

### Retrieve some details about a cryptocurrency with the given id

#### Query

```graphql
query GetSomeDetailsAboutCryptocurrency($id: ID!) {
    cryptocurrency(id: $id) {
        symbol
        description
        distributionScheme {
            description
        }
    }
}
```

#### Variables

```json
{
    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f"
}
```

#### Result

```json
{
    "data": {
        "cryptocurrency": {
            "symbol": "EDGE",
            "description": "EDGE: A I2P-Centric Gaming Crypto-Currency v.1.0",
            "distributionScheme": {
                "description": "Dissemination via proof of work"
            }
        }
    }
}
```

### Retrieve cryptocurrencies in a paginated mode

#### Query

```graphql
# the first page of 10 cryptocurrencies is displayed by default
query GetPaginatedCryptocurrencies($limit: Int = 10, $offset: Int = 0) {
    cryptocurrencies(limit: $limit, offset: $offset) {
        symbol
        description
    }
}
```

#### Variables
```json
{
    "limit": 2,
    "offset": 2
}
```

#### Result

```json
{
    "data": {
        "cryptocurrencies": [
            {
                "symbol": "FIX",
                "description": "block range coin rewards and 27 million total coins."
            },
            {
                "symbol": "ICE",
                "description": "DoA, relaunched by someone else and dead again."
            }
        ]
    }
}
```

### Create a cryptocurrency

#### Mutation

```graphql
mutation CreateCryptocurrency($cryptocurrency: CreateCryptocurrencyInput!) {
    createCryptocurrency(createCryptocurrencyInput: $cryptocurrency) {
        id
        symbol
        description
    }
}
```

#### Variables

```json
{
    "cryptocurrency": {
        "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
        "symbol": "EDGE",
        "description": "EDGE: A I2P-Centric Gaming Crypto-Currency v.1.0"
    }
}
```

#### Result

```json
{
    "data": {
        "createCryptocurrency": {
            "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
            "symbol": "EDGE",
            "description": "EDGE: A I2P-Centric Gaming Crypto-Currency v.1.0"
        }
    }
}
```

### Update an existing cryptocurrency

#### Mutation

```graphql
mutation UpdateCryptocurrency($cryptocurrency: UpdateCryptocurrencyInput!) {
    updateCryptocurrency(updateCryptocurrencyInput: $cryptocurrency) {
        id
        symbol
        description
    }
}
```

#### Variables

```json
{
    "cryptocurrency": {
        "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
        "description": "New description"
    }
}
```

#### Result

```json
{
    "data": {
        "updateCryptocurrency": {
            "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
            "symbol": "EDGE",
            "description": "New description"
        }
    }
}
```

### Remove an existing cryptocurrency

#### Mutation

```graphql
mutation RemoveCryptocurrency($id: ID!) {
    removeCryptocurrency(id: $id) {
        id
        symbol
    }
}
```

#### Variables

```json
{
    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f"
}
```

#### Result

```json
{
    "data": {
        "removeCryptocurrency": {
            "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
            "symbol": "EDGE"
        }
    }
}
```

### Retrieve the news about a specific cryptocurrency

#### Query

```graphql
query GetNewsAboutCryptocurrency($id: ID!) {
    cryptoNews(cryptocurrencyId: $id) {
        id
        title
        body
        about {
            id
            symbol
        }
    }
}
```

#### Variables

```json
{
    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f"
}
```

#### Result

```json
{
    "data": {
        "cryptoNews": [
            {
                "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5",
                "title": "Crypto news title",
                "body": "Crypto news body",
                "about": [
                    {
                        "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
                        "symbol": "EDGE"
                    }
                ]
            },
            {
                "id": "81f6ad2b-2363-4fae-bc26-c0af072de06f",
                "title": "Breaking news title",
                "body": "Breaking news body",
                "about": [
                    {
                        "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
                        "symbol": "EDGE"
                    }
                ]
            }
        ]
    }
}
```

#### Create a piece of news

#### Mutation

```graphql
mutation CreateCryptoNews($cryptoNews: CreateCryptoNewsInput!) {
    createCryptoNews(createCryptoNewsInput: $cryptoNews) {
        id
        title
        body
        about {
            id
            symbol
        }
    }
}
```

#### Variables

```json
{
    "cryptoNews": {
        "title": "Crypto news title",
        "body": "Crypto news body",
        "about": [
            "D0016a183-ba27-4f55-bb91-25a81e70754f"
        ]
    }
}
```

#### Result

```json
{
    "data": {
        "createCryptoNews": {
            "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5",
            "title": "Crypto news title",
            "body": "Crypto news body",
            "about": [
                {
                    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
                    "symbol": "EDGE"
                }
            ]
        }
    }
}
```

#### Update an existing piece of news

#### Mutation

```graphql
mutation UpdateCryptoNews($cryptoNews: UpdateCryptoNewsInput!) {
    updateCryptoNews(updateCryptoNewsInput: $cryptoNews) {
        id
        title
        body
        about {
            id
            symbol
        }
    }
}
```

#### Variables

```json
{
    "cryptoNews": {
        "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5",
        "title": "New title"
    }
}
```

#### Result

```json
{
    "data": {
        "updateCryptoNews": {
            "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5",
            "title": "New title",
            "body": "Crypto news body",
            "about": [
                {
                    "id": "D0016a183-ba27-4f55-bb91-25a81e70754f",
                    "symbol": "EDGE"
                }
            ]
        }
    }
}
```

#### Remove an existing piece of news

#### Mutation

```graphql
mutation RemoveCryptoNews($id: ID!) {
    removeCryptoNews(id: $id) {
        id
        title
        body
    }
}
```

#### Variables

```json
{
    "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5"
}
```

#### Result

```json
{
    "data": {
        "removeCryptoNews": {
            "id": "643f3c60-30ee-4cbc-ab75-dfd4a3467af5",
            "title": "New title",
            "body": "Crypto news body"
        }
    }
}
```

## Case Studies

_TODO: Detail a few pragmatic case studies_