Thank you for contributing to the Covidgraph! This file provides some guidelines on adding data to the project.
Feel free to use the CovidGraph Data Sources room in Matrix for any further questions.

### 1. Check which data is already in the knowledge graph
* Check the definitive list of data sources in [ZenHub](https://app.zenhub.com/workspaces/the-covidgraph-board-5e9c02aa9ff5df3379cdec8c/board?labels=data%20source&repos=251283493,249963498,250642826&showPRs=false)
* If it doesn't already exist, create an issue in ZenHub in the 'covidgraph/documentation' repo (this is the default) and select the 'Data Source Template'
* Please use the following format in the issue body:

* If the data source is numeric also add the `numeric` label.
* Assign the issue to yourself and anyone else you know will be interested/working on the data source.
* If needed, add if your loading script has a dependency on other data. If you are linking your newly added data to existing nodes, check the sourceguid properties on these nodes to determine the dependencies.

### 2. Follow the guidance in the [Data Loading Template](https://github.com/covidgraph/data_template)
* Make sure your data source is registered in covidgraph/motherlode. Contact Tim Bleimehl @tim.bleimehl:meet.dzd-ev.de
### 3. Follow the suggested naming conventions for the nodes and relationships you create.
* See https://neo4j.com/docs/cypher-manual/current/syntax/naming/
* Node labels in camel case with an uppercase first letter (GeneSymbol)
* Relationships in all caps with underscores (HAS_BODY)
* properties in camel case (numberOfInfections)
### 4. Ensure data traceability
* Make sure that each node/relationship you import has these two properties:
* Add a unique sourceguid property to the nodes/relationships you create, so we can trace back where data comes from.
* If possible, add a sourceroutine property that refers to the script/query that imported the data.
### 5. Think about data modeling
* Check the existing model for the graph.
* Re-use existing node labels and relationship types if possible. If not possible, document the usecase for your node label and relationship.
* Create indexes/constraints if necessary. This will make the data faster to search, and also ensure quality (e.g. a given property must exist)
* New to graph data modeling? There’s some great material out there on which pitfalls to avoid: https://neo4j.com/blog/data-modeling-pitfalls/
