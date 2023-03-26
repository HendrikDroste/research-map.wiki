# Introduction

The barchart represents the number of published publications of the Institute of Information Systems per year. The number of publications per year is broken down for each chair individually.

It’s purpose is therefore to give the user a quick overview of the research activity and the chairs which are publishing the most.

The barchart is shown in the browse charts section of the website.

# Components

The following two components are used for the Research Output Barchart.

- [`research_output-barchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/research_output-barchart/research_output-barchart.tsx)
    - implementation of the barchart component
- [`barchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/research_output-barchart/barchart.tsx)
    - fill  component with data to create React component, which is imported in the Chart Section of the website

## research_output-barchart.tsx

The following section deals with the technical details of the `research_output-barchart` component, which is used in order to create the barchart. 

### Technical Explanations

The library used by the component is nivo.js, a javascript charting library based on React and D3.js. In specific, the ResponsiveBarchart class of @nivo/bar is utilized to create the barchart. This class has the functionality of automatically resizing the chart based on the window size.

> [https://www.npmjs.com/package/@nivo/bar](https://www.npmjs.com/package/@nivo/bar)
> 

In the component the following parameters are set to customize the barchart:

- *data*: The expected dataset is set for the chart method, so it is able to create the barchart.
- *keys*: The keys consist of each unique research chair in the dataset. This parameter is important, so the groups in the bar chart are correctly displayed.
- *indexBy*: The indexBy value determines the variable in the dataset, which is used as the x-axis value. In this case the x-axis value is “Jahr”.
- *colors*: To match the overall chart color scheme, this parameter is filled with a custom color theme.
- *axisBottom*: The custom x-axis is configured to only show ticks every five years. If more years are represented in the future, the tickValues of the new years have to be added.
- *axisLeft*: With this parameter, the y-axis is customized to have a legend text.

## barchart.tsx

The `research_output-barchart` component is then further used by the `barchart.tsx` component, which gets the data and exports a new React component consisting of the barchart and the data. This React component is then imported in the Browse Chart section of the website as the completed barchart.

# Data for Research Output

The data used for the Research Output chart is taken from the *FLK_Web* from the *data_bar_chart_research_output* table. 

It consists of the number of publication per year split between each IS research chair.

The data is fetched in the `index.tsx` file by the `getServersideProps` function and then routed from this top component all the way down to the `barchart.tsx` component.