The goal was to create a chart in which a classification by topics is carried out in order to have an automatic possibility to visualize the output of a topic area fully automatically.  This classification should be automated using an explorative approach. In addition, the IDs of the respective publications were to be transferred in order to be able to access the publications by clicking on a point in the trends chart. The goal was to achieve a higher interactivity and to give a further entry point into the research.

The outputs generated in this pipeline, serve as the basis for the presentation of the 'Keywords Trend Chart'. The data is stored in the format for this graph in the database. Thus, no further processing steps are required in the frontend, which increases the speed of the graph.

The task was realized in the form of a pipeline in Python that implements all processing steps one after the other.

The procedure of the [pipeline](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Trends_Chart/trends_chart_pipeline.py) can be divided into 7 steps.

1. [loading data from the database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
2. [building a common string](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
3. [training Top2Vec model](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Trends_Chart/trends_chart_pipeline.py)
4. [improving results by filtering with NLTK and Jaccard comparing similarities of words](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Trends_Chart/trends_chart_pipeline.py)
5. [aggregate data and format](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Trends_Chart/trends_chart_pipeline.py)
6. [leveling to zero](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Trends_Chart/trends_chart_pipeline.py)
7. [loading into the database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)

The individual steps now in detail:

1. read in the data from the database **"FLK_Data_Lake "** and the collection "**publication_filled "**. Only the columns that are needed for processing: "**id "**, **"title_nlp "**, **"keywords_nlp "**, **"abstract_nlp", "publYear "** are read in. The strings in the columns ending with **"_nlp "** were all translated uniformly into English beforehand. For more information, see the Translator [page](Translator). The implementation of the database access is [here](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py).    
    
2. create one long string from the existing data about the publications. This is done by following the format (**Title**, **Abstracts**, **Keywords**). If something is not available, it will not be added. For example, only the title of a publication may be used for further processing.
    
    This procedure was used to make the data basis on which Top2Vec works as large as possible. A tradeoff between the actual functionality and an increased data base was decided in favor of the larger data base. The document IDs are passed as an extra list, in the format in which they are received by the Top2Vec model.
    
3. the Top2Vec model is used to cluster the publications based on their thematic orientation using the HDBSCAN method. How exactly the Top2Vec algorithm works can be found [here]( https://github.com/ddangelov/Top2Vec). Why we decided to use the Top2Vec algorithm can be found in the section about [Topic2Vec](Top2Vec Procedure for topic identification).
After the topics have been clustered by Top2Vec, this step prepares the data for later mapping. There are two steps that are taken:
    1. filtering of stop words.
        
        Although Top2Vec does not use stemming and by the design of the algorithm should not declare stop words as keywords, this probably occurs repeatedly due to the relatively small text length in our particular use case.  To prevent stop words from being displayed as one of the three keywords that should later describe a topic. [NLTK](https://www.nltk.org/search.html?q=stopwords&check_keywords=yes&area=default) is used to filter the stop words.
        
    2. deletion of similar keywords
        
        Also it can happen that two very similar words like **"model "** and **"modeling "** appear in the list of keywords. For this purpose, the individual **"topic words "** are compared with each other and a list of only dissimilar words is created. To determine the similarity of each word the Jaccard coefficient is used.
        
    
    After cleaning the two strings with these two methods can be accessed.
    
4. format the data for the trend chart, for this purpose the data is put into the format shown in the figure below. The first 3 keywords from the Cleaned List are used to describe a topic.
As a result of step 5, the data is now aggregated. In a last step, zero values are added to the data. This sets the line to zero if there are no publications in this year. An example of this is the excerpt below, where without this step only **optimization, evolutionary, algorithm** would be displayed.
5. format the data for the trend chart, for this purpose the data are converted into the format shown in the figure below. The first 3 keywords from the cleansed list are used to describe a topic. 
6. As a result of step 5, the data is now aggregated. In a last step, zero values are added to the data. This sets the line to zero if there are no publications in this year. An example of this is the excerpt below, where without this step only **optimization, evolutionary, algorithm** would be displayed.
7. in the last step the data will be stored in the database: **FLK_Web** , Collection: **data_for_trends_with_id**.

![Screenshot_Auschnitt_Trends](uploads/3593e57afaf0ff1bc641b97ed222b918/Screenshot_Auschnitt_Trends.png)

*Fig. 1 Extracts of the results from the database*

**Extensions and Notes**

During the presentation there was feedback that two extensions of these charts would be useful. Firstly, the topics should not be generated automatically, but curated by the chair and then only the articles should be assigned, in order to have better control over the displayed content and also to be able to actively control its external communication.

Furthermore, it was noted that a restriction of the generated topics of about 60. based on the data for the field of business informatics should be reduced to the 10 most important, i.e. those with the most publications in the cluster.

Also, the chart could be redesigned to include only the topics with the most publications in the current year. And thus the complexity of the graph is further simplified.

The suggestion is to define curated research fields in the future and then automatically assign the individual articles to them. This allows a better and, above all, clearer representation. Already with the WI publications alone, approx. 60 different topics are found with the help of Top2Vec. This is very confusing as it is. And therefore hardly suitable for public presentation.

One goal of the PS was to create a possibility to assign articles and reports automatically to a topic, and best of all to find a suitable heading for the topic. In this area, new possibilities such as Chat GTP have emerged during the project phase, which offer further possibilities, especially with regard to defining artificial topic headings from keywords.

There were also attempts with Chat GTP to develop a topic heading from the keywords. This could be a possibility to perform automated processing after all.

The trials were very promising:

**First attempt with 15 Topic words:**


![Screenshot_Topicwords_01](uploads/267c930973a6a95aaafb637dc70e7fd9/Screenshot_Topicwords_01.png)

*Fig. 2 Example of keywords of a topic*

**Example of keywords of a topic group**

Question for Chat-GTP:

Can you give me a heading that describes articles with the following keywords?

Answer from Chat-GTP:

Advancements in Conceptual Modeling: Semantic Evaluation, Generic Pattern Specification, and Model Language Tools.

**Second try with other topic words**:

![Screenshot_Topic_words_02](uploads/de6ca82791717f0553960b015fe5d03a/Screenshot_Topic_words_02.png)

*Fig. 3 Example of keywords of a topic*

**Reply from Chat-GTP**:

Long headline:

"Exploring Online Retail Markets: Consumer Behavior, Customer Relationship, and Market Opportunities through Direct and Channel Channels."

Shorter headline:

"Consumer Behavior and Market Opportunities in Online Retail."

Using Chat-GTP's Python API, a solution can be created like this. In the future, this could also be a fully automated ad for larger organizations. The performance of Chat-GTP4 in terms of text merging shows that there is still a lot of development to come in this area, but also that it already provides good opportunities for increasing usability. This can lead to further improvements in usability and, in the end, to a significant increase in the quality of the result. Thus, based on these findings, further visualization possibilities are conceivable, such as a bubble chart in which the bubbles are displayed according to the number of publications per heading. These could then also be declared with the help of an artificial heading from the keywords.