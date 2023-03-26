## **Introduction**

The Data Enrichment Pipeline plays a crucial role in the Research Map project, designed to address missing information from the university's CRIS database, particularly keywords, abstracts, and DOI numbers. Using a combination of Web Scraping and the [Scopus API](https://dev.elsevier.com), this pipeline supplements the raw data, resulting in a more comprehensive dataset for further processing, such as translation and data science methods. This document provides a detailed overview of the pipeline, its context, motivation, and goals, as well as a deep dive into the Scopus API and Web Scraper components.

## **Context and Motivation**

The pipeline is positioned to enrich data and enable further operations on it. The primary motivation is to minimize missing data points and provide a comprehensive dataset for the Research Map application. The pipeline consists of the following steps:

1. Identifying new data by comparing the existing data in the MongoDB collections (filled data is in the collection `publication_filled`)
2. Executing the data filling pipeline (the central part of the enrichment process) combines web scraping and Scopus API to fill in missing data.
3. Processing the enriched data through preprocessing and translation pipelines (see respective wiki articles)
4. Saving the final processed data.

## **Data Filling Pipeline**

The critical component of this process is step 2, where the Data Filler program combines web scraping and Scopus API to fill in the missing data. The pipeline begins by retrieving raw data from the database and processing it to fill in missing information for each publication using the **`retrieve_information_for_publication`** method.

**Filling with Scopus API: A Deeper Look**

The Scopus API offers high-quality data retrieval, making it the preferred method for filling in the missing information. As mentioned, it operates in two search modes: DOI-search and title-author search. Here, we provide a more detailed explanation of each mode and its processes.

1. **DOI-search:**\
   This search mode takes advantage of each publication's DOI number, a unique identifier. By using the DOI, we can ensure that the correct publication information is retrieved. The DOI number is used to construct a simple Scopus query, which helps fetch the relevant data.
2. **Title-author-search:**\
   This search mode requires parsing author strings from the database, which can be complex due to the various notations used. To address this, our script contains rules to handle the most common notations. The method **`unify_author_notation`** parses and returns a list of clean author strings that are then used to create a query. The title and author names are combined into a single query, designed to be very selective (requiring the title and every author to match). In most cases, this search type returns either one or no results. However, in rare instances when multiple results are returned (e.g., due to an additional character in the title or an appendix like "Erratum"), we choose the title with the lowest Levenshtein distance to ensure the closest match.

After receiving the Scopus results, the data is parsed and converted into a format compatible with our pipeline. This approach allows us to obtain high-quality and accurate data to fill in the missing information in our dataset.

**Filling with Web Scraper: A Deeper Look**

The custom web scraper is employed as an alternative when the Scopus API cannot provide the required data. It has been specifically designed to work with [SpringerLink](https://link.springer.com), [Elsevier ScienceDirect](https://www.sciencedirect.com), and [IEEE Xplore](https://ieeexplore.ieee.org/Xplore/home.jsp), as these websites account for most of the publications. The scraper operates in two modes: DOI-based search and URL-based search.

1. **DOI-based search:** The scraper searches for the publication using its DOI number, ensuring the correct data is retrieved. The DOI number is used to find the relevant web page on the supported websites.
2. **URL-based search:** The scraper searches for the publication on a specified web page, extracting the required information directly from the HTML content.

The web scraper is designed to be modular and maintainable. Each website scraper is implemented as a class, and new website scrapers can be added as additional classes. The running code identifies if the website is compatible with the predefined scrapers, meaning the application code does not need to be modified to include new supported scrapers. To achieve this, an abstract scraper interface is utilized, which defines the methods that each specific scraper must implement.

The scraping process varies for each website. Initially, [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) (a library for web scraping that parses HTML) is employed to parse the site's content. In cases where the required information is hidden in a JSON object in the background, the scraper accesses it directly. If the data is embedded in the HTML content, Beautiful Soup is programmed to extract it.

This method yields very good results (see below for more information), but it is important to note that it only works when a URL or DOI is available. Searching for the data independently without a URL or DOI would not be reliable, as it could result in false positives and the retrieval of incorrect content.

Once the new data is obtained through either the Scopus API or web scraper, it's aggregated with the existing data. The enriched dataset is then saved and made available for further processing, such as preprocessing and translation.

### **Aggregating New Content**

After obtaining the new data through Scopus API or web scraping, it is aggregated with the existing data, and the enriched dataset is saved for further processing.

### **Conclusion**

The pipeline yields very good results. We were able to increase the number of publications with keywords by about 87% and almost doubled the number of publications with abstracts (an increase of about 99%). For DOI numbers, we achieved an increase of almost 54%. Below you can see some statistics about the results. It should be noted that our program is particularly successful with recent publications (see Figure). This may be due to the fact that researchers at the university have taken better care of the data in the latter years. The temporal course of the available data also supports this thesis. More and more recent publications already have an abstract or keywords.

|  | Reference data | Filled data | Change (absolute) | Change (in %) |
|--|----------------|-------------|-------------------|---------------|
| Abstract | 1060 | 2109 | 1049 | 98,96% |
| Keywords | 910 | 1702 | 792 | 87,03% |
| DOI | 900 | 1384 | 484 | 53,78% |

_Table: Pipeline statistics_

![keywords_abstracts](uploads/60cdfb5f1632436dd5fe4034f07be0a6/keywords_abstracts.jpg)_Figure: Pipeline statistics, Time-trend visualization_

### Use and maintenance of the program

A lot of time was invested in this pipeline to keep it as maintainable as possible later on. Especially with the web scraper, it can come to errors in the future because the scraped pages could change, and then the individual commands must be adapted. The implementations of the scraper can be found here (link xx). In this directory, you can also find the abstract scraper. You have to implement this interface if you want to implement another scraper. In the lucky case that the data is trackable in a JSON file, you can stick to the IEEE implementation because this was the case there.

There is no need for changes on the part of Scopus API. However, more fields could be imported if desired. These would then have to be adapted to the Scopus script. However, this should only be done after prior analysis and testing, as it can happen that one encounters unforeseen problems and information is not consistently delivered by Scopus (this was the case, for example, with the abstracts).

* Script [`Publication_Filler.py`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/main/Data_Prep_Pipeline/Research_Scraper/Research_Scraper_Code/Publication_Filler.py) controls the complete pipeline
  * Method `retrieve_information_for_publication` triggers the filling for a publication.
* Script [`Scopus_FLK_Wrapper.py`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/main/Data_Prep_Pipeline/Research_Scraper/Research_Scraper_Code/Scopus_FLK_Wrapper.py) contains the Scopus-related code
  * Method `search_single_publication_on_scopus_final` controls the enrichment with Scopus
* Script [`Research_Scraper.py`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/main/Data_Prep_Pipeline/Research_Scraper/Research_Scraper_Code/Research_Scraper.py) contains the web scraper-related code
  * Script [`scraper_abstract.py`](https://zivgitlab.uni-muenster.de/ml-de/teaching/ps-research-map/-/blob/main/Data_Prep_Pipeline/Research_Scraper/Research_Scraper_Code/scraper_types/scraper_abstract.py) defines the interface of the abstract scraper