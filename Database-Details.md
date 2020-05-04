# Development Server
Neo4j have kindly provided hosting for a development server. See [Dev Test Server](https://github.com/covidgraph/documentation/wiki/Dev-Test-server) for more details.
# Production Server
The database is hosted on covid.petesis.com with a public read only user.

* Neo4j browser: **https://covid.petesis.com:7473**
* Bolt URL: **bolt://covid.petesis.com:7687**
* user: **public**
* password: **corona**

## Desktop Client
Note that the desktop uses the 4.0 javascript client while the database is 3.5.x. As a result please use [version 1.2.6 or later](https://neo4j.com/download-center/#desktop) and **use the Bolt connection specified above** Otherwise the driver uses 4.0's autodiscovery to determine if it's a cluster or single instance. Using bolt:// enforces single instance mode.

When prompted for the password select 'Encrypted Connection'.

## Neo4j User
Note that the neo4j user account is restricted to members of the Data Sources room. This is to prevent any inadvertent or unannounced changes to the Graph.

## Bloom
Bloom is running at https://covid.petesis.com:7473/browser/bloom/
(neo4j user needed, not for public user)

## Schema
The schema describes the structure of the graph data. The linked schema diagram was created with yEd Live and can be viewed in an [interactive diagram editor provided by yWorks.](https://www.yworks.com/yed-live/?file=https://gist.githubusercontent.com/yGuy/27c2412bbf0724464c396fe2dc2a6851/raw/1bbd411619478ba1d500cea079de4d25ce947707/CovidGraphSchemaCleaned)

## Data Sources
The list of data sources and their status is tracked as labelled epics on the [ZenHub CovidGraph Board](https://app.zenhub.com/workspaces/the-covidgraph-board-5e9c02aa9ff5df3379cdec8c/board?labels=data%20source&repos=251283493,249963498,250642826,249955741,252452561,257212226,249677899,248512309,254379086,254310898,254353397,259324438,252660505,252680515&showPRs=false).

## Adding data
[Adding your own data to the graph](https://github.com/covidgraph/documentation/wiki/Adding-your-own-data-to-the-graph)

## Queries
[Helpful Queries](https://github.com/covidgraph/documentation/blob/master/helpfull-queries.md)
