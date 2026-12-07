# Knowledge Graph Construction Test

Although manually constructing knowledge graphs (KGs) ensures high semantic rigor, it requires human expertise, which entails high costs and limited scalability. The emergence of Large Language Models (LLMs) has opened new possibilities for automated extraction; however, challenges remain regarding factuality, semantic ambiguity, and compliance with formal schemas such as RDF, RDFS, and OWL. 

This organization presents a comparative, paired investigation of various architectures for constructing knowledge graphs from text. To establish the state of the art, a scoping review was conducted following the PRISMA protocol, synthesizing 126 primary studies into four main categories: ontology-based, prompt-based, RAG-based, and hybrid pipeline approaches. 

In the experimental phase, three operational configurations were implemented and evaluated under controlled parameters—keeping the language model and the input text dataset constant: prompt-based (direct few-shot prompting), ontology-based (few-shot prompting with queries to Wikidata ontologies via the MCP protocol), and hybrid-pipeline (a hybrid pipeline featuring an explicit named-entity disambiguation step). 

Experimental validation was supported by the development of [KGTestBench](https://github.com/KGConstructionTest/KGTestBench), a benchmark dataset comprising descriptive texts from Wikipedia, RDF graphs serialized in Turtle (curated by human evaluators), and validated SPARQL queries with deterministic reference answers. 

The resulting graphs were subjected to a dual automated evaluation protocol: an extrinsic evaluation, assessing performance in information retrieval via entity-, predicate-, and ID-based SPARQL queries; and an intrinsic evaluation, measuring the structural quality of the RDF across seven dimensions using the KGHeartBeat tool. As a result, provides a controlled comparative framework, and the open benchmark KGTestBench.
