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

### Retrieve cryptocurrencies in a paginated fashion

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

## Case Studies

_TODO: Detail a few pragmatic case studies_