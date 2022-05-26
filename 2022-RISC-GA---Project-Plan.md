### Needs for Knowledge Management
With an increased wealth of public reports about world events in both news and social media, analysts who use reports to summarize trends for policymakers are challenged to absorb and reason over large swaths of reports in timely ways. To reduce this burden, there is an increased interest in knowledge management technologies to create explicitly structured representations of document data (e.g., [knowledge graphs](https://en.wikipedia.org/wiki/Knowledge_graph), [semantic web](https://en.wikipedia.org/wiki/Semantic_Web)); these allow data-driven inferences across documents, entities, objects, and properties nested within these structures. Beyond this, commonly curated and archived knowledge bases allow for interoperability across analysts and purposes. 

### Capability Gaps

Knowledge graphs impose explicit structure to data, exposing a wealth of information that is traversable. However, consumers of this information within the policy domain may struggle to utilize programmatic methods for knowledge graph exploitation (i.e., [sparql](https://en.wikipedia.org/wiki/SPARQL#:~:text=SPARQL%20(pronounced%20%22sparkle%22%20%2F,Description%20Framework%20(RDF)%20format)) and understand fundamental principles of highly structured graph data (i.e., [RDF/OWL(https://www.w3.org/OWL/)). To realize effective, interoperable knowledge management and exploitation, data access and visualization must be simple, directable, and support research/analytical workflows that policy researchers use. Over a decade of research and lessons learned indicate that graph visualization remains a hard problem. Where acyclic directed network graphs can be easy to navigate within node-link visualizations (at small scales), the complexity of knowledge graphs require approaches that transform or abstract knowledge graphs in more simpler formats with less dimensionality. Furthermore, forensic visualizations must support different analytical workflows for different kinds of reasoning:
-Confirmatory Reasoning and Hypothesis Testing: A researcher has observed a trend from one source of data and seeks to find evidence that the same trend is true of other data. This requires being able to look for examples in a new dataset that confirm a trend or that provide a counter-example.
-Exploratory Reasoning: A researcher wants to establish and find new trends, and stumble upon information.
-Statistical Reasoning: A researcher wants to understand quantifiable base-rates and compare to new trends. The most robust type of statistical reasoning in Bayesian. 

## Objective

2022 ARLIS RISC interns will develop a series of visualization examples that can be stand-alone, organized into a workflow (e.g., dashboard), or establish how stand-alone visualizations might be used in research/analytic workflows for policy related decisions. Each example should establish how it supports the above reasoning types. Interns are encouraged to use public, robust, open-sources to their fullest extent, and encouraged to explore multiple languages and frameworks in implementing examples. In order to keep development centered on timely challenges   Python libraries for extracting essential information from news reports about events that will bootstrap larger endeavors for creating knowledge graphs. These multi-purpose libraries will utilize existing, open-source utilities, adapting them to extract information critical for indexing and lifting document data into larger ontologies. Examples include: extracting named organizations in ways that support authoritative indexing, sentiment-analysis like methods for establishing the severity of incidents, syntactical parsing for understand passive/active relationships (e.g., who did what to whom); and other specialized libraries specific to use cases. 

## Approach

2022 ARLIS RISC Students will work with existing open-source libraries to develop modular, and highly customizable extraction libraries. We will use a growing corpus of news reports characterizing AI Incidents across the globe (see [AIID](https://incidentdatabase.ai/?lang=en)). Given the variety of different classes of AI Incidents and the timeliness of the topic for global policy, this will serve as our driving use-cases. All libraries will be tested within an existing NLP extraction pipeline, allowing for evaluation of libraries, as well as a method for testing their ease of deployment in similar pipelines developed using open-source capabilities. ARLIS RISC Interns will:

- Utilize open-source utilities 
- Existing data available open source related to Artificial Intelligence Incidents 
- Test the accuracy, reliability, and deployability of libraries within existing NLP pipelines

### Assumptions:

1. 2022 ARLIS RISC interns will use existing utilities (e.g., [nltk](https://www.nltk.org/), [wordnet](https://wordnet.princeton.edu/))
1. 2022 ARLIS RISC interns will work directly with AIID leadership to understand needs for knowledge management in the AI Incident Use-Case
1. 2022 ARLIS RISC interns will have direct access to the AIID data through [public repositories](https://github.com/responsible-ai-collaborative/aiid)
1. 2022 ARLIS RISC interns will have access to a working onology for Adversarial AI-related incidents (see [ATLAS](https://atlas.mitre.org/) w/ engagement from developers (MITRE) 
1. 2022 ARLIS RISC interns will have access to [existing NLP processing pipelines](https://github.com/UMD-ARLIS/tika-document-ingest) and technical support from ARLIS staff.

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
1. [chinese-centric KG resources](https://github.com/shaoxiongji/knowledge-graphs)
1. [general KG resources](https://github.com/sindresorhus/awesome#readme)

































