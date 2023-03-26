## Introduction

The author Wordcloud serves the purpose of providing the user with an overview of which topics the author has dealt with over the course of time.

This wordcloud consists of three components:

- wordcloud_author.tsx
- wordcloud_author_slider.tsx
- wordcloud_maincomponent.tsx

The wordcloud_author.tsx component represents the main functionality of the author Wordcloud and deals with processing the data from the author. This uses a slider to select the considered period of the considered publications. The presentation of the wordcloud is outsourced to the wordcloud_maincomponent.tsx.

The following section deals exclusively with the wordcloud_author.tsx component. To learn more about the general functionality of Wordcloud, see the section *Topic Overview - Wordcloud.*.

## Technical explanations

The wordcloud_author.tsx component takes an array with an element containing the author and all his related publications.

In a broader sense, two different states are distinguished: initialization and interactivity with the slider.

**Initialization**

In initialization, the relevant data of the author is extracted. The component uses d3 to calculate the minimum and maximum publication year and creates a slider if publications have been published in different years. Initially, the most recent year of the last publication is selected. The input data is filtered accordingly, so that only the most recent publications are processed in the following. The processing of the filtered publications is performed using the *countwords* function.

The *countwords* function expects an array with the data of the publications. The function prepares the filtered publications for the wordcloud_maincomponent.tsx, as the component expects an array with the words and a number. In doing so, this function counts the frequency of the words.

This function can be customized as needed to calculate other calculation methods such as the *TF-IDF* proposed in the jour fixe for the words. The TF-IDF is not suitable for the purpose of this Wordcloud because words that occur often in each document are less considered. This would contradict the purpose of the Wordcloud.

**Modification of the Wordcloud**

Starting from the most current year, additional years are considered when moving the slider. This means that all current publications as well as past years will be selected. Accordingly, the Wordcloud must be recalculated depending on the selected years. As soon as the slider has a new value, this is captured and the publications are filtered as in the initialization. Then the *countwords* function is executed and data is passed to the wordcloud_maincomponent to render the corresponding wordcloud.

## **Data Wordcloud author**

To display an author's wordcloud, data for an author is received via an API route. The data is taken from FLK_Web from the publication_wordcloud_data_author table. This data can be found in api/wcloudauthor. How this data is preprocessed is explained in the *Backend Wordcloud* section.

## **Sub-components**
wordcloud_author_slider.tsx
wordcloud_maincomponent.tsx

# Wordcloud author slider

## Introduction

This sub-component provides a customized slider to the *Wordcloud Author*. This component provides an interactive way for users to filter the data displayed in the Wordcloud_author component based on the year range.

## Technical explanations

The component takes the minimum and maximum values for the slider range, as well as a callback function onChange that is called when the user changes the slider value.

For creating the slider, the material UI library is used.

> https://mui.com/material-ui/react-slider/
> 

The slider has been customized to meet the needs of the Wordcloud author. To provide a clean view, the intermediate years have been omitted. The marks variable is an array of objects that define the tick marks on the slider track. The defaultValue statement sets the initial value of the slider to the maximum year. The intermediate years are indicated by the tooltip when the slider is moved. Furthermore, this slider is inverted so that the colored marker matches the purpose.

The callback function onChangeCommitted is called when the user releases the pointer after dragging it. It passes the new value to the onChange function, which updates the state of the parent wordcloud author component.