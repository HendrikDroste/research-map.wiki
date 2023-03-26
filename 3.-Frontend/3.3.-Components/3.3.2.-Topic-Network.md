# Introduction

The network chart shows research topics in information systems and their connections. Similar topics are displayed close to each other. By clicking on a topic, this topic will be searched in the search tab to find publications belonging to this topic.

Its main purpose is to give the user the option to explore every topic and connections between these topics by scrolling through the network. It is mainly an explorative chart, especially useful for people who don’t know what the IS department is researching.

The network chart is shown in the browse charts section of the website.

For information about the coauthor network, see coauther_network.

# Components

The following two components are used for the Topic Network Chart.

- [`topic-network.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/topic-network/topic-network.tsx)
  - implementation of the network component
- [`networkchart.tsx`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/frontend/next-flk/pages/components/index/tab_charts/topic-network/networkchart.tsx)
  - fill network component with data to create React component, which is imported in the Chart Section of the website

## topic-network.tsx

The following section deals with the technical details of the topic-network component, which is used in order to create the network chart.

### Technical Explanations

The `topic-network`component uses the d3.js library to implement the network chart.

Because the network is a force-directed graph, the layout is determined by the d3.js force layout (https://github.com/d3/d3-force). After generating the force layout, the network chart is drawn onto an HTML Canvas element. Because of the large size of the network consisting of more than 1000 nodes and 2500 links, the visualization with SVG elements was not practical because too many elements were rendered, causing lags on the website. Therefore, a canvas element was used. After its creation, at first, all the links between the nodes are drawn, followed by the nodes, and finally by the labels of each node. This order ensures that the links are not drawn over the nodes, making it harder to see every node.

This network implementation was adapted and extended to fit the project further. To especially provide interactivity for the user, the following functions were added: Zoom, hovering tooltip, searching the topics, and resizing the chart accordingly.

- _Zoom_: So that the whole network chart can be displayed and all nodes are viewable, the zoom function is used to explore the network despite its enormous size. For this functionality, the d3 zoom library is used. (https://github.com/d3/d3-zoom)
- _Hover Tooltip_: When the user hovers over a topic node, a tooltip shows the user the name of this topic. The tooltip is removed if the node no longer hovers over.
- _Search Publications_: If a topic node is clicked, this topic will be searched in the search tab. For this functionality, the name of the clicked node is saved and put into the search as the current search query. Then, the tab is changed from the charts tab to the search tab, displaying the search results.
- _Resize_: To update the chart's height and width according to its parent element's size, the _useResizeObserver_ function is used. This function listens for changes in the dimensions of the parent element, and updates the width and height of the network chart canvas element. The chart is redrawn with new dimensions if the size changes.

## networkchart.tsx

The `topic-network` component is then further used by the `networkchart.tsx` component, which gets the data and exports a new React component consisting of the network and the data. This React component is then imported into the Browse Chart section of the website as the completed network chart.

# Data for Topic Network

The data used for the Topic Network is taken from the _FLK_Web_ from the _network_ table. This data consists of two arrays, namely the _nodes_ and the _links_ array.

The _nodes_ array holds each node object representing a topic. The node objects consist of the name and the group it belongs to.

The _links_ array contains the connection between the different nodes by specifying the source and target nodes.

How this data is created and processed is explained in the _Backend Network Section._

The data is fetched in the `index.tsx` file by the `getServersideProps` function and then routed from the top component all the way down to the `networkchart.tsx` component.