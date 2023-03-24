From the beginning, the goal was to find a way to cluster texts into groups and thus to find a way to structure the texts according to topics. Ideally, to be able to derive a heading from the result. To do this, we started by building our own pipeline in which we performed lemmatization, dimension reduction and clustering manually. We experimented with K-Means , but also with hierarchical methods. These results were then meaningful, but would have little significance on a research map without identifiers, i.e. which topics were actually clustered here. In addition, the fine-tuning and adjustment would have been complicated with this solution. That's why we decided to use a much proven solution for our problem. The Topic2Vec algorithm.

The exact functionality can be found in the official Topic2Vec documentation:  [https://github.com/ddangelov/Top2Vec](https://github.com/ddangelov/Top2Vec)

When choosing an appropriate embedding model, we decided to train our own using Doc2Vec.

To do this, we compared the different encoders. The goal was to determine how the different encodings affect the results of the Top2Vec algorithm and whether completely different results are to be expected or whether they are all within the same range. For this purpose, numerical verification was sought. For this purpose, the following data was determined for different embedding models from the result of the Top2Vec algorithm.

| Encoder | average total score | incorrect stop words | total words | percentage of wrong words | number of headings |
| --- | --- | --- | --- | --- | --- |
| doc2vec | 0,69 | 97 | 1390 | 6,6% | 29 |
| universal-sentence-encoder | 0,68 | 91 | 1350 | 6,67% | 27 |
| universal-sentence-encoder-large | 0,6811 | 101 | 1305 | 7,7% | 28 |
| all-mpnet-base-v2 | 0,69 | 100 | 1388 | 7,21% | 30 |

**average total score**: describes the average fit in the clusters found with the HDBSCAN.

**incorrect stop words**: indicates how many stop words end up in the keyword string that should not end up there.

**total words**: how many words are left from the data source set after encoder has run over it

**percentage of wrong words**: percentage of stop words in the total words

**number of headings**: number of clusters found by HDBSCAN

To see if different models affect the behavior of the final result, 5 runs were performed.

What it shows is that Doc2Vec performed comparably to existing encoders when looking at the overall results. These would be faster, but it would also mean another dependency, which in turn would complicate maintenance. So in the end, we decided to go with Doc2Vec as the already embedded capability that the algorithm offers.

**Problems in finding a topic:**

A key problem is that the individual text samples are limited from sometimes just a headline to a few sentences in an abstract. This makes the assignment to the different topics much more difficult. It would therefore be better for the quality if researchers would also store their publication in the CRIS DB to enable an even better quality of the assignment.