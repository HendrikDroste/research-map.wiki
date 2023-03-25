The goal was to create a clear presentation of an author's research area. It should be clear at first glance on which topics an author is currently researching. In addition, it should be possible to see where the focus of his entire scientific work is based.

The optimal solution for this visualization is therefore the authors Wordcloud. With this, a user can see which topics are currently being worked on.  By inserting a timeline, the Wordcloud was extended in such a way that dragging the point to the left causes the corresponding publications from the corresponding year to be added to the Wordcloud. If the display is all the way to the left, one has an overview of the author's complete works. This requires the following steps of data preparation.

The [pipeline](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Wordcloud_Pipeline/wordcloud_pipeline_author.py) consists of 4 steps for this purpose:

1. [loading data](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
2. [creation of one string per publication](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
3. [lemmatization of the string](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Wordcloud_Pipeline/wordcloud_pipeline_author.py)
4. [loading the document into database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)

The 4 steps will be discussed in more detail below.

1. the data are loaded from the databank: **FLK_Web** from the collection: **persons**. In this collection, each person is already assigned its publications with the corresponding attributes.The implementation of the database access is [here](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py).    
2. create a long string from the existing data for the publications. This is done by following the format (**Title**, **Abstracts**, **Keywords**). If something is not available, it will not be added. For example, it may be that for a publication only the title is used for further processing.The strings are all uniformly translated into English to get a clean overall picture. Information about the translation can be found [here](Translator). 
3. the strings per publication are now lemmatized and filtered by verbs and nouns to have only relevant and descriptive words in the word cloud. This will be done with the help of Spacy.
4. data is transferred to the database: **FLK_Web** to the collection : **publication_wordcloud_data_author**. An example of the format is shown in the screenshot below.

![Screenshot_Author_Wordcloud](uploads/36aae84cf773d585497e1af499f0e779/Screenshot_Author_Wordcloud.png)
*Fig. Example of result of the pipeline in the database*