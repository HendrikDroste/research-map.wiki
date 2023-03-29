This repository is home to the Interactive Research Map. It was created as part of a project seminar during winter term 2022/23. The Research Map visualizes and contextualizes research output of the Department of Information Systems of the University of Muenster. To understand how it was created you can browse through the following Wiki articles. If you want to learn about the initial setup, please refer to the _README.md_'s [Getting Started](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/develop/README.md#L6) section.

## Preface

The objective of the documentation of the project seminar "Interactive Research Map" is …

I. To give the designers who will develop the product in the future a complete overview of the software architecture and technical implementation of the software.

II. To fully explain to the lecturers, in the sense of the teaching assignment, which decisions regarding software development and project management were made in the process of product development, and to critically reflect on the decisions made.

In the documentation, therefore, both the product and the product development process are documented. Based on these objectives, the documentation is structured as follows:


1. **Introduction**
    1. [Project goals](/1.-Introduction/1.1.-Project-goals)
    2. [Project environment](/1.-Introduction/1.2.-Project-environment)
    3. [Procedures in the project](/1.-Introduction/1.3.-Procedures-in-the-project)
2. **Project Planning**
    1. [High level architecture](/2.-Project-Planning/2.1.-High-level-architecture)
    2. [Architectural Decisions](/2.-Project-Planning/2.2.-Architectural-Decisions)
3. **Frontend**
    1. [User Design and Statemanagement](3.-Frontend/3.1.-User-Design-and-Statemanagement)
    2. [Component Hierarchy](/3.-Frontend/3.2.-Component-Hierarchy)
    3. Components
       1. [Introduction](/3.-Frontend/3.3.-Components/3.3.1.-Introduction)
       2. [Component Tree](/3.-Frontend/3.3.-Components/3.3.2.-Component-Tree)
       3. [Search](/3.-Frontend/3.3.-Components/3.3.3.-Search)
    4. Graphs
       1. [Structure of IS Department Sunburst](/3.-Frontend/3.4.-Graphs/3.4.1.-Structure-of-IS-Department-Sunburst)
       2. [Topic Network](/3.-Frontend/3.4.-Graphs/3.4.2.-Topic-Network)
       3. [Topic Trends Linechart](/3.-Frontend/3.4.-Graphs/3.4.3.-Topic-Trends-Linechart)
       4. [Topic Overview Wordcloud](/3.-Frontend/3.4.-Graphs/3.4.4.-Topic-Overview-Wordcloud)
       5. [Research Output Bar Chart](/3.-Frontend/3.4.-Graphs/3.4.5.-Research-Output-Bar-Chart)
       6. [Co Author Network](/3.-Frontend/3.4.-Graphs/3.4.6.-Co-Author-Network)
       7. [Authors wordcloud](/3.-Frontend/3.4.-Graphs/3.4.7.-Authors-wordcloud)
    5. Frontend Data
        1. [API routes](/3.-Frontend/3.5.-Frontend-Data/3.5.1.-API-routes)
        2. [Database connection](/3.-Frontend/3.5.-Frontend-Data/3.5.2.-Database-connection)
4. **Backend**
    1. Backend Data
        1. [MongoDB](/4.-Backend/4.1.-Backend-Data/4.1.1.-MongoDB)
        2. [Meilisearch](/4.-Backend/4.1.-Backend-Data/4.1.2.-Meilisearch)
        3. [CRIS Exporter](/4.-Backend/4.1.-Backend-Data/4.1.3.-CRIS-Exporter)
    2. [Automated Data Enrichment](/4.-Backend/4.2.-Automated-Data-Enrichment)
    3. Data Science
        1. [Translator](/4.-Backend/4.3.-Data-Science/4.3.1.-Translator)
        2. [Top2Vec Procedure for topic identification](/4.-Backend/4.3.-Data-Science/4.3.2.-Top2Vec-Procedure-for-topic-identification)
        3. [Trend Chart Pipeline](/4.-Backend/4.3.-Data-Science/4.3.3.-Trend-Chart-Pipeline)
        4. [Institute Wordcloud](/4.-Backend/4.3.-Data-Science/4.3.4.-Institute-Wordcloud)
        5. [Authors wordcloud](/4.-Backend/4.3.-Data-Science/4.3.5.-Authors-wordcloud)
        6. [Related Documents](/4.-Backend/4.3.-Data-Science/4.3.6.-Related-Documents)
        7. [Topic Network](/4.-Backend/4.3.-Data-Science/4.3.7.-Topic-Network)
        8. [Author Network](/4.-Backend/4.3.-Data-Science/4.3.8.-Author-Network)
        9. [Artificial Keywords](/4.-Backend/4.3.-Data-Science/4.3.9.-Artificial-Keywords)
        10. [Preprocessing](/4.-Backend/4.3.-Data-Science/4.3.10.-Preprocessing)
    4. [Deployment](/4.-Backend/4.4.-Deployment)
5. **Reflection**
    1. [Reflection of the project goals](/5.-Reflection/5.1.-Reflection-of-the-project-goals)
    2. [Reflection of the project procedures](/5.-Reflection/5.2.-Reflection-of-the-project-procedures)
    3. [Next steps and challenges](/5.-Reflection/5.3.-Next-steps-and-challenges)

