The aim was to find a clear method of presenting the topics researched by the institute. The graphic should offer an added value for all users and help to find an entry point to the research.

The optimal solution seemed to us to make a Wordcloud for the entire institute, which is composed of the individual subject areas. For this purpose, all publications available for the institute were collected and analyzed.

**Implementation:**

1. load data from the database
2. build string per publication
3. cleaning of the string
4. export to database

The individual steps now once again in detail:

1. loading data from the database **"FLK_Data_Lake "** and the collection "**publication_filled "**. Only the columns that are needed for processing: "**id "**, **"title_nlp "**, **"keywords_nlp "**, **"abstract_nlp "** are read in. The strings in the columns ending with **"_nlp "** have all been translated to English before. More information about the translation can be found in the Translator page.
    
   **Link to translator Page**
    
2. create a long string from the existing data of the publications. This is done by following the format (**Title**, **Abstracts**, **Keywords**). If something is not available, it will not be added. For example, for a publication, only the title may be used for further processing.
3. the available documents are filtered only for verbs and nouns with the help of spacy. This is to prevent the display of stop words and to improve the quality of the Wordcloud.
4. the data is written to the Mongo DB in the database: **"FLK_Data_Lake "** Collection: **"publication_wordcloud_data "**

![Extract from the database with the result of processing](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2f56bd1-60a8-4f8e-a8c8-b1e5db974e07/Untitled.png)

Extract from the database with the result of processing