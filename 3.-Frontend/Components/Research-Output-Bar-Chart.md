# Introduction

The bar chart represents the number of published publications of the Institute of Information Systems per year. The number of publications per year is broken down for each chair individually.

Its purpose is, therefore, to give the user a quick overview of the research activity and the chairs which are publishing the most.

The bar chart is shown in the browse charts section of the website.

# Components

The following two components are used for the Research Output Barchart.

- [`research_output-barchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/research_output-barchart/research_output-barchart.tsx)
  - implementation of the bar chart component
- [`barchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/research_output-barchart/barchart.tsx)
  - Fill the component with data to create the React component, which is imported in the Chart Section of the website

## research_output-barchart.tsx

The following section deals with the technical details of the `research_output-barchart` component, which is used in order to create the barchart.

### Technical Explanations

The library used by the component is nivo.js, a javascript charting library based on React and D3.js. Specifically, the ResponsiveBarchart class of @nivo/bar is utilized to create the barchart. This class has the functionality of automatically resizing the chart based on the window size.

> https://www.npmjs.com/package/@nivo/bar

In the component, the following parameters are set to customize the bar chart:

- _data_: The expected dataset is set for the chart method so that it can create the bar chart.
- _keys_: The keys consist of each unique research chair in the dataset. This parameter is essential, so the groups in the bar chart are correctly displayed.
- _indexBy_: The indexBy value determines the variable in the dataset, which is used as the x-axis value. In this case, the x-axis value is “Jahr”.
- _colors_: This parameter is filled with a custom color theme to match the overall chart color scheme.
- _axisBottom_: The custom x-axis is configured only to show ticks every five years. If more years are represented in the future, the tickValues of the new years must be added.
- _axisLeft_: With this parameter, the y-axis is customized to have a legend text.

## barchart.tsx

The `research_output-barchart` component is then further used by the `barchart.tsx` component, which gets the data and exports a new React component consisting of the barchart and the data. This React component is then imported in the Browse Chart section of the website as the completed barchart.

# Data for Research Output

The data used for the Research Output chart is taken from the _FLK_Web_ from the _data_bar_chart_research_output_ table.

It consists of the number of publications per year split between each IS research chair.

The data is fetched in the `index.tsx` file by the `getServersideProps` function and then routed from this top component all the way down to the `barchart.tsx` component.