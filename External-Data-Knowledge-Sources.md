## Pragmatic Use

The application makes use of the external data available [here](https://raw.githubusercontent.com/DOACC/individuals/master/cryptocurrency.nt), which models cryptocurrency entities based on the DOACC vocabulary. The file which contains the data is used to populate an Amazon Neptune instance, with which the *cryptocurrency* service interacts with through a SPARQL endpoint. Besides that, the application also uses data obtained from [*CoinGecko*](https://www.coingecko.com/) and [*Messari*](https://messari.io/) through their exposed APIs, with the former's data being used to further enrich the DOACC model of a cryptocurrency in order to portray **DCA** (dollar-cost averaging) charts for different cryptocurrencies, while the latter's is used to populate the associated Amazon Neptune instance of the service with *CryptoNews* entities.

## SPARQL

Below are some examples of non-trivial SPARQL queries used to interact with the data in the Amazon Neptune instance of the *cryptocurrency* service:

* To get the cryptocurrencies for a specific page, without any filtering or specific ordering, the following query will be called:

   #### Get Paginated Cryptocurrencies (Simple Query)

   ```sparql
   PREFIX doacc: <http://purl.org/net/bel-epa/doacc#>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX elements: <http://purl.org/dc/elements/1.1/>
   SELECT DISTINCT ?id ?symbol ?description ?blockReward ?blockTime ?totalCoins 
   ?dateFounded ?source ?website ?protScheme ?protSchemeDescription ?distScheme 
   ?distSchemeDescription
   WHERE {
       ?id rdf:type doacc:Cryptocurrency.
       ?id doacc:symbol ?symbol.
       OPTIONAL { ?id elements:description ?description  }.
       OPTIONAL { ?id doacc:block-reward ?blockReward  }.
       OPTIONAL { ?id doacc:block-time ?blockTime  }.
       OPTIONAL { ?id doacc:total-coins ?totalCoins  }.
       OPTIONAL { ?id doacc:date-founded ?dateFounded  }.
       OPTIONAL { ?id doacc:source ?source  }.
       OPTIONAL { ?id doacc:website ?website  }.
       OPTIONAL { ?id doacc:protection-scheme ?protScheme .
       OPTIONAL { ?protScheme elements:description ?protSchemeDescription  }}.
       OPTIONAL { ?id doacc:distribution-scheme ?distScheme .
       OPTIONAL { ?distScheme elements:description ?distSchemeDescription  }}
   }
   ORDER BY DESC (?dateFounded) ?symbol
   LIMIT givenLimit
   OFFSET givenOffset
   ```

   The query receives as parameters *givenLimit* and *givenOffset*, and based on their values, will return a "page" of cryptocurrencies from the database.

* If we desire to filter the returned values, or to change the direction of the ordering done based on *doacc:date-founded* predicate's values, the previous query will become this:

   #### Get Paginated Cryptocurrencies (Complex Query)

   ```sparql
   PREFIX doacc: <http://purl.org/net/bel-epa/doacc#>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX elements: <http://purl.org/dc/elements/1.1/>
   SELECT DISTINCT ?id ?symbol ?description ?blockReward ?blockTime ?totalCoins 
   ?dateFounded ?source ?website ?protScheme ?protSchemeDescription ?distScheme 
   ?distSchemeDescription
   WHERE {
       ?id rdf:type doacc:Cryptocurrency.
       FILTER (CONTAINS(LCASE(?symbol), LCASE(searchSymbol1)) || 
           CONTAINS(LCASE(?symbol), LCASE(searchSymbol2))) .
       FILTER (!isBlank(?dateFounded)) .
       FILTER (?dateFounded >= startDate^^xsd:date) .
       FILTER (?dateFounded <= endDate^^xsd:date) .
       ?id doacc:symbol ?symbol.
       OPTIONAL { ?id elements:description ?description  }.
       OPTIONAL { ?id doacc:block-reward ?blockReward  }.
       OPTIONAL { ?id doacc:block-time ?blockTime  }.
       OPTIONAL { ?id doacc:total-coins ?totalCoins  }.
       OPTIONAL { ?id doacc:date-founded ?dateFounded  }.
       OPTIONAL { ?id doacc:source ?source  }.
       OPTIONAL { ?id doacc:website ?website  }.
       OPTIONAL { ?id doacc:protection-scheme ?protScheme .
       OPTIONAL { ?protScheme elements:description ?protSchemeDescription  }}.
       OPTIONAL { ?id doacc:distribution-scheme ?distScheme .
       OPTIONAL { ?distScheme elements:description ?distSchemeDescription  }}
   }
   ORDER BY givenOrder (?dateFounded) ?symbol
   LIMIT givenLimit
   OFFSET givenOffset
   ```

   As it can be seen, this query is comparatively more complex than the previous one. Firstly, we have a filter on the value of *?symbol*, in which we check for the entries where the values of parameters *searchSymbol1* and *searchSymbol2* are included in it. To be noted that in the example we have only 2 such variables, but there can be an even bigger or smaller number of them (if there are no such variables, the filter is dropped, as seen in the previous query). Secondly, we have filters on the value of variable *?dateFounded* that check that the field associated is not blank, and that the value is between a *startDate* and *endDate* (as with the previous case, if the ends of the time period are not given, all 3 filters are dropped). Finally, the keyword giving the direction for the ordering by the values of *?dateFounded* is given by the parameter *givenOrder* (if not present, the direction will default to ```DESC```, as seen previously).

* To get a specific cryptocurrency, the simple version of the previous query is rewritten as follows:

   #### Get Cryptocurrency by Id

   ```sparql
   PREFIX doacc: <http://purl.org/net/bel-epa/doacc#>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX elements: <http://purl.org/dc/elements/1.1/>
   PREFIX schema: <http://schema.org/>
   SELECT DISTINCT ?symbol ?description ?blockReward ?blockTime ?totalCoins 
   ?dateFounded ?source ?website ?hadPrice ?currency ?datePosted ?value 
   ?protScheme ?protSchemeDescription ?distScheme ?distSchemeDescription
   WHERE {
       givenId rdf:type doacc:Cryptocurrency.
       givenId doacc:symbol ?symbol.
       OPTIONAL { givenId elements:description ?description  }.
       OPTIONAL { givenId doacc:block-reward ?blockReward  }.
       OPTIONAL { givenId doacc:block-time ?blockTime  }.
       OPTIONAL { givenId doacc:total-coins ?totalCoins  }.
       OPTIONAL { givenId doacc:date-founded ?dateFounded  }.
       OPTIONAL { givenId doacc:source ?source  }.
       OPTIONAL { givenId doacc:website ?website  }.
       OPTIONAL { givenId doacc:hadPrice ?hadPrice .
       OPTIONAL { ?hadPrice schema:currency ?currency  }.
       OPTIONAL { ?hadPrice schema:datePosted ?datePosted  }.
       OPTIONAL { ?hadPrice schema:value ?value  }}.
       OPTIONAL { givenId doacc:protection-scheme ?protScheme .
       OPTIONAL { ?protScheme elements:description ?protSchemeDescription  }}.
       OPTIONAL { givenId doacc:distribution-scheme ?distScheme .
       OPTIONAL { ?distScheme elements:description ?distSchemeDescription  }}
   }
   ```

   The ```LIMIT```, ```OFFSET``` and ```ORDER BY``` sections are no longer needed, and therefore removed, and this time we have only one parameter, *givenId*, which replaces the *?id* field in the previous query.

* To get the total number of cryptocurrencies in the databases (based on the filters applied in the complex version of the get paginated cryptocurrencies query), which will be used in the UI for pagination, the following query is used::

   #### Get Cryptocurrencies Count

   ```sparql
   PREFIX doacc:    <http://purl.org/net/bel-epa/doacc#>
   PREFIX rdf:      <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   SELECT (COUNT(?id) AS ?totalCount)
   WHERE {
       ?id rdf:type doacc:Cryptocurrency .
       ?id doacc:symbol ?symbol .
       ?id doacc:date-founded ?dateFounded .
       FILTER (CONTAINS(LCASE(?symbol), LCASE(searchSymbol1)) || 
           CONTAINS(LCASE(?symbol), LCASE(searchSymbol2))) .
       FILTER (!isBlank(?dateFounded)) .
       FILTER (?dateFounded >= startDate^^xsd:date) .
       FILTER (?dateFounded <= endDate^^xsd:date) .
   }
   ```

   Since all cryptocurrencies have the *type* property, we use it as condition for counting the entities in the database. Moreover, we count only those entities that fulfill the conditions of the filters (as explained at the complex version of the get paginated cryptocurrencies query). If there are no filters (no variable required by them was provided), the query will count all entries in the database.

Although not as complex as the *cryptocurrency* service in regards to its SPARQL queries, it is worth mentioning some queries for the *news* service too:

* To get paginated news for a specific cryptocurrency, in a descending order based on the date of publishing, we use the following query:

   #### Get Paginated News for Cryptocurrency

   ```sparql
   PREFIX schema: <http://schema.org/>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX elements: <http://purl.org/dc/elements/1.1/>
   SELECT DISTINCT ?id ?title ?body ?publishedAt ?source ?about
   WHERE {
       ?id rdf:type schema:NewsArticle.
       ?id elements:subject idCryptocurrency.
       ?id schema:headline ?title.
       ?id schema:articleBody ?body.
       ?id schema:datePublished ?publishedAt.
       ?id schema:url ?source.
       ?id elements:subject ?about
   }
   ORDER BY DESC(?publishedAt)
   LIMIT givenLimit
   OFFSET givenOffset
   ```

   The query's structure is relatively similar to the simple version of the one used for getting paginated cryptocurrencies, the major difference being that since we need to get only the news which have as *subject* the cryptocurrency given by *idCryptocurrency*, we also have to add the restriction that one of the values for the predicate *elements:subject* is *idCryptocurrency*.

* To get the total of news for a specific cryptocurrency, which will also be used for pagination, we use the following query:

   #### Get News Count for a Cryptocurrency

   ```sparql
   PREFIX schema: <http://schema.org/>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX elements: <http://purl.org/dc/elements/1.1/>
   SELECT (COUNT(?id) AS ?totalCount)
   WHERE {
       ?id rdf:type schema:NewsArticle .
       ?id elements:subject idCryptocurrency
   }
   ```

   Again, the structure is similar with the equivalent filterless version of the query used in the *cryptocurrency* service, with again the addition that we count only the news entities which have *idCryptocurrency* as one of the values for predicate *elements:subject*.