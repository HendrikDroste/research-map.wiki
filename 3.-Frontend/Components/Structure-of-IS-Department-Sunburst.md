# Introduction

The sunburst chart shows the publications sorted by chairs at the top level. After the chair level, the publications are assigned to the professors. On the next level, the publications are categorized by year. On the lowest level the publications can be selected by clicking on them. Then a publication tab appears in which the publications are displayed.

It’s purpose is to give the user the option to explore the whole IS institute. The user can explore each research chair by seeing persons publishing at this chair. Additionally, each publication published at a chair can be explored.

Therefore, the IS institute can be explored by seeing which chair publishes the most and by further clicking through the different chairs and persons.

The sunburst chart is shown in the browse charts section of the website.

# Components

The following three components are used for the Structure of IS Department Sunburst..

- [`structure_IS_department-sunburst.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/structure_IS_department-sunburst/structure_IS_department-sunburst.tsx)
    - implementation of the sunburst component
- [`publicationContextSetter.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/structure_IS_department-sunburst/publicationContextSetter.tsx)
    - used to save the clicked publication and show the user this publication in the publication tab.
- [`sunburstchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/structure_IS_department-sunburst/sunburstchart.tsx)
    - fill sunburst component with data to create React component, which is imported in the Chart Section of the website

## structure_IS_department-sunburst.tsx

The following section deals with the technical details of the `structure_IS_department-sunburst`

component, which is used in order to create the sunburst. 

### Technical Explanations

The `structure_IS_department-sunburst` component uses the d3.js library to implement the sunburst.

The sunburst component is an adaption of this zoomable sunburst implementation.

> [https://observablehq.com/@d3/zoomable-sunburst](https://observablehq.com/@d3/zoomable-sunburst)
> 

Basic Functionality:

The dataset is modified by d3’s hierarchy method and partition method, which calculate size and position of all arc elements. Then an arc generator is used, to draw each sunburst part element. The clicked function recalculates the position of each sunburst element, to only show its children elements, when this element is clicked.

This zoomable sunburst implementation was adapted and extended to fit the project. To especially provide interactivity for the user, the following functions were added: Hovering tooltip, searching the publications and resizing the chart accordingly.

- *Hover Tooltip*: When the users hovers over a sunburst part, a tooltip is displayed showing the user the full name of this chair, person or publication. The tooltip is removed, if the sunburst part is no longer hovered over.
- *Search Publications*: If a publication on the last level is clicked, this publication will be shown in the publications tab. For this functionality, the `publicationContextSetter` component is used.
- *Resize*: To update the height and width of the chart according to the size of its parent element, the *useResizeObserver* function is used. This function listens for changes in the dimensions of the parent element, and updates the width and height of the chart svg element. The chart is redrawn with new dimensions, if the size changes.

## publicationContextSetter.tsx

This component is a helper component used to implement the switch from the charts tab to the publication tab, where the clicked publication then is displayed.

Therefore, in this component, the id of the clicked publication is saved and the current tab is set to publications, so that the user now sees the publications tab with the information of the clicked publication displayed.

## sunburstchart.tsx

The `structure_IS_department-sunburst` component is then further used by the `sunburstchart.tsx` component, which gets the data and exports a new React component consisting of the sunburst and the data. This React component is then imported in the Browse Chart section of the website as the completed sunburst chart.

# Data for Structure of IS department

The data used for the Structure Sunburst is taken from the *FLK_Web* from the *inst_wi_hrchy* table. 

It is a hierarchical json file representing the structure of the research of the institute.

On the top level all chairs are listed. On the second level, each person is listed below its corresponding chair. The third level consists of the years, in which each person published an article. The last level assigns to each year the publications of each person.

The size of each sunburst part is defined by the number of publications lying on the lowest level under this sunburst part.

The following example visualizes the structure of the dataset.

```jsx
    - Institute
        - Chair 1
            - Person 1
                - Year 1
                    - Publication 1
                    - Publication 2
                    - …
                - Year 2
                    - Publication 3
                    - Publication 4
                    - …
                - Year 3
                    - Publication 5
                    - Publication 6
                    - …
            - Person 2
                - Year 1
                    - Publication 3
                    - Publication 7
                    - Publication 8
                    - …
                - Year 2
                    - …
                - Year 3
                    - …
            - Person 3
            - …
        - Chair 2
            - …
        - Chair 3
            - …
        - Chair 4
            - …
        - Chair 5
            - …
        - …
```

The data is fetched in the `index.tsx` file by the `getServersideProps` function and then routed from the top component all the way down to the `sunburstchart.tsx` component.