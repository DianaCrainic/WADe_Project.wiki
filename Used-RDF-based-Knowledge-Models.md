In the application, we make use, for cryptocurrencies, of the RDF-based knowledge model defined by the **DOACC** [vocabulary](https://doacc.github.io/concepts/doacc-owl/index.html), while for news pertaining to a specific cryptocurrency we design a model based on the **Schema.org** [one](https://schema.org/). The vocabulary of DOACC, used for defining cryptocurrency entities in [this](https://raw.githubusercontent.com/DOACC/individuals/master/cryptocurrency.nt) knowledge source, is expressive but also comprehensive, comprising a good amount of classes and properties for defining a cryptocurrency and any concept describing it. While *CryptoNews*, the API model used for depicting a news article about a cryptocurrency, may not be as complex as the one used for a cryptocurrency, the fact that the RDF-based knowledge model designed is based on Schema.org, which is very expressive (especially in the case of *NewsArticle*, on which the API model is based), allows for future additions of properties. The Schema.org vocabulary is also recognized and indexed by the robots of the main search engines, which makes it easier to extract data modeled on it. Furthermore, both vocabularies can be used with different encodings such as RDFa, Microdata and JSON-LD. As such, our application includes **RDFa** constructs in the web pages, which are showcased below:

* RDFa constructs observed in cryptocurrencies page:

   #### Showcase of RDFa constructs in cryptocurrencies page - fig. 1

   [[https://github.com/DianaCrainic/WADe_Project/blob/main/technical_report/images/rdfa-cryptocurrencies1.png|alt=CryptocurrenciesRDFa1]]

   #### Showcase of RDFa constructs in cryptocurrencies page - fig. 2

   [[https://github.com/DianaCrainic/WADe_Project/blob/main/technical_report/images/rdfa-cryptocurrencies2.png|alt=CryptocurrenciesRDFa2]]

* RDFa constructs observed in cryptocurrency information page:

   #### Showcase of RDFa constructs in cryptocurrency information page - fig. 1

   [[https://github.com/DianaCrainic/WADe_Project/blob/main/technical_report/images/rdfa-cryptoinformation1.png|alt=CryptoInformationRDFa1]]

   #### Showcase of RDFa constructs in cryptocurrency information page - fig. 2

   [[https://github.com/DianaCrainic/WADe_Project/blob/main/technical_report/images/rdfa-cryptoinformation2.png|alt=CryptoInformationRDFa2]]