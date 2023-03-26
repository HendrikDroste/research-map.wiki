The interactive researchmap offers different views that are related to the four different functions of the map:

## Function: Chart

### View Structure of IS Department

![sunburst](uploads/c7afc733d329782f3377a735f75bffe0/sunburst.PNG)

The sunburst chart shows the publications sorted by chairs at the top level. After the chair level, the publications are assigned to the professors. On the next level, the publications are categorized by year. On the lowest level the publications can be selected by clicking on them. Then a publication tab appears in which the publications are displayed.

It’s purpose is to give the user the option to explore the whole IS institute. The user can explore each research chair by seeing persons publishing at this chair. Additionally, each publication published at a chair can be explored.

### Topic Network

![network](uploads/32bea6c59a4f64b332199b2af5f8a8e3/network.PNG)

The network chart shows research topics in information systems and their connections. Similar topics are displayed close to each other. By clicking on a topic, this topic will be searched in the search tab to find publications belonging to this topic.

It’s main purpose is to give the user the option to explore every topic and connections between these topics by scrolling through the network. It is mainly an explorative chart, especially useful for people who don’t know what the IS department is researching.

### Topic Trends

![trends](uploads/7099e8a64c3321bc541aae43ebe3a6f8/trends.PNG)

The linechart shows the number of publications per year on selected topics. A topic consists of three related keywords. Up to three topics can be displayed in the chart at the same time using the drop-down menus, showing the trend of the topics over the years. If a datapoint is clicked, the corresponding publications are revealed.

It’s purpose is to give the user the option to explore different topics the IS institute is researching, and seeing the popularity of these topics over time. 

### Topic Overview

![wordcloud](uploads/9f6056aaa39d1ce797214601946a2c3b/wordcloud.PNG)

The wordcloud represents an overview of the institute's activities. The more frequently a word appears in the publications, the more prominently it is displayed.

### Research Output

![researchoutput](uploads/63269f31bffc1912f9fac6bcafa5541e/researchoutput.PNG)

The bar chart represents the number of published publications of the Institute of Information Systems per year. The number of publications per year is broken down for each chair individually.

It’s purpose is therefore to give the user a quick overview of the research activity and the chairs which are publishing the most.

## Function: Search

### Empty Search

![emptysearch](uploads/fde4d68ab32af9e594b453d9352df16c/emptysearch.PNG)

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @fstreit 

### Search Result

![search](uploads/52439678621ce0fbaa5ff0a5c05ea1f8/search.PNG)

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @fstreit   

## Function: Publication

### Publication View

![publikationsansicht](uploads/fcbe79b207fed333ad37a497eb47a805/publikationsansicht.PNG)

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @ekuhlman  

## Function: Author

### Author View

![autorenansicht](uploads/5b41b1c1facbc11b290a65b706311d72/autorenansicht.PNG)

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @ekuhlman  

## Relation of views and states

As one can see in the figure, what the user sees depends on the states defined in “tabContext.tsx”, “chartContext.tsx”, “searchContext.tsx“, “publicationContext.tsx” and “authorContext.tsx”. Depending on what strings are stored in theses contexts, the user sees different views of the interactive research map. In the figure, the diamond-nodes represent the type of context, and the “normal” nodes represent all valid entries of the context in the diamond node above. The leaves of the tree correspond to one of the views that are defined above. The node “tab?” corresponds to “tabContext.tsx”, the node “chart?” corresponds to “chartContext.tsx”, the node “query?” corresponds to “searchContext.tsx”, the node “publication?” corresponds to “publicationContext.tsx” and the node “author?” corresponds to “authorContext.tsx”. As one can see, the states are organized in a hierarchy. For example, if the “tabContext.tsx” is set to “browse”, it depends on the “chartContext.tsx”, what is displayed to the user.

![States](uploads/4f2bd43b6de3864b18dab5d6a534cfb7/States.png)

Due to this architecture, the program is also able to save “hidden” states. For example, if the user is in the view “Structure of IS Department” und clicks on the “Search”-Tab, the “tabContext.tsx” is set to “search” but the “chartContext.tsx” is still set to “sunburst”. Consequently, if the user then clicks on the “Charts”-Tab, the program restores the ”hidden” state and displays the “Structure of the IS Department”-view again because the “chartContext.tsx” is still set to “sunburst”.

