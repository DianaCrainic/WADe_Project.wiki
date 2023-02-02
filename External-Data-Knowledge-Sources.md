## Pragmatic Use

The application makes use of the external data available [here](https://raw.githubusercontent.com/DOACC/individuals/master/cryptocurrency.nt), which models cryptocurrency entities based on the DOACC vocabulary. The file which contains the data is used to populate an Amazon Neptune instance, with which the *cryptocurrency* service interacts with through a SPARQL endpoint.

## SPARQL

Below are some examples of non-trivial SPARQL queries used to interact with the data in the Amazon Neptune instance of the *cryptocurrency* service:

* To get the cryptocurrencies for a specific page, the following query will be called:

   #### Get Paginated Cryptocurrencies

   ```sparql
   PREFIX doacc: &lt;http://purl.org/net/bel-epa/doacc#&gt;
   PREFIX rdf: &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;
   PREFIX elements: &lt;http://purl.org/dc/elements/1.1/&gt;
   SELECT DISTINCT ?id ?symbol ?v3 ?v4 ?v5 ?v6 ?v7 ?v8 ?v9 ?v10r ?v102 ?v11r 
   ?v112
   WHERE {
       ?id rdf:type doacc:Cryptocurrency.
       ?id doacc:symbol ?symbol.
       OPTIONAL { ?id elements:description ?v3  }.
       OPTIONAL { ?id doacc:block-reward ?v4  }.
       OPTIONAL { ?id doacc:block-time ?v5  }.
       OPTIONAL { ?id doacc:total-coins ?v6  }.
       OPTIONAL { ?id doacc:date-founded ?v7  }.
       OPTIONAL { ?id doacc:source ?v8  }.
       OPTIONAL { ?id doacc:website ?v9  }.
       OPTIONAL { ?id doacc:protection-scheme ?v10r .
       OPTIONAL { ?v10r elements:description ?v102  }}.
       OPTIONAL { ?id doacc:distribution-scheme ?v11r .
       OPTIONAL { ?v11r elements:description ?v112  }}
   }
   ORDER BY ?symbol
   LIMIT givenLimit
   OFFSET givenOffset
   ```

   The query receives as parameters *givenLimit* and *givenOffset*, and based on their values, will return a "page" of cryptocurrencies from the database.

* To get a specific cryptocurrency, the previous query is rewritten as follows:

   #### Get Cryptocurrency by Id

   ```sparql
   PREFIX doacc: &lt;http://purl.org/net/bel-epa/doacc#&gt;
   PREFIX rdf: &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;
   PREFIX elements: &lt;http://purl.org/dc/elements/1.1/&gt;
   SELECT DISTINCT givenId ?symbol ?v3 ?v4 ?v5 ?v6 ?v7 ?v8 ?v9 ?v10r ?v102 ?v11r 
   ?v112
   WHERE {
       givenId rdf:type doacc:Cryptocurrency.
       givenId doacc:symbol ?symbol.
       OPTIONAL { givenId elements:description ?v3  }.
       OPTIONAL { givenId doacc:block-reward ?v4  }.
       OPTIONAL { givenId doacc:block-time ?v5  }.
       OPTIONAL { givenId doacc:total-coins ?v6  }.
       OPTIONAL { givenId doacc:date-founded ?v7  }.
       OPTIONAL { givenId doacc:source ?v8  }.
       OPTIONAL { givenId doacc:website ?v9  }.
       OPTIONAL { givenId doacc:protection-scheme ?v10r .
       OPTIONAL { ?v10r elements:description ?v102  }}.
       OPTIONAL { givenId doacc:distribution-scheme ?v11r .
       OPTIONAL { ?v11r elements:description ?v112  }}
   }
   ```

   The ```LIMIT```, ```OFFSET``` and ```ORDER BY``` sections are no longer needed, and therefore removed, and this time we have only one parameter, *givenId*, which replaces the *?id* field in the previous query.

* To get the total number of cryptocurrencies in the databases, which will be used in the UI for pagination, the following query is used:

   #### Get Cryptocurrencies Count

   ```sparql
   PREFIX doacc:    &lt;http://purl.org/net/bel-epa/doacc#&gt;
   PREFIX rdf:      &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;
   SELECT (COUNT(?id) AS ?totalCount)
   WHERE {
       ?id rdf:type doacc:Cryptocurrency 
   }
   ```

   Since all cryptocurrencies have the *type* property, we use it as condition for counting all entities in the database.

Although the *news* service does not interact with any external data (the entries need to be added by the admins in the Amazon Neptune instance assigned to the service), it is worth mentioning some queries here too:

* To get paginated news for a specific cryptocurrency, we use the following query:

   #### Get Paginated News for Cryptocurrency

   ```sparql
   PREFIX schema: &lt;http://schema.org/&gt;
   PREFIX rdf: &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;
   PREFIX elements: &lt;http://purl.org/dc/elements/1.1/&gt;
   SELECT DISTINCT ?id ?v2 ?v3 ?v4
   WHERE {
       ?id rdf:type schema:NewsArticle.
       ?id elements:subject idCryptocurrency.
       ?id schema:headline ?v2.
       ?id schema:articleBody ?v3.
       ?id elements:subject ?v4
   }
   ORDER BY ?title
   LIMIT givenLimit
   OFFSET givenOffset
   ```

   The query's structure is relatively similar to the one used for getting paginated cryptocurrencies, the major difference being that since we need to get only the news which have as *subject* the cryptocurrency given by *idCryptocurrency*, we also have to add the restriction that one of the values for the predicate *elements:subject* is *idCryptocurrency*.

* To get the total of news for a specific cryptocurrency, which will also be used for pagination, we use the following query:

   #### Get News Count for a Cryptocurrency

   ```sparql
   PREFIX schema: &lt;http://schema.org/&gt;
   PREFIX rdf: &lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;
   PREFIX elements: &lt;http://purl.org/dc/elements/1.1/&gt;
   SELECT (COUNT(?id) AS ?totalCount)
   WHERE {
       ?id rdf:type schema:NewsArticle .
       ?id elements:subject idCryptocurrency
   }
   ```

   Again, the structure is similar with the equivalent query used in the *cryptocurrency* service, with again the addition that we count only the news entities which have *idCryptocurrency* as one of the values for predicate *elements:subject*.