# Finance Chatbot - PropertyLoop AI/ML Task
## Architecture: Deterministic Data-First Approach
Instead of using a traditional RAG pipeline, I designed a deterministic data-first architecture where all calculations are performed directly on the structured CSV data using Pandas, and the LLM is only used for natural language understanding and response generation. This eliminates hallucinations and ensures strict grounding in the provided data. At no point does the LLM retrieve, infer, or compute information directly from the raw datasets; it only receives pre-computed results for natural language formatting.

Architecture Flow:
User Question
    ↓
Intent Detection (LLM extracts: metric, fund, time period)
    ↓
Pandas Computation (deterministic, exact)
    ↓
If result exists → LLM phrases the answer naturally
Else → Return "Sorry cannot find the answer"
