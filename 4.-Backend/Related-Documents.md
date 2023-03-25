A well-known feature from a large number of applications is that other, similar elements are displayed directly for a found element, in which the user could also be interested. In this case, these are similar publications that are displayed to the user.

With this feature, the search should be expanded, and the user is given the opportunity to quickly find other similar publications.

**Technical implementation**

The implementation of this feature is realized via clustering. The program is executed as a [pipeline](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Related_Docs_Pipeline/related_documents_pipeline.py) and can be divided into 5 steps:

1. [reading the data from the database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
2. [creating a common string from the data](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)
3. [creation of the Top2Vec model](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Related_Docs_Pipeline/related_documents_pipeline.py)
4. [searching the related documents](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/Related_Docs_Pipeline/related_documents_pipeline.py)
5. [writing the results to the database](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py)

**The steps in detail**:

1. Reading the data from the database **"FLK_Data_Lake "** and the collection "**publication_filled "**. Only the columns that are needed for processing : "**id "**, **"title_nlp "**, **"keywords_nlp "**, **"abstract_nlp", "publYear "** are read in. The strings in the columns ending with **"_nlp "** have all been translated uniformly into English beforehand. For more information, see the [Translator page](Translator). The implementation of the database access is [here](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/Data_Prep_Pipeline/pipeline_helper.py).    
2. Create one long string from the existing data on publications. This is done by following the format (**Title**, **Abstracts**, **Keywords**). If something is not available, it will not be added. For example, only the title of a publication may be used for further processing.
    
    This procedure was used to make the data basis on which Top2Vec works as large as possible. A tradeoff between the actual functionality and an increased data base was decided in favor of the larger data base. The document IDs are passed as an extra list, in the format in which they are received by the Top2Vec model.
    
3. The Top2Vec model is used to cluster the publications based on their thematic orientation using the HDBSCAN method. How exactly the Top2Vec algorithm works can be found [here](https://github.com/ddangelov/Top2Vec). Why we decided to use the Top2Vec algorithm can be found in the section about [Topic2Vec](Top2Vec Procedure for topic identification).
    
4. Create a dictionary in which the **n** surrounding publications are assigned to a publication as similar to it. The **n** can be set arbitrarily. We decided to use 8.
    
    Note: Here it seems strange, why in a clustering after HDBSCAN the 8 Surrounding publications, which are therefore a similar distance away from the center. These can also be assigned to a completely different sub-center than the original publication and thus are no longer so similar. However, if randomized, this would also make it unlikely to find very similar publications.   Since the publications are similar in themselves (same cluster) this is from our point of view the best way to find thematically similar documents.
    
5. The data are initially stored in the database: **FLK_Web** , Collection: **data_for_related_docs**. Subsequently, this collection is sent as an additional column to the database: **FLK_Data_Lake** Collection: **publication_filled** with the object: **simular_publications**.
    
    This is necessary to get easier access to them in the frontend and thus save an API call.

![Screenshot_Related_Documents](uploads/6a4173536ea187fe2326de288c787a21/Screenshot_Related_Documents.png)

*Fig. Section from the database with "simular_publications"*

