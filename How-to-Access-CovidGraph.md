CovidGraph is an open source, open platform with a number of ways to access the data.CovidGraph is a Neo4j graph database. Neo4j, and others, provide a number of tools for interacting directly with data held in a neo4j database. While these are the most direct route into the data they generally require some knowledge of the Cypher query language.

Neo4j also offer [comprehensive guidance on getting started with Cypher and Neo4j databases](https://neo4j.com/resources/).

### Schema
The schema describes the structure of the graph data. To get the most out of CovidGraph it is helpful to understand what kind of data it contains and how it is connected. The linked schema diagram was created by [yWorks](https://www.yworks.com/) with yEd Live and can be viewed in an [interactive diagram editor provided by yWorks.](https://www.yworks.com/yed-live/?file=https://gist.githubusercontent.com/yGuy/27c2412bbf0724464c396fe2dc2a6851/raw/1bbd411619478ba1d500cea079de4d25ce947707/CovidGraphSchemaCleaned)

### Connection Settings
Where a database url, username and password are required by any of the tools below, use the bolt connection string and account details from either of the following:
* [Production Server](https://github.com/covidgraph/documentation/wiki/Database-details#production-server)
* [Dev/Test Server](https://github.com/covidgraph/documentation/wiki/Dev-Test-server)

### Neo4j User
Note that the neo4j user account is restricted to members of the Data Sources room. This is to prevent any inadvertent or unannounced changes to the Graph.

# List of Applications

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

### Neo4j Desktop Client

The Neo4j desktop can be downloaded for free from the [Neo4j website.](https://neo4j.com/download/) and offers additional features to the online Neo4j browser.

Note that the desktop uses the 4.0 javascript client while the database is 3.5.x. As a result please use [version 1.2.6 or later](https://neo4j.com/download-center/#desktop) and **use the Bolt connection specified above** Otherwise the driver uses 4.0's autodiscovery to determine if it's a cluster or single instance. Using bolt:// enforces single instance mode.

When prompted for the password select 'Encrypted Connection'.

### yWorks Data Explorer for Neo4j
* url: https://www.yworks.com/neo4j-explorer/

### Derivo


### CovidGraph Applications

You can currently browse CovidGraph data using the [Visual Graph Explorer](https://live.yworks.com/covidgraph) (developed by [yWorks](https://www.yworks.com/))

[Additional guidance on using the Visual Graph Explorer](https://github.com/covidgraph/visual-graph-explorer/blob/master/docs/vge-guidance.md).

With support from [yWorks](https://www.yworks.com/) and [Structr](https://structr.com/), we are actively developing a more fully featured application designed to help users find and exploit new connections in our data sets. Our road map is based on the use cases we have compiled with input from the various user groups. We always welcome additional feedback, comments, suggestions or additional developers to help out.

* [Anonymous User]
* [Authenticated User](https://github.com/covidgraph/documentation/issues/70)
* [Researcher](https://github.com/covidgraph/documentation/issues/35)
* [Patent Lawyer](https://github.com/covidgraph/documentation/issues/37)
