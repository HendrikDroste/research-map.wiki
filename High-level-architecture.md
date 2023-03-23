# High-level architecture
## Overview

![FLK_overview.drawio](uploads/e64e8fb3dd7e84f1e25120447dd1a4c7/FLK_overview.drawio.png)

The research map interacts with the visitors of the website, the CRIS database and other web APIs that are used for data enrichment. The research map does not validate the data and is reliant on the correctness of the data from the outside sources. 

The following is a brief explanation of the outside systems and users:

- The Website visitor uses the website for browsing and searching.
- The CRIS-API is used to export data from CRIS into the Data Lake.
- The Web sources are used to add missing data.

## Research Map

![FLK_overview_intern.drawio__1_](uploads/00740e2e3b3532f13fb1b7790a9c60c2/FLK_overview_intern.drawio__1_.png)

The internal structure of the research map can be divided into backend, frontend, and databases. 

The **Backend** is used to collect the data from the CRIS and web sources. This backend primarily aims to prepare data for the frontend. We therefore use various scripts which, among other things, generate keywords, create data structures for graphs, and preprocess data.

The **Databases** can be divided into MongoDB and Meilisearch. The MongoDB is used to the  collected Data in the Data Lake and the processed/prepared data in the Web Database. The Meilisearch is the search server and returns the search results to the frontend.

The **Frontend** consists of four tabs to display charts, publications, authors, and the search. Therefore, the frontend uses various technologies. The most important ones are Next.js, Tailwind CSS and D3.  

## Data Flow

The Data Flow shows the weekly actualization process of the data. This process is performed automatically by cronjobs.

![Data_flow.drawio](uploads/d75a080befc8591e0dc7aa4ba01fdf4b/Data_flow.drawio.png)

To update the data, the following steps are performed weekly:

1. Import the data from the CRIS via the GraphQL API
2. Add missing data from web data sources
3. Process the data for the website, this includes
    1. Clean data and 
    2. Determine related publications and generate keywords for publications
    3. Generate data for Charts
4. Generate the search index for the Meilisearch

The website only communicates with the web database and the Meilisearch. The Data Lake should only be used to store the imported/enriched data or as storage during data processing.

Sources: [https://commons.wikimedia.org/wiki/File:Nextjs-logo.svg](https://commons.wikimedia.org/wiki/File:Nextjs-logo.svg) [https://github.com/meilisearch/meilisearch/blob/main/assets/logo.svg](https://github.com/meilisearch/meilisearch/blob/main/assets/logo.svg)
[https://graphql.org/brand/](https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg)
[https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh](https://brandfolder.com/mongodb/presskit#!asset/9qktttk4thjb7345xr6fk5rh)
[https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg](https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg)
[https://confluence.uni-muenster.de/display/CRISWWU?preview=/56850389/92434803/CRIS_Logo_small.jpg](https://confluence.uni-muenster.de/display/CRISWWU?preview=/56850389/92434803/CRIS_Logo_small.jpg)
[https://commons.wikimedia.org/wiki/File:Tailwind_CSS_Logo.svg](https://commons.wikimedia.org/wiki/File:Tailwind_CSS_Logo.svg)
[https://github.com/d3/d3-logo/blob/master/d3.svg](https://github.com/d3/d3-logo/blob/master/d3.svg)