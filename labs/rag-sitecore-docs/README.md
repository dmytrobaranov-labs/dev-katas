# Block 6 Lab — RAG over Sitecore documentation (Azure AI Search)

Dec 8, 2026 · Dmytro Baranov

**Status:** `AI-generated · To verify`

## Goal

In 12 weeks (December 14, 2026 – March 7, 2027, \~83 h), build a RAG question-answering system over the public Sitecore documentation, with search and answer quality measured in numbers. The lab targets a GenAI/RAG Engineer role at an IT outsourcing company (saved "for later" on December 8) and any AI Engineer role with Azure.

The final artifact is a repository in dmytrobaranov-labs containing:

- an ingestion and indexing pipeline: HTML and PDF, OCR, metadata, chunking;
- an index in Azure AI Search with keyword, vector and hybrid search and the semantic ranker;
- an ASP.NET Core API: answers with links to sources, an "I don't know" fallback, guardrails;
- an eval set of \~100 questions and an evaluation script that runs in CI;
- a README with comparison tables: chunking, embedding models, cloud and open-weight models.

The corpus is chosen because it is your domain: you know the questions and the right answers better than any other candidate, and that is the hardest part of a good eval set.

## Workload

The RAG lab runs in the background: 5 h a week until Block 5 (bank) and the ad tech lab are done, then 8 h. The role is "for later", so urgent labs for live applications always come first. The estimate assumes \~40 h of study a week.

| Period | RAG (Block 6) | Block 5 (bank) | Ad tech lab | Everything else: books, MiniGembaOps/CSMS, cyber track, course |
| --- | --- | --- | --- | --- |
| Weeks 1–2 (Dec 14–27) | 5 h | \~15 h | \~8 h | \~12 h |
| Week 3 (Dec 28 – Jan 3, holidays) | 3 h | — | \~8 h | as you can |
| Weeks 4–5 (Jan 4–17) | 8 h | reviews \~2 h | \~10 h, to the end | \~20 h |
| Weeks 6–12 (Jan 18 – Mar 7) | 8 h (6 h in week 12) | — | — | \~32 h |

Rules:

- If an interview invitation comes, the RAG week moves as a whole rather than being cut. The no-code week (eval questions) still works with a reduced load.
- 8 h means two 3-hour weekday blocks plus 2 h at the weekend. Splitting it into 16 pieces of 30 minutes doesn't work: you need warm-up time for reading.
- Estimates include a \~20% buffer. If a week finishes early, the rest goes into the next week, not into new features.

## Stack and budget

Almost everything is free. The main constraint is the free tier of Azure AI Search: 50 MB per index and no semantic ranker ([limits](https://learn.microsoft.com/azure/search/search-limits-quotas-capacity), [tiers](https://learn.microsoft.com/azure/search/search-sku-tier)). Hence a corpus of \~300–500 pages and a local reranker as the main option.

| Layer | Choice | Cost |
| --- | --- | --- |
| Search | Azure AI Search, Free tier: keyword (BM25), vector, hybrid (RRF) | 0 |
| Reranking | Main option: an open-weight cross-encoder (bge-reranker) locally. Semantic ranker: one experiment on Basic for 1–2 days, then delete the service | 0 / a few $ |
| Embeddings | Azure OpenAI text-embedding-3-small; open-weight bge-m3 or nomic-embed-text via Ollama | cents |
| Generation | Azure OpenAI, an inexpensive mini-class model; open-weight 7–8B via Ollama | \~1–3 $ for the whole project |
| OCR / PDF | Azure AI Document Intelligence, F0 tier | 0 within the limit |
| Application | ASP.NET Core minimal API + Microsoft.Extensions.AI or Semantic Kernel | 0 |
| Evaluation | Python: own recall@k / MRR script + Ragas or Azure AI Foundry evaluators for groundedness | cents for the LLM judge |
| CI | GitHub Actions: eval run on a subset of 20 questions | 0 |

The corpus comes from the public Sitecore documentation (doc.sitecore.com) and public KB articles. The repository holds only scripts and eval questions, not the texts themselves, so content licensing is not an issue.

Before week 4, check in the portal which free services are still active on your Azure subscription. Set a budget alert of 10 $ on the subscription.

## Week-by-week plan

12 weeks, 83 h. Each week ends with a commit and a line in `RESULTS.md`: what was done and which metric came out. Without that line the week is not closed.

| Week | Dates | Hours | Tasks | Result of the week |
| --- | --- | --- | --- | --- |
| 1 | Dec 14–20 | 5 | Read the Azure AI Search docs: vector search, hybrid and RRF, semantic ranking, chunking. Create the repository and the Free service | Repository, README skeleton, a note on how hybrid search works in your own words |
| 2 | Dec 21–27 | 5 | Corpus ingestion: download 300–500 pages of doc.sitecore.com, HTML → clean text, metadata (product, version, section, URL) | A folder of JSON documents with metadata and a script that reproduces it |
| 3 | Dec 28 – Jan 3 | 3 | Eval set v0, no code: 50 questions from your support experience, each with a reference URL and a short correct answer | `eval/questions.jsonl` with 50 lines |
| 4 | Jan 4–10 | 8 | Chunking three ways: fixed size with overlap, by headings, semantic. Embeddings with text-embedding-3-small, loading into the index | Three indexes and a table: how many chunks and what size for each method |
| 5 | Jan 11–17 | 8 | Search evaluation script: recall@5, MRR. Compare keyword, vector, hybrid across the three chunkings | The first results table and the choice of the best combination |
| 6 | Jan 18–24 | 8 | ASP.NET Core API: search → context selection → prompt → answer with citations \[1\]\[2\]. Fallback "the documentation has no answer" when search is weak | A working `/ask` with citations |
| 7 | Jan 25–31 | 8 | Answer evaluation: groundedness, citation correctness, completeness via an LLM judge. Grow the set to 100 questions, 15 of them with no answer in the corpus | An answer-quality table and the share of correct "I don't know" answers |
| 8 | Feb 1–7 | 8 | Open-weight: bge-m3 or nomic-embed-text and a 7–8B model via Ollama, bge-reranker. Compare with the cloud on quality, latency, cost | A "cloud vs open-weight" table |
| 9 | Feb 8–14 | 8 | PDFs and scans: Document Intelligence (OCR), normalization. Structured data: the version compatibility table as filter fields in the index | Search over PDFs and a filter by product version |
| 10 | Feb 15–21 | 8 | Guardrails: protection against prompt injection in documents, filtering off-topic questions, checking that citations come from the retrieved results. Token budget, p50/p95 latency | Latency and token report, guardrail tests |
| 11 | Feb 22–28 | 8 | Regression: eval run in GitHub Actions. Analyse 3 bad answers as incidents (search, chunking or prompt?) and write postmortems | Green CI with metrics and 3 postmortems in `docs/` |
| 12 | Mar 1–7 | 6 | README: architecture diagram, final tables, conclusions, GIF demo. CV lines, answers to typical interview questions | A repository you are not ashamed to share |

Week 3 is deliberately code-free: it falls on the holidays, and writing the questions is something you can do better than anyone. A good eval set is worth more than any framework.

## Coverage of the role's requirements

The lab covers 8 of the role's 9 requirements. The ninth, English, is trained separately, but the README and postmortems in English are practice too.

- [ ] Generative AI, LLMs, RAG — weeks 6–7
- [ ] LLM orchestration, prompt engineering — week 6 (Microsoft.Extensions.AI or Semantic Kernel), week 10 (token budget)
- [ ] Azure AI Search — weeks 1, 4, 5
- [ ] Vector, semantic, keyword, hybrid search — week 5, semantic ranker on Basic
- [ ] Embedding models, chunking, retrieval optimization — weeks 4, 5, 8
- [ ] Preparing structured and unstructured data — weeks 2, 9
- [ ] Evaluation, guardrails, hallucination mitigation, fallback — weeks 3, 6, 7, 10, 11
- [ ] Choosing and configuring LLMs and embeddings, including open-weight — week 8
- [ ] Analytical, problem-solving, communication, English — postmortems in week 11, README in week 12

## What to show in the interview

Three short stories with numbers work best when you talk about the lab. Rehearse them out loud in English in advance, 1–2 minutes each:

1. **Measurement, not impressions.** "I compared three chunking methods and three search modes; hybrid with heading-based chunking raised recall@5 from X to Y." The numbers come from weeks 4–5.
2. **Analysing a bad answer.** One postmortem from week 11: symptom → hypotheses → which layer the cause is in → what you changed → a regression test. Your RCA experience applies directly here.
3. **From support content to RAG.** At Sitecore you rewrote tickets into KB articles for the ServiceNow AI agent and checked whether the suggester helped. Then you built such a system yourself and measured it from the engineer's side.

On the CV the lab goes as a separate project with a link to the repository. The line holds the stack and one or two numbers from `RESULTS.md`, with no adjectives.
