**Proposed Documentation & Issue Tracking Structure**
# Overview
* [Large PNG](https://github.com/covidgraph/documentation/blob/master/diagrams/Documentation%20and%20Issues.png)
* [Graph File](https://github.com/covidgraph/documentation/blob/master/diagrams/Documentation%20and%20Issues.graphml)

![Proposed Documentation and Issue Tracking Structure](https://github.com/covidgraph/documentation/blob/master/diagrams/Documentation%20and%20Issues.png)

# Audiences
## General Public
* Main source of information is CovidGraph.org
* Selected users responsible for updating content
## End Users
* Main source of information is CovidGraph.org
* Selected users responsible for updating content
## CovidGraph Collaborators
### General Project Documentation
* Documentation Wiki is main source of information
* Selected users maintain general structure but anyone can update/contribute
### Application and Data Sources 
* Individual repo README's & code commentary are main source of information 
* Contributors are responsible for documenting their work in an appropriate place
* Issues are linked to individual repos but managed on single ZenHub board

***
# Actions
## ZenHub
1. Remove existing GitHub projects
1. Create a single CovidGraph Board in ZenHub
1. Update existing and create new guidance detailing how to filter, search and create new issues from ZenHub.
1. Use-Cases and Data-Sources tracked as Epics - any related issues linked to Epic
1. Dedicated pipelines for Use-Cases and Data-Sources (can have separate pipelines for suggested/loaded data-sources)
1. Use labels to show suggested data sources and loaded data sources
1. Create project level labels to ensure consistency
1. Issues can be created and linked to any repo directly from ZenHub
1. Create issue templates for each repo. Standardise where possible (e.g. bug reports - what should be requested?). Use templates to assign default owners and labels.

## Data Sources & Applications
1. Migrate data-source issues to github/motherlode
1. Create an issue template to capture details of each data source (what should be included)
1. Website friendly descriptions managed in CovidGraph_org repo
1. Update individual repo wikis to redirect to main wiki
1. Expand Conventions to specify requirements around README & documenting work.
1. Pro-actively route conversations from Riot/Matrix to issues, README files or wiki pages.

## Website
1. Move all Website content held in GitHub files to github/covidgraph_org/website-content
1. Update Website to use new location.
1. Restrict write access to covidgraph_org repo

