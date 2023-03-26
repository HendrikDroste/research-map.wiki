## Introduction and Data

The topic network is a network of keywords used by WI publications at WWU. The dataset used for this is the *publication_filled* from the *FLK_Data_Lake.*

The first step is to extract all the translated keywords from *publication_filled*, to lemmatize them and to get rid of duplicates.

## Adjacency Matrix

The similarity of two keywords is then calculated by vectorizing the keywords using the universal sentence encoder and calculating the inner product of the vectors. This results in a very large adjacency matrix with a weight for every edge. We chose the universal sentence encoder after trying out a few different word2vec models, as it consistently gave us good results. 

![Untitled](uploads/89eaa885263d855772a32f62d423e601/Untitled.png)

## Creating the Network

Networkx now automatically creates a networkx graph from this adjacency matrix. Because the matrix has an entry in every cell, the resulting network is way too large and messy. To work against that, weaker edges are deleted and only the larges connected part of the graph is used. This is a tradeoff between the amount of information being displayed and the comprehensibility of the network. Choosing a good parameter is crucial, and we have had good results with only using the strongest 0.05% of edges.

![Untitled](uploads/cc286f51aba0769906e382a7ef5ca03b/Untitled__1_.png)

Using the community library from python-louvain the keywords are also clustered.

## Saving as a Json

All this information is then saved in a specific form for the frontend. A list for all nodes and one for all edges. Each node includes the keyword and a number for the cluster/group it belongs to. Each edge includes its weight and the two keywords it connects.

![Untitled](uploads/49ba495a9a7ae2edc0cd2c384acdd68f/Untitled__2_.png)

![Untitled](uploads/50f1ed6caf4a9ba64a9fe79f04366aaa/Untitled__3_.png)

## Publication Network and Co-word Network

During development, we als tried out classic co-word networks and publication networks. The co-word networks did not give good results because most of the keywords used were unique, which led to a lot of isolates and a general lack of connections within the network. The publication network on the other hand had some promising results. It used the abstracts of the articles to calculate a similarity using a word2vec model. But it was scrapped because the labels for the nodes (title of the article) were too long and made the network unreadable.