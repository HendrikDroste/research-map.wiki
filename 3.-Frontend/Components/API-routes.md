# Introduction

Due to some technical and architectural decisions we decided to use api routes in addition to server side data loading techniques. For example for some views only data specific (e.g.,coauthornetwork) is needed. Therefore it is handy to just load the specific data instead of loading all data and then filtering afterwards.

## API routes in next.js

In next api functionality can be implemented in files under the /api folder every api route can then be fetched by the following mechanism:

```
domainOfApp/api/nameofroute
```

next also allows dynamic routing by using brackets in the file name

For example if a file [userid].js would exist in a subfolder /user, one could access some data of the user with the id 1 by accessing the application with the following url:

```
domainOfApp/api/1
```

# Routes

In the following the different routes are divided accordingly to the file structure of the application

## coauthor

- [authid.js]
    - Through this route the coauthor data for a single author (identified through its authorid in the url) can be accessed

## dashboard

- dashboard.js
    - For the dashboard on the starting page the current amount of publications, authors and chairs are being fetched

## latestPublications

- [authorid.js]
    - Through this route the recent publications of a single author (identified through its authorid in the url) can be accessed

## publication

- [id.js]
    - Through this route information about a single publication (identified through its publicationid in the url) can be accessed

## searchrec

- authorrec.js
    - Through this route 7 randomly selected authors are returned
- themerec.js
    - Through this route 4 randomly selected publications are returned
- topicrec.js
    - Through this route 7 randomly selected topics are returned. By selecting a large sample size (100) it is ensured, that enough keywords are in the quantity that is returned.

## wcloudauthor

- [authid].js
    - Through this route the wordcloud data for a single author (identified through its authorid in the url) can be accessed