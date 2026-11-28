# Graph-RAG-using-neo4j
Graph rag using Neo4j

Check the link below
https://console.neo4j.io/projects/adcbfde2-59ec-4f10-abcb-bd1165073e17/studio/query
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
<img width="1366" height="768" alt="Screenshot (1378)" src="https://github.com/user-attachments/assets/bc8d7cf0-b9e9-44ec-b0a5-b9a1f07474a5" />
<img width="1366" height="768" alt="Screenshot (1379)" src="https://github.com/user-attachments/assets/8533e5b3-5f56-4f98-80b3-234e620c23cc" />
<img width="1366" height="768" alt="Screenshot (1380)" src="https://github.com/user-attachments/assets/cd2271f9-8ba3-4dcc-86fc-29ce2c27e9fe" />
<img width="1366" height="768" alt="Screenshot (1381)" src="https://github.com/user-attachments/assets/432359cf-f632-4369-8a1c-91cf764652f5" />
<img width="1366" height="768" alt="Screenshot (1382)" src="https://github.com/user-attachments/assets/e4a383d5-63ee-47e0-8ed0-a7a673a04e44" />
