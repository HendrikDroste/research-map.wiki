## Overview

![CRIS_Exporter_overview](uploads/e987bc8ee6951951113341e9a497a294/CRIS_Exporter_overview.png)

The [CRIS Exporter](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/tree/develop/Cris_exporter) is used to export the data from the CRIS Database ([documentation](https://confluence.uni-muenster.de/display/CRISWWU)) to the Data Lake of the Research Map. The export is always a **full export**. Due to technical and data privacy restrictions, it is not possible to use a delta export.

### Folder Structure

It is important that the GraphQL queries that should be executed are stored in the folder `queries`, together with the configuration files. These queries are used as templates for the exporter. The content of the templates can be copied to the [cris-playground](https://cris-api-staging.uni-muenster.de/) and tested.

⚠️ If you add new queries to the `queries` folder, make sure it matches the naming convention.

## Naming Convention

To ensure that all parts of the CRIS Exporter are easily understandable and to automatically create collections in the Data Lake, we created a naming convention for the GraphQL query templates and the collection names.

### List Naming Convention

The name of all templates that retrieve data starts with `get_`. In the case of lists, this is followed by the object type the query retrieves.

The name of the collection inside the Data Lake is the list object type inside the query, shorted by the word List.

```graphql
# get_persons.graphql from project
query {
    personList(first: 100, after: "") {
        pageInfo {
            startCursor
            endCursor
            hasNextPage
            hasPreviousPage
        }
        list {
            node {
                cfFamilyNames
                cfFirstNames
		# [...] fields removed
            }
        }
    }
}
```

In this example, a new collection with the name `person` will be created in the Data Lake if no one already exists.

### Connection Naming Convention

In the case of connections, the name of the templates has to start with `get_connection`. This is followed by the two connected object types. The order of the objects is `<from>_<to>`. 

The name of the collection in the Data Lake is identified by the content of the query template. The first part is the name of the object where the connection is coming from. The second path, separated by an underscore, is the name of the object is connected with.

```graphql
# get_connection_person_publication.graphql from project
query {
    person(id: "") {
        connections {
            publications(first: 100, after: "") {
                pageInfo {
                    startCursor
                    endCursor
                    hasNextPage
                    hasPreviousPage
                }
                edges {
                    node {
                        id
                    }
                }
            }
        }
    }
}
```

In this example, a new collection the name `get_connection_person_publication` states that this query connects the `person` to their `publications`. The name of the collection in the Data Lake is identified by the content of the query. In this case, the origin of the connection is the person and the name of the object that is connected to the person object is publications. This results in the collection name `person_publications`.

## Classes

![CRIS_Exporter.drawio](uploads/e5bd9677bfaeffe9830978bc40da3642/CRIS_Exporter.drawio.png)

## Tests

To ensure that the exporter is working properly, we have implemented test. The tests the connection to the database and the CRIS-API. They further test the naming convention and validate the queries against the CRIS-API. The tests are executed automatically with each commit.

Sources: [https://confluence.uni-muenster.de/display/CRISWWU](https://confluence.uni-muenster.de/display/CRISWWU)
[https://graphql.org/brand/](https://graphql.org/brand/)
[https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh](https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh)
[https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg](https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg)