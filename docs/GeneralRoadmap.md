<!-- Website that shows you all events  about relate topics to tech, with integrated AI. -->
Detail:
- Frontend that shows all the cards of the events, official page of the event + easy add to calendar
- Avoinding deduplication: For MVP: Use title + date + location as a composite unique key

---

Features:
1. The Scraper (The Ingestor)
Tech: crawl4ai + Python.
Job: Wake up, railway cron job, hit Luma(for mvp)/Eventbrite/Google in general and  scroll to load lazy-loaded events, grab the HTML, and convert it to clean Markdown (use markitdown or crawl4ai).
The Handover: It sends a POST request to your Railway FastAPI endpoint with the payload.

2. The Brain (LangGraph State Machine)
This isn't just a script; it’s a workflow.
Node A (The Evaluator): Takes the markdown. Asks Llama 3: "Is this a technical event or a generic party?"
Node B (The Extractor): If it's tech, extract the structured data (Date, Location, Speaker, tags, score and summary).
DB write => Plain Python.
Why LangGraph? Because if the extraction fails or the data is incomplete, the graph can "loop back" and try a different prompt or flag it for manual review.

3. The Oracle (The AI Answerer)
This is your RAG (Retrieval-Augmented Generation) layer.
Tech: FastAPI + pgvector.
Job: When a user asks "Is there anything for Rust devs this week?", the system:
Converts the question into a vector (embedding).
Searches your Postgres DB for events with similar embeddings.
Feeds those specific event Markdowns into Llama 3 to give a "human" answer.


---

Tech Stack:
Backend 
- FastAPI
- LangGraph

Fronted
- TS
- Tailwind



Next steps: 
  1. Luma scraper → full pipeline → frontend showing events                                                  
  2. Add Eventbrite                                                                                          
  3. Add Tavily as a "catch-all" discovery layer for events not on those platforms  1. Luma scraper → full pipeline → frontend showing events                                                  
  2. Add Eventbrite                                                                                          
  3. Add Tavily as a "catch-all" discovery layer for events not on those platforms