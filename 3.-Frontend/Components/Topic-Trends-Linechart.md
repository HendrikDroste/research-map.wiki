# Introduction

The linechart shows the number of publications per year on selected topics. A topic consists of three related keywords. Up to three topics can be displayed in the chart at the same time using the drop-down menus, showing the trend of the topics over the years. If a datapoint is clicked, the corresponding publications are revealed. 

It’s purpose is to give the user the option to explore different topics the IS institute is researching, and seeing the popularity of these topics over time.

The line chart is shown in the browse charts section of the website.

# Components

The following two components are used for the Topic Trends Linechart.

- [`topic_trends-linechart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/topic_trends-linechart/topic_trends-linechart.tsx)
    - implementation of the linechart component
- [`linechart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/topic_trends-linechart/linechart.tsx)
    - fill linechart component with data to create React component, which is imported in the Chart Section of the website

## topic_trends-linechart.tsx

The following section deals with the technical details of the `topic_trends-linechart` component, which is used in order to create the linechart. 

### Technical Explanations

The `topic_trends-linechart` component uses chart.js, a javascript charting library using HTML Canvas elements to implement the linechart.

> [https://www.npmjs.com/package/react-chartjs-2](https://www.npmjs.com/package/react-chartjs-2)
> 

To provide interactivity for the user, three dropdown menus are created to enable combining up to three trend lines of different topics. To achieve this, with use of the *MaterialUI* library, the dropdown menus were created. The selection of the user is then saved in React *useState Hooks* and rendered in the chart by utilizing specific parsing keys for each line dataset.

As an additional functionality, the user is able to click on datapoints in the linechart. Then, all publications corresponding to this topic in this year are displayed below the chart.

The *onclick* functionality of the linechart therefore is used to save the data of the clicked datapoint. The *extractPublicationIDs* function then extracts all article ids from the dataset. 

To display the articles based on the extracted ids below the chart, the *PublicationSnippet* component is used. To find out more about this component, see *PublicationSnippet*.

## linechart.tsx

The `topic_trends-linechart` component is then further used by the `linechart.tsx` component, which gets the data and exports a new React component consisting of the linechart and the data. This React component is then imported in the Browse Chart section of the website as the completed line chart.

# Data for Topic Trends

The data used for the Topic Trends linechart is taken from the *FLK_Web* from the *data_for_trends_with_id* table. 

The data is a json file consisting of an Object for each year.  Each year then has sub-objects named “*keywords*” for every topic choosable in the dropdown menu. These topic objects hold information on the number of publications published under this topic in the year named “*count*”, and an array with every article id corresponding to this year and topic, so that all publications can be displayed below the chart.

For more information on how the data is generated, see [Backend Trend Chart Pipeline](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/wikis/4.-Backend/Trend-Chart-Pipeline)

To understand the structure of the data, see the following:

```jsx
{
"year": "1973",
  "keywords": {
    "government, citizens, public": {
      "count": 1,
      "article_id": [
        21395569
      ]
    },
    "conceptual, modeling, pattern": {
      "count": 0,
      "article_id": []
    },
    "none, rfid, spare": {
      "count": 0,
      "article_id": []
    },
		...
	}
}
```

The data is fetched in the `index.tsx` file by the `getServersideProps` function and then routed from the top component all the way down to the `linechart.tsx` component.