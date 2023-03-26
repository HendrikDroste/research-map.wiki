## Introduction

The WordCloud serves the purpose of visualizing an overview of one or more topics for the user. It shows how often words appear in a text. The more prominent a word appears, the more often the word is used in the text.

The Wordcloud gives the user the "browse function", which is suitable for users who do not want to follow a specific topic, but want to look at the content on a more abstract level.

## The Wordcloud component

The Wordcloud component *wordcloud_maincomponent.tsx* is a reusable and modularized component and is used in two different places in the project.

First, the component is used for the Wordcloud chart for the entire institute. This wordcloud gives a complete overview of the institute's publications and makes the research visible to the user.

On the other hand, the component is used in the Author View. In this view, the user gets an overview of the topics the author has dealt with over the years. For more information, see ***wordcloud_author***.

# Wordcloud Chart Institute Topic Overview

The Topic Overview Chart for the entire institute uses only the wordcloud_maincomponent.tsx to display the topics. The following section deals exclusively with this component, which is also relevant for authors Wordcloud. For more on the specifics of the authors Wordcloud, see **wordcloud_author**.

## Technical explanations

The wordcloud_maincomponente component expects an array with the words and a frequency. At the same time, this component does not specify how the frequency is calculated. The calculation is outsourced to the component used.

The wordcloud component uses the *d3-cloud* module to create the wordcloud.

> [https://www.npmjs.com/package/d3-cloud](https://www.npmjs.com/package/d3-cloud)
> 

The d3-cloud was adapted and extended to the needs of the project. To provide interactivity for the user, the following functions serve: Hovering, searching and resizing.

- *Hover*: When a word is touched with the mouse, this word becomes larger. As soon as the mouse pointer is no longer touching this word, the original size is displayed.
- search: If a word is clicked, it will be forwarded to the **Search** tab and searched for this word.
- *resize*: Since the wordcloud component can be used in a modularized way, it is important to be able to display the wordcloud in different sized windows.
    
    The *resize* function is responsible for adjusting the font sizes of the words in the word cloud based on the size of the container element that the word cloud is rendered in.
    
    The *useResizeObserver* function acquires the component size and passes it to the *resize* function. This function scales all words based on the component size, taking into account the largest word present in the input array, so that the ratio between all words is maintained. In the function is considered to scale up also words, whose frequency is small, so that the words can be always adapted dynamically to the window size. Words that do not reach a minimum size of 10 pixels after scaling are not displayed, so as not to cause unreadable words to the user.
    

Subsequently, the WordCloud is drawn with the passed parameters. The WordCloud is dynamically adjusted as soon as the component size or the input data changes.

The Topic Overview Chart therefore only changes when the chart is opened, as it only needs to be rendered once at the beginning.

Additionally, a **Tailwind class** is passed when calling the Wordcloud. This query is relevant for structuring the authors Wordcloud and is not used in the Topic Overview.

## Data Topic Overview

The words used for the Topic Overview Chart are taken from the *FLK_Web* from the *wordcloud_institute* table. This declaration can be found in the **index.tsx**. How this data is processed is explained in the *Backend Wordcloud* section.
