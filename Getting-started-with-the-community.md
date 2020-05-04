# Communication

We use [Matrix](https://matrix.org/) to communicate. It's a free and federated Slack. [Riot](https://about.riot.im/) is the standard client for Matrix.

How to get started:

1. Download Riot or start the web app: [https://about.riot.im/downloads](https://about.riot.im/downloads)
2. When asked to login/signup: create a free account on the matrix.org homeserver
3. Join our main room:
    - Click 'explore', search for our room, click join: `#covidgraph:meet.dzd-ev.de`

It would help if you set your full name in your Riot profile and if you introduced yourself in the main room.

# Structure on Matrix

We have a main room with everyone and a couple of sub groups for specific topics. We try to organize and to make sure that everyone is in the right groups.

- CovidGraph (main room)
	- CovidGraph Communication
	- CovidGraph Infrastructure
	- CovidGraph Visualization
	- CovidGraph Data Sources
	- CovidGraph Use Cases
  - CovdidGraph Data Analysis

### Matrix and Riot Guide
https://www.snoyman.com/blog/2018/05/guide-to-matrix-riot

# Repositories

There are several repos that make up the CovidGraph Project. You can see the full list of [Repositories on the CovidGraph GitHub Team Page](https://github.com/covidgraph) but a few key repos are:
* [/covidgraph/documentation]: The project's main wiki and project level issue tracker live here. A list of suggested, in-progress and loaded data sources are tracked as epics in ZenHub.
* [/covidgraph/motherlode](https://github.com/covidgraph/motherlode): Pipeline for running all dataloader scripts for covidgraph in a controlled manner. All loaded data sources are registered with additional metadata in [data_sources_registry](https://github.com/covidgraph/motherlode/blob/master/motherlode/data_sources_registry.py)
* [/covidgraph/data_template](https://github.com/covidgraph/data_template): Template for covidgraph data loader
* [/covidgraph/visual-graph-explorer](https://github.com/covidgraph/visual-graph-explorer): A simple graph explorer leveraging yFiles for HTML, neo4j bolt, implemented using VueJS and Vuetify
* [/covidgraph/covidgraph_org](https://github.com/covidgraph/covidgraph_org): Repo for the public website https://covidgraph.org.

# Issue Tracking
We manage and track issues using ZenHub.
* [The CovidGraph Board](https://app.zenhub.com/workspaces/the-covidgraph-board-5e9c02aa9ff5df3379cdec8c/board?)
* [ZenHub Guidance](https://github.com/covidgraph/documentation/wiki/ZenHub)

# Help Wanted
* Check the Zenhub [CovidGraph Board for any issues tagged as 'help wanted'](https://app.zenhub.com/workspaces/the-covidgraph-board-5e9c02aa9ff5df3379cdec8c/board?labels=help%20wanted&repos=251283493,249963498,250642826,249955741,252452561,257212226,249677899,248512309,254379086,254310898,254353397,259324438,252660505,252680515&showPRs=false). The ZenHub board includes issues from all repos but you can filter by specific repos if you prefer.

# Website

Network & community are important. It would be great to add you to the team on our website: https://covidgraph.org/team

Please reach out to Axel Morgner (@amorgner:matrix.org). We need a picture and a short profile. You should be in our Matrix room and stay in touch with the team.
