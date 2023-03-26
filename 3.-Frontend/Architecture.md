This chapter aims to overview the hierarchy of all components briefly. Furthermore, the respective API routes are documented in parentheses for each component used.

Structure of Components:

- index
  - header
  - content
    - tabs
    - tabscontent
      - startingpage
        - dashboard
        - startingpagegraph
      - selectchart
        - structure_IS_department-sunburst
        - topic-network
        - topic_trends-linechart
        - d3wordloud
        - research_output-barchart
      - publications
        - publicationSnippet
        - articlesPreview
      - author
        - articlesPreview
        - wordcloud
        - coauthorNetwork
      - search
        - search
        - hit
        - filter
        - noresults
        - emptyquery
        - noresultsboundary
        - emptyqueryboundary
        - authorrec(/api/searchrec/authorrec)
        - themerec(/api/searchrec/themerec)
        - topicrec(/api/searchrec/topicrec)
        - searchrecommendation
    