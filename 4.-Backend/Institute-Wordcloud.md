The aim was to find a clear method of presenting the topics researched by the institute. The graphic should offer an added value for all users and help to find an entry point to the research.

The optimal solution seemed to us to make a Wordcloud for the entire institute, which is composed of the individual subject areas. For this purpose, all publications available for the institute were collected and analyzed.
The implementation is executed in a Python pipeline, in which the individual data processing steps are executed one after the other. [Click here for the pipeline](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Wordcloud_Pipeline/wordcloud_pipeline.py)

**Implementation:**

1. [load data from the database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
2. [build string per publication](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
3. [cleaning of the string](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Wordcloud_Pipeline/wordcloud_pipeline.py)
4. [export to database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
5. [preperation for the frontend](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/0d1aebef4296390975f74bc8ffabd0fbb3304ae2/Data_Prep_Pipeline/Wordcloud_Pipeline/wordcloud_dataformat.py)


The individual steps now once again in detail:

1. loading data from the database **"FLK_Data_Lake "** and the collection "**publication_filled "**. Only the columns that are needed for processing: "**id "**, **"title_nlp "**, **"keywords_nlp "**, **"abstract_nlp "** are read in. The strings in the columns ending with **"_nlp "** have all been translated to English before. More information about the translation can be found in the [Translator page](Translator).   
2. create a long string from the existing data of the publications. This is done by following the format (**Title**, **Abstracts**, **Keywords**). If something is not available, it will not be added. For example, for a publication, only the title may be used for further processing.
3. the available documents are filtered only for verbs and nouns with the help of spacy. This is to prevent the display of stop words and to improve the quality of the Wordcloud.
4. the data is written to the Mongo DB in the database: **"FLK_Data_Lake "** Collection: **"publication_wordcloud_data "**
5. Since all publications of the institute are now processed, the data for the Wordcloud Topic View can be processed accordingly for the wordcloud_maincomponent frontend component. The processing of all publications is done in the backend, because the calculation of all publications in the frontend is not reasonable for the client. The Topic Overview Chart only changes when the chart is opened, as it only needs to be rendered once at the beginning, so a single database fetch is sufficient.
The count_words function gets a list of dictionaries, where each dictionary contains a key **"data_for_wordcloud"**. The function counts the occurrences of each word in the string and returns a list of dictionaries, where each dictionary contains a key **"text"** with one word and a key **"size"** with the number of occurrences. This dictionary is added to a collection called **"wordcloud_institute"**. If the collection already exists, it will be emptied before inserting the new data.

![Screenshot_Wordcloud_Data](uploads/5c978c087e338879c26366f0d1973b5a/Screenshot_Wordcloud_Data.png)

*Fig. Extract from the database with the result of processing*