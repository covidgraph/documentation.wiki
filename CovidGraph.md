# Development Server
Neo4j have kindly provided hosting for a development server. See [Dev Test Server](https://github.com/covidgraph/documentation/wiki/Dev-Test-server) for more details.
# CovidGraph Production Server
## Connection Details
The database is hosted on covid.petesis.com with a public read only user.

* Neo4j browser: **https://covid.petesis.com:7473**
* Bolt URL: **bolt://covid.petesis.com:7687**
* user: **public**
* password: **corona**

## Neo4j User
Note that the neo4j user account is restricted to members of the Data Sources room. This is to prevent any inadvertent or unannounced changes to the Graph. 

## Bloom 
Bloom is running at https://covid.petesis.com:7473/browser/bloom/ 
(neo4j user needed, not for public user)

## Schema
The schema describes the structure of the graph data. The linked schema diagram was created with yEd Live and can be viewed in an [interactive diagram editor provided by yWorks.](https://www.yworks.com/yed-live/?file=https://gist.githubusercontent.com/yGuy/27c2412bbf0724464c396fe2dc2a6851/raw/1bbd411619478ba1d500cea079de4d25ce947707/CovidGraphSchemaCleaned)

## Data Sources
The list of data sources and their status is tracked as a [GitHub Project](https://github.com/covidgraph/documentation/projects/1).

## Adding data
[Adding your own data to the graph](https://github.com/covidgraph/documentation/wiki/Adding-your-own-data-to-the-graph)

## Queries
[Helpful Queries](https://github.com/covidgraph/documentation/blob/master/helpfull-queries.md)