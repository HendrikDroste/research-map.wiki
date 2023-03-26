# Introduction

The search is based upon the meilisearch searchindex. The creation of aformentioned index is explained in the page x (@Hendrik Droste bitte hier passende Meili seite einfügen). For the implementation of an easy to use and intuitive search UI the open source UI library react instant search hooks created by algolia is used.

<aside>
💡 [https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/react-hooks/](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/react-hooks/)

</aside>

# Components

## search.tsx

### Purpose

This component is the central component of the search. Here all important subcomponents are used. Via its functionality the user can interact with the search, access filters and navigate through the search results (e.g., pagination).

### Technical explanation

To connect to the search index instantMeilisearch from meilisearch is imported. The connection is done by using the API key and the URI of meilisearch to identify the search client.

```jsx
const apiKey: string = process.env.NEXT_PUBLIC_MS_API_KEY!
const searchAdd: string = process.env.NEXT_PUBLIC_MS_URI!
const searchClient = instantMeiliSearch(searchAdd, apiKey)
const indexName = 'publications'
```

Via the outer <InstantSearch> component the index and the client can be used within the inner components/code.

```jsx
<InstantSearch
        indexName={indexName}
        searchClient={searchClient}
        initialUiState={{
          [indexName]: {
            query: dquery,
          },
        }}
      >
```

In the react instant search hooks component individual css can be set by accessing certain class names. The SearchBox component is stated as an example below:

```jsx
<SearchBox
          classNames={{
            root: 'flex justify-center xl:min-w-[1210px]',
            form: 'w-full flex justify-center flex-row shadow-md border-gray-100 border-2 rounded-md',
            input: 'order-2 h-14 pl-5 w-full pr-5',
            submit: 'order-1 flex items-center pl-4',
            submitIcon: 'h-7 w-7 stroke-[#647fb5]',
            reset: 'order-3 flex items-center pr-4 pl-2 ',
            resetIcon: 'h-4 w-4 stroke-[#647fb5]',
          }}
          placeholder="Search for researcher, title, topic ..."
          autoFocus={false}
        />
```

Through the noresults- and emptyquerybondary components the behavior of the application for no matching result and no search query being present is implemented. Via the fallback prompts the components to be presented are stated. 

### List of subcomponents

- noresultsboundary.tsx
- noresults.tsx
- emptyqueryboundaryboundary.tsx
- emptyquery.tsx
- hit.tsx

## hit.tsx

### Purpose

The component is used to render every single search result to the user and properly style the results.

### Technical explanation

The accordion component from materialui is used to offer a snipped type view that can be expanded if there is further interest in a result by the user.

Furthermore switches to other components are implemented such that the user can view the publication or the author of a certain result.

### Input data

The component gets the hits from the search index as an input to display the hit. Certain properties of the hit can be accessed via a dot style notation. For example the title can be accessed like in the following:

```jsx
{hit.cfTitle}
```

## filter.tsx

### Purpose

Via this component a user can apply various filters to the search results.

### Technical explanation

Three components of the react instant search hooks library are used

- ClearRefinments to clear all applied filters.
- RangeInput to enter the time span publications should fit in.
- RefinmentList to filter for one or multiple publication types.

## Boundaries

Like explained in search.tsx the following components are used as fallback if there is no search result (noresults.tsx) or there is no query present (emptyquery.tsx)

### noresults.tsx

**************Purpose**************

If the users use a query that the index returns no results for the users should be prompted accordingly.

******************************************Technical explanation******************************************

The current query is rendered in the component by loading the current search state in the component.

```jsx
const { indexUiState } = useInstantSearch()
```

### emptyquery.jsx

**************Purpose**************

If the no query is prompted by the user or a component, the user gets shown a list of random search recommendations. 

******************************************Technical explanation******************************************

In the component three components for author, theme and topic recommendations are used.

******************************************List of subcomponents******************************************

- authorrec.jsx
- themerech.jsx
- topicrec.jsx

## Recommendations

As stated above three components are used to show recommendations to the user. Those are divided into recommendations on authors, title and topic. They then all use the searchrecomnendation.tsx to display the recommendations.

### authorrec.jsx

******Purpose******

Show the user random a list of random authors from the the database.

********************Technical explanation********************

Via the useSWR function random authors are loaded into the component.

```jsx
const { data, error, isLoading } = useSWR('/api/searchrec/authorrec', fetcher)
```

This data is then mapped into the searchrecommendation component.

********Used api route********

/api/searchrec/authorrec

********************************************List of sub components********************************************

- searchrecommendation.tsx

### themerec.jsx

******Purpose******

Show the user random a list of random titles from the the database.

********************Technical explanation********************

Via the useSWR function random titles are loaded into the component.

```jsx
const { data, error, isLoading } = useSWR('/api/searchrec/themerec', fetcher)
```

This data is then mapped into the searchrecommendation component.

********Used api route********

/api/searchrec/authorrec

********************************************List of sub components********************************************

- searchrecommendation.tsx

### topicrec.jsx

******Purpose******

Show the user random a list of random topics from the the database.

********************Technical explanation********************

Via the useSWR function random topics are loaded into the component.

```jsx
const { data, error, isLoading } = useSWR('/api/searchrec/topicrec', fetcher)
```

This data is then mapped into the searchrecommendation component.

********Used api route********

/api/searchrec/topicrec

********************************************List of sub components********************************************

- searchrecommendation.tsx

### searchreccomendation.tsx

******Purpose******

Display recommendations to the user.

********************Technical explanation********************

First the current search state is loaded in the component.

```jsx
const { setIndexUiState } = useInstantSearch()
```

After the recommendation button gets clicked the current search state is manipulated to the given query.

```jsx
onClick={() => {
          setIndexUiState((prevIndexUiState) => ({
            ...prevIndexUiState,
            query: props.query,
          }))
        }}
```

********************Data input********************

The component gets the query recommendation as input.