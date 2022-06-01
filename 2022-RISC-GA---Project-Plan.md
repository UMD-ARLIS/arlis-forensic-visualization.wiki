### Needs for Knowledge Management
With an increased wealth of public reports about world events in both news and social media, analysts who use reports to summarize trends for policymakers are challenged to absorb and reason over large swaths of reports in timely ways. To reduce this burden, there is an increased interest in knowledge management technologies to create explicitly structured representations of document data (e.g., [knowledge graphs](https://en.wikipedia.org/wiki/Knowledge_graph), [semantic web](https://en.wikipedia.org/wiki/Semantic_Web)); these allow data-driven inferences across documents, entities, objects, and properties nested within these structures. Beyond this, commonly curated and archived knowledge bases allow for interoperability across analysts and purposes. 

### Capability Gaps

Knowledge graphs impose explicit structure to data, exposing a wealth of information that is traversable. However, consumers of this information within the policy domain may struggle to utilize programmatic methods for knowledge graph exploitation (i.e., [sparql](https://en.wikipedia.org/wiki/SPARQL#:~:text=SPARQL%20(pronounced%20%22sparkle%22%20%2F,Description%20Framework%20(RDF)%20format)) and understand fundamental principles of highly structured graph data (i.e., [RDF/OWL](https://www.w3.org/OWL/)). To realize effective, interoperable knowledge management and exploitation, data access and visualization must be simple, directable, and support research/analytical workflows that policy researchers use. Over a decade of research and lessons learned indicate that graph visualization remains a hard problem. Where acyclic directed network graphs can be easy to navigate within node-link visualizations (at small scales), the complexity of knowledge graphs require approaches that transform or abstract knowledge graphs in more simpler formats with less dimensionality. Furthermore, forensic visualizations must support different analytical workflows for different kinds of reasoning:
- Confirmatory Reasoning and Hypothesis Testing: A researcher has observed a trend from one source of data and seeks to find evidence that the same trend is true of other data. This requires being able to look for examples in a new dataset that confirm a trend or that provide a counter-example.
- Exploratory Reasoning: A researcher wants to establish and find new trends, and stumble upon information.
- Statistical Reasoning: A researcher wants to understand quantifiable base-rates and compare to new trends. The most robust type of statistical reasoning in Bayesian. 

## Objective

2022 ARLIS RISC interns will develop a series of visualization examples that can be stand-alone, organized into a workflow (e.g., dashboard), or establish how stand-alone visualizations might be used in research/analytic workflows for policy related decisions. Each example should establish how it supports the above reasoning types. Interns are encouraged to use public, robust, open-sources to their fullest extent, and encouraged to explore multiple languages and frameworks in implementing examples. In order to keep development centered on timely challenges, Project GA will focus on a Responsible AI use-case, using public data from the [Artificial Intelligence Incident Database (AIID)](https://incidentdatabase.ai/?lang=en). The AIID contains a corpus of news reports regarding incidents involving in AI that result in societal harm, broadly defined. This is a timely challenge for policy makers in understanding how AI should be governed within supply chain, utilities, media, and governments themselves.  

## Approach

2022 ARLIS RISC Students will work with existing open-source libraries to develop modular, and highly customizable visualization libraries. These libraries will be immediately valuable to the use-case (and to the AIID effort), and ideally, broadly generalizable for other related use-cases. We will use a growing corpus of news reports characterizing AI Incidents across the globe (see [AIID](https://incidentdatabase.ai/?lang=en)). To bootstrap and expedite experimentation Project GA will utilize existing visualization frameworks, to be determined (c.f. [Plotly/Dash](https://dash.plotly.com/introduction), [Ploty-r](https://plotly.com/r/), [D3.js](https://d3js.org/), [Apache Superset](https://superset.apache.org/)), as well as standalone libraries to meet specific needs (e.g., [LineUp](https://jku-vds-lab.at/tools/lineup/)). Project GA will also work directly with the AIID and potentially Analyst communities for needs documentation, in advance of visualization. ARLIS RISC Interns will:

- Utilize open-source utilities 
- Existing data available open source related to Artificial Intelligence Incidents 
- Experiment with importing AIID into Graph Databases to serve client visualizations (e.g., [Neo4j](https://neo4j.com/developer/graph-database/))
- Bootstrap experimentation with existing visualization implementation examples (see REFS)

### Assumptions:

1. 2022 ARLIS RISC interns will use existing FOSS libraries (e.g., [Plotly/Dash](https://dash.plotly.com/introduction), [Ploty-r](https://plotly.com/r/), [D3.js](https://d3js.org/), [Apache Superset](https://superset.apache.org/)
1. 2022 ARLIS RISC interns will work directly with AIID leadership to understand needs for knowledge management in the AI Incident Use-Case
1. 2022 ARLIS RISC interns will have direct access to the AIID data through [public repositories](https://github.com/responsible-ai-collaborative/aiid)
1. 2022 ARLIS RISC interns will have access to a working taxonomy for AI Incidents (i.e., [CSET](https://incidentdatabase.ai/taxonomy/cset)).

## Tasks:

...

| Task | Description | Accountable | Manager |
|---|---|---|---|
| name | descr. | `githubId`, | `  |


## Milestones:

| Task | Description | Entrance | Exit | Date |
|---|---|---|---|---|
|  |  |  |  | |


## References:
1. [LineUp Example](https://github.com/UMD-ARLIS/DevSecOps_OpenSource)
1. [Plotly Dash Example][(https://github.com/sindresorhus/awesome#readme](https://github.com/UMD-ARLIS/incubator-flagon-distill/tree/distill_toolkit_refactor/Dashboard)
1. [Superset Example](https://github.com/UMD-ARLIS/superset)

































