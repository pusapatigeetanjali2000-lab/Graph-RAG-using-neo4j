# Graph-RAG-using-neo4j
Graph rag using Neo4j


# Complete GraphRAG Flow
Movie Documents
      ↓
Chunking
      ↓
LLM extracts entities + relationships
      ↓
Neo4j Knowledge Graph
      ↓
User Question
      ↓
Question → Cypher
      ↓
Neo4j retrieves connected facts
      ↓
Retrieved facts + question → LLM
      ↓
Final Answer
