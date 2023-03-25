## Overview
During our project, we made a variety of architectural choices. The decisions are documented below. The goal is to record the reasons we chose a particular technology. The advantages and weaknesses of the technology must be listed to achieve this.

## Search Engine

To provide a fast and reliable search function, we considered it necessary to use a search server. We decided against using a widespread search engine like Solr or Elasticsearch because we concluded that these engines were too complex and difficult to operate. 

As lightweight alternatives, we identified Meilisearch and Typesense. Both search engines were easy to use and offered fast search results. The main difference is that Typesense requires a search index schema, which is not necessary for Meilisearch. On the other hand, Typesense has more features than Meilisearch.

The main reason why we decided to use Meilisearch is that it was more widespread. It was therefore likely that it would be easier to find solutions for future problems.

## Database

To decide which database we use, we considered the data formats for input/output, the prior knowledge of the developers and the maintainability.

The input format from the CRIS GraphQL API is JSON. The JSON input is normally not nested, but there are edge cases for nested JSON inputs. The output format for the data is JSON. This is needed for the graphs we use and is also the response format from the search engine. Particularly, the graphs require nested JSON to display the data.

All developers are familiar with relational databases and SQL like MySQL, while some are also familiar with the document database MongoDB. We overall assume that more developers are familiar with relational Databases than with document databases, making it easier to maintain.

In our case, the maintainability of the database was an important factor. For MySQL, the use of Data Definition Language (DDL) is an advantage to ensure that the right data types are stored, but also requires the definition of each table. For MongoDB, the collections for the documents are created automatically if the collection does not exist and the data types are only optional. With limited time for our project, we identified this as a great advantage to easily share data from the backend to the frontend in early development stages.

We overall decided to use the MongoDB as a Database. Even though more team members had experience with relational Databases, MongoDB did fit better in our architecture.