In the figure, there are two leaves (i. e. two combinations of states) that display nothing to the viewer. These two combinations are edge cases. They appear immediately when the user starts the program (opens the website). These cases describe the phenomenon that the “tabContext.tsx” is set to “publication” but not “publicationID” is stored in “publicationContext.tsx” or the “tabContext.tsx” is set to “author” but no “authorID” is stored in the “authorContext.tsx”. These cases would result in an empty publication or author view. To avoid these cases, we define a constraint. The “tabContext.tsx” can only be set to “publication” if the “publicationContext” is not set to none and the “tabContext.tsx” can also only be set to “author” if  the “authorContext.tsx” is not none. This constraint is implemented by not showing the clickable publication-tab-button when the “publicationContext.tsx” is set to none and not showing the author-tab-button when the “authorContext.tsx” is set to none. In the further course of the documentation a statechart will be explained that validates why this approach is sufficient to implement the constraint.

Having explained the logic behind all states, here is list of all contexts with their valid entries:

- tabContext.tsx
    - browse
    - search
    - publication
    - author
- chartContext.tsx
    - sunburst
    - network
    - linechart
    - wordloud
    - barchart
- searchContext.tsx
    - none
    - some query (can be any string)
- publicationContext.tsx
    - none (see the edge case explained above)
    - some publicationID (any publicationID from the FLK-Web-Database is a valid entry of this context)
- authorContext.tsx
    - none
    - some authorID (any authorID from the FLK-Web-Database is a valid entry of this context)
- tabHiddenContext.tsx
    - browse
    - search
    - publication
    - author

This list shows another context (tabHiddenContext.tsx) that has not been explained yet. The function of this context is to enable to program to navigate backwards. In the publication-view as well as in the author-view there is an arrowback-button. This button navigates the user to the previously visited tab. To implement that function, the previously visited tab needs to be stored somewhere (in this context). Whenever a tabswitch takes place, the old tab is stored in “tabHiddenContext.tsx” and the new tab is stored in “tabContext.tsx”

### State-Switches

The program has several views and related states. This section aims to explain the connection between these views and how a change of a view affects the different variables stored in each context. There are multiple ways to switch between views. The simplest way is to click on the of the tab-buttons on top of the window. These buttons are accessible in all views of the interactive research map. A click on one of the buttons will result in a change of the variable stored in “tabContext.tsx” and “tabHiddenContext.tsx”, but it wont affect any of the other contexts. However, due to its interactivity the research map offers many other possibilities to switch between views that do change what is stored in the other contexts. This figure shows what actions result in changes of variables stored in contexts.

![Zustandsdiagramm.drawio](uploads/a35aee89cefcfcfeb3dc4eead7ec6186/Zustandsdiagramm.drawio.png)

The color indicates which context is affected by the click. Note that this figure does not have colors for the change of variables stored in “tabContext.tsx” and “tabHiddenContext.tsx”. There is no need to display this with an extra color, because the variables in these contexts are always changed when an arrow points from a view onto a different view. Consequently, the only arrows that do not result in a state change in both tabcontexts are the ones that point from a view onto the same view. Furthermore, note that this figure is incomplete because it does not show arrows that correspond to a click on tab-button. The figure does not contain these arrows to ensure readability.

With this figure, one can explain, why the approach to implement the “empty publication/author” constraint is sufficient. The constraint was defined as: “The “tabContext.tsx” can only be set to “publication” if the “publicationContext” is not set to none and the “tabContext.tsx” can also only be set to “author” if the “authorContext.tsx” is not none.” This constraint was implemented by not showing the clickable publication-tab-button when the “publicationContext.tsx” is set to none and not showing the author-tab-button when the “authorContext.tsx” is set to none. As already explained the program only contains state-switches that are shown in the figure and the state-switches due to a click on a tab-button. All switches in the figure that lead to the publication view/author view (i. e. set the “tabContext.tsx” to “publication”/”author”) also set a valid entry in the “publicationContext.tsx”/”authorContext.tsx”. Thus, the only way to set the “tabContext.tsx” to “publication” is by clicking on the tab-button for publications/authors. But due to these button only being displayed when the “publicationContext.tsx”/”authorContext.tsx” it not set to none, there is no access an empty publications/author-tab and consequently the constraint is fulfilled.