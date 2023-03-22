The interactive researchmap offers different views that are related to the four different functions of the map:

## Function: Chart

### View Structure of IS Department

screenshot einfügen @Leo Pu 

Tooltip text einfügen und weiter ausformulieren (3-4 Sätze) @Gabriel Sobotta 

This chart shows the publications sorted by chairs at the top level. After the chair level, the publications are assigned to the professors. On the next level, the publications are categorized by year. On the lowest level the publications can be selected by clicking on them. Then a publication tab appears in which the publications are displayed.

### Topic Network

screenshot einfügen @Leo Pu 

Tooltip text einfügen und weiter ausformulieren (3-4 Sätze) @Gabriel Sobotta 

The network chart shows research topics in information systems and their connections. Similar topics are displayed close to each other.

### Topic Trends

screenshot einfügen @Leo Pu 

Tooltip text einfügen und weiter ausformulieren (3-4 Sätze) @Gabriel Sobotta 

The linechart shows the number of publications per year on selected topics. A topic consists of three related keywords. Up to three topics can be displayed in the chart at the same time using the drop-down menus, showing the trend of the topics over the years. If a datapoint is clicked, the corresponding publications are revealed. 

### Topic Overview

screenshot einfügen @Leo Pu 

Tooltip text einfügen und weiter ausformulieren (3-4 Sätze) @Gabriel Sobotta 

The wordcloud represents an overview of the institute's activities. The more frequently a word appears in the publications, the more prominently it is displayed.

### Research Output

screenshot einfügen @Leo Pu 

Tooltip text einfügen und weiter ausformulieren (3-4 Sätze) @Gabriel Sobotta 

The bar chart represents the number of published publications of the Institute of Information Systems per year. The number of publications per year is broken down for each chair individually.

## Function: Search

### Empty Search

screenshot einfügen @Leo Pu 

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @Fabian Streit 

### Search Result

screenshot einfügen @Leo Pu 

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @Fabian Streit 

## Function: Publication

### Publication View

screenshot einfügen @Leo Pu 

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @Fabian Streit 

## Function: Author

### Author View

screenshot einfügen @Leo Pu 

kurztext einfügen, der diese ansicht aus User-Perspektive beschreib (3-4 Sätze) @Fabian Streit 

## Relation of views and states

As one can see in the figure, what the user sees depends on the states defined in “tabContext.tsx”, “chartContext.tsx”, “searchContext.tsx“, “publicationContext.tsx” and “authorContext.tsx”. Depending on what strings are stored in theses contexts, the user sees different views of the interactive research map. In the figure, the diamond-nodes represent the type of context, and the “normal” nodes represent all valid entries of the context in the diamond node above. The leaves of the tree correspond to one of the views that are defined above. The node “tab?” corresponds to “tabContext.tsx”, the node “chart?” corresponds to “chartContext.tsx”, the node “query?” corresponds to “searchContext.tsx”, the node “publication?” corresponds to “publicationContext.tsx” and the node “author?” corresponds to “authorContext.tsx”. As one can see, the states are organized in a hierarchy. For example, if the “tabContext.tsx” is set to “browse”, it depends on the “chartContext.tsx”, what is displayed to the user.

![States.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4753c535-81f9-42e8-813a-0337b2ca2f06/States.png)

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

![Zustandsdiagramm.drawio.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6717b6f3-7c26-4b40-b9a2-3443611bbab1/Zustandsdiagramm.drawio.png)

The color indicates which context is affected by the click. Note that this figure does not have colors for the change of variables stored in “tabContext.tsx” and “tabHiddenContext.tsx”. There is no need to display this with an extra color, because the variables in these contexts are always changed when an arrow points from a view onto a different view. Consequently, the only arrows that do not result in a state change in both tabcontexts are the ones that point from a view onto the same view. Furthermore, note that this figure is incomplete because it does not show arrows that correspond to a click on tab-button. The figure does not contain these arrows to ensure readability.

With this figure, one can explain, why the approach to implement the “empty publication/author” constraint is sufficient. The constraint was defined as: “The “tabContext.tsx” can only be set to “publication” if the “publicationContext” is not set to none and the “tabContext.tsx” can also only be set to “author” if the “authorContext.tsx” is not none.” This constraint was implemented by not showing the clickable publication-tab-button when the “publicationContext.tsx” is set to none and not showing the author-tab-button when the “authorContext.tsx” is set to none. As already explained the program only contains state-switches that are shown in the figure and the state-switches due to a click on a tab-button. All switches in the figure that lead to the publication view/author view (i. e. set the “tabContext.tsx” to “publication”/”author”) also set a valid entry in the “publicationContext.tsx”/”authorContext.tsx”. Thus, the only way to set the “tabContext.tsx” to “publication” is by clicking on the tab-button for publications/authors. But due to these button only being displayed when the “publicationContext.tsx”/”authorContext.tsx” it not set to none, there is no access an empty publications/author-tab and consequently the constraint is fulfilled.