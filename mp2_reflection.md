## MP2 Reflection

# What worked
The most satisfying part of the project was seeing the entire RAG pipeline work end-to-end after implementing each function individually. In the notebook, I first built and tested the functions one at a time: loading the corpus, chunking documents, generating embeddings, creating the Qdrant collection, ingesting vectors, retrieving chunks, and finally generating answers. By the time I moved to mp2_rag.py, most of the core logic was already proven.

I was particularly impressed by the retrieval quality of text-embedding-3-small. Even with a relatively small corpus of five Sherlock Holmes stories and only 75 chunks, the system consistently retrieved the correct story. During validation, all five questions matched the expected source story. Questions about Victor Hatherley, Irene Adler, and the Blue Carbuncle all routed to the correct document without any special tuning. The retrieval quality was better than I expected for such a simple implementation.

# What didn't work
Most of my challenges were not related to RAG concepts themselves but to environment and integration issues. The biggest issue occurred when connecting to Qdrant. I initially received connection errors and spent time checking my code before discovering that my Qdrant Cloud cluster had been suspended. Once I reactivated the cluster, the exact same code worked.

I also encountered differences between the version of Qdrant used in the starter instructions and the version installed in the lab environment. The example referred to search(), but my environment required query_points(). Debugging this required inspecting the actual objects returned by Qdrant and adapting the retrieval code accordingly.

Another issue appeared during validation. My answers were working correctly, but validation expected a "source" field inside each citation object. Because I had initially returned only title, section, and score, validation would not have worked until I corrected the citation structure.


# What I'd change
If I had another five hours, I would spend that time improving chunking rather than modifying the retrieval model. My current approach uses fixed-size chunks with overlap and assigns the document title as the section for every chunk. This works, but it ignores the natural structure of the stories.

A more advanced version would detect story section headings such as "The Mysterious Engagement", "The Hydraulic Press", or "The Trail of the Goose" and store those as metadata. That would make citations more informative and could improve retrieval precision because the model would have richer context about where information appears in the story.

# One surprise
The biggest surprise was how much effort went into debugging and validating the pipeline compared to writing the actual code. Implementing the seven TODO functions was straightforward once I understood the RAG workflow. The harder part was tracking down issues such as missing environment variables, differences between notebook and terminal execution, a suspended Qdrant cluster, and API changes in newer library versions.

Another surprise was that the validation framework focuses primarily on source matching rather than answer wording. Several of my learner questions achieved perfect source matching but lower fact-match scores because the model paraphrased the answer instead of repeating the exact phrases listed in expected_facts. This helped me understand an important lesson about RAG evaluation: retrieval quality and answer quality are related, but they are not always measured the same way.