CovidGraph is an open source, open platform with a number of ways to access the data.CovidGraph is a Neo4j graph database. Neo4j, and others, provide a number of tools for interacting directly with data held in a neo4j database. While these are the most direct route into the data they generally require some knowledge of the Cypher query language.

Neo4j also offer [comprehensive guidance on getting started with Cypher and Neo4j databases](https://neo4j.com/resources/).

### Connection Settings
Where a database url, username and password are required by any of the tools below, use the bolt connection string and account details from either of the following:
* [Production Server](https://github.com/covidgraph/documentation/wiki/Database-details#production-server)
* [Dev/Test Server](https://github.com/covidgraph/documentation/wiki/Dev-Test-server)

### Neo4j Browser
The quickest way to get started is to use the Neo4j browser which is available online via a read-only user account.

* Production: **https://covid.petesis.com:7473**
* Dev/Test: **https://dev.covidgraph.org:7473/**

Additional guidance on using Neo4j and Cypher, including some tutorials, can be found directly in the browser under the 'doc'

To help you get started we have a page of [helpful queries](https://github.com/covidgraph/documentation/blob/master/helpful-queries.md).

### Neo4j Bloom

[Neo4j Bloom](https://neo4j.com/bloom/) "_is s an easy-to-use graph exploration application for visually interacting with Neo4j graphs_" and can be used to access CovidGraph online.
* Production: **https://covid.petesis.com:7473/browser/bloom/**
* Dev/Test: **https://dev.covidgraph.org:7473/browser/bloom**

**Note that an account with full access is required to access Bloom. Please [get in touch](https://covidgraph.org/contact) if you would like to explore CovidGraph using Bloom.**

### Neo4j Desktop

The Neo4j desktop can be downloaded for free from the [Neo4j website.](https://neo4j.com/download/) and offers additional features to the online Neo4j browser.

### yWorks Data Explorer for Neo4j
* url: https://www.yworks.com/neo4j-explorer/

### Derivo


### CovidGraph Applications

You can currently browse CovidGraph data using the [Visual Graph Explorer] (developed by [yWorks](https://www.yworks.com/)) [Additional guidance on using the Visual Graph Explorer](https://github.com/covidgraph/visual-graph-explorer/blob/master/docs/vge-guidance.md).

With support from [yWorks](https://www.yworks.com/) and [Structr](https://structr.com/), we are actively developing a more fully featured application designed to help users find and exploit new connections in our data sets. Our road map is based on the use cases we have compiled with input from the various user groups. We always welcome additional feedback, comments, suggestions or additional developers to help out.

* [Anonymous User]
* [Authenticated User](https://github.com/covidgraph/documentation/issues/70)
* [Researcher](https://github.com/covidgraph/documentation/issues/35)
* [Patent Lawyer](https://github.com/covidgraph/documentation/issues/37)
