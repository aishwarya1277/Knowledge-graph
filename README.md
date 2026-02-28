# 💕 Family Relationship Graph Chatbot

A natural language chatbot that answers questions about family relationships stored in a Neo4j graph database, powered by OpenAI and wrapped in a Gradio chat interface.

Ask questions like *"Who are the grandparents?"*, *"How is A related to B?"*, or *"Who has the most children?"* — and get instant answers in plain English.

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-Aura-008CC1?logo=neo4j&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?logo=openai&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-Chat%20UI-FF6F00?logo=gradio&logoColor=white)

---

## 🎯 What It Does

- Connects to a **Neo4j Aura** graph database containing Person nodes and their relationships (PARENT, SIBLING, SPOUSE)
- Uses **OpenAI GPT-4o-mini** to understand natural language questions and generate accurate answers
- Displays a **Gradio chat interface** with example questions and conversation history
- Handles complex relationship queries — grandparents, cousins, in-laws, uncle/aunts — all derived from the graph

---

## 🏗️ Architecture

```
User Question (Plain English)
        │
        ▼
   ┌─────────┐
   │  Gradio  │  ← Chat UI
   └────┬─────┘
        │
        ▼
   ┌──────────┐
   │  Neo4j   │  ← Load all nodes & relationships
   │  Aura    │
   └────┬─────┘
        │
        ▼
   ┌──────────────┐
   │  OpenAI LLM  │  ← Graph data in system prompt
   │  GPT-4o-mini │     + user question → answer
   └──────────────┘
        │
        ▼
   Answer (Plain English)
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Neo4j Aura** | Graph database to store family relationships |
| **OpenAI GPT-4o-mini** | LLM for understanding questions and generating answers |
| **LangChain** | LLM orchestration and Neo4j integration |
| **Gradio** | Interactive chat UI |
| **Google Colab** | Runtime environment |
| **Python** | Programming language |

---

## 📊 Graph Structure

**Nodes:**
- `Person` — properties: `name`, `gender`, `generation`, `role`

**Relationships:**
- `PARENT` — (parent) → (child)
- `SPOUSE` — between married couples
- `SIBLING` — between brothers/sisters

**Derived relationships** (handled by the LLM):
- Grandparent, Great-grandparent
- Uncle / Aunt
- Cousin
- In-laws

---

## 🚀 Getting Started

### Prerequisites

- A **Neo4j Aura** account ([neo4j.com/cloud/aura](https://neo4j.com/cloud/aura/))
- An **OpenAI API key** ([platform.openai.com/api-keys](https://platform.openai.com/api-keys))
- **Google Colab** (or any Python 3.8+ environment)

### Setup Your Neo4j Graph

1. Create a free Neo4j Aura instance
2. Open the Neo4j Browser and create your family tree:

```cypher
// Example: Create persons
CREATE (v:Person {name: "Venkathaswamy", gender: "Male", generation: 1, role: "Grandfather"})
CREATE (s:Person {name: "Subarrama", gender: "Female", generation: 1, role: "Grandmother"})
CREATE (d:Person {name: "Doctor Ranganathan", gender: "Male", generation: 2, role: "Father"})

// Example: Create relationships
MATCH (v:Person {name: "Venkathaswamy"}), (s:Person {name: "Subarrama"})
CREATE (v)-[:SPOUSE]->(s)

MATCH (v:Person {name: "Venkathaswamy"}), (d:Person {name: "Doctor Ranganathan"})
CREATE (v)-[:PARENT]->(d)
```

3. Note down your **URI**, **username**, and **password**

### Run the Chatbot

1. Open `family_chatbot.py` in Google Colab (or copy the code)
2. Run the cell
3. Enter your credentials when prompted:
   - Neo4j URI (e.g., `neo4j+s://xxxxx.databases.neo4j.io`)
   - Neo4j username (default: `neo4j`)
   - Neo4j password
   - OpenAI API key
4. The Gradio app launches with a **public shareable link**

---

## 💬 Example Questions

| Question | What It Does |
|---|---|
| Who are the married couples? | Lists all SPOUSE relationships |
| Who are Doctor Ranganathan's children? | Finds all PARENT edges from a person |
| Who has the most children? | Counts PARENT relationships per person |
| List all sibling pairs | Lists all SIBLING relationships |
| Who are the grandparents? | Traverses 2 PARENT hops |
| How is Geetha related to Venkathaswamy? | Traces the full relationship path |
| Who is not married? | Finds persons without SPOUSE edges |
| Who are the female members? | Filters by gender property |

---

## 🔑 Why Knowledge Graphs over SQL?

SQL stores data in tables — every relationship needs a JOIN. The deeper the connection, the more JOINs stack up. Want grandparents? 2 JOINs. Great-grandparents? 3 JOINs. Cousins? Even more. Queries become slow and complex.

Knowledge graphs store relationships as direct connections between nodes. Traversing from parent to child to grandchild is just walking along edges. Whether it's 1 hop or 10 hops deep, the query stays fast and readable.

---

## 📁 Project Structure

```
├── family_chatbot.py     # Main code (single file, run in Colab)
├── README.md             # This file
└── screenshots/          # App screenshots
    ├── neo4j_graph.png
    ├── gradio_chat.png
    └── gradio_answer.png
```

---

## ⚠️ Notes

- This approach loads the **entire graph into the LLM prompt**, which works great for small graphs (under ~100 nodes). For larger graphs, use LangChain's `GraphCypherQAChain` to generate Cypher queries dynamically.
- Uses `gpt-4o-mini` for cost efficiency. Switch to `gpt-4o` in the code for better accuracy on complex queries.
- The Gradio `share=True` flag generates a public URL valid for 72 hours.

---

## 📄 License

MIT License — feel free to use, modify, and share.

---

## 🙏 Acknowledgments
