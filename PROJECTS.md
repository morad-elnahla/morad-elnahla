# Morad El-Nahla · Selected work

[GitHub profile](https://github.com/morad-elnahla) &nbsp; · &nbsp; [TIX case study](#tix) &nbsp; · &nbsp; [Hospital Digital Twin case study](#hospital-digital-twin)

| Project | What I built | Inspect on GitHub |
| --- | --- | --- |
| [TIX](https://github.com/morad-elnahla/TIX) | Egyptian Arabic product search with follow-up questions | [Conversation tests](https://github.com/morad-elnahla/TIX/blob/main/tests/test_customer_followups.py#L54-L68) |
| [Hospital Digital Twin](https://github.com/morad-elnahla/hospital-digital-twin) | A seven-agent simulator and bilingual policy search | [20 test results](https://github.com/morad-elnahla/hospital-digital-twin/blob/master/docs/rag_eval_results.json) |
| [Cottonil BI](https://github.com/morad-elnahla/HVIA_Cottonil) | Arabic retail analytics across 1.14 million records | [Dashboard](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/photo/1.png) · [Follow-up test](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/tests/test_assistant_regression.py#L106-L114) |
| [FinCon RAG](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG) | Hybrid policy search with section citations | [Search code](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG/blob/main/src/retrieval/hybrid_search.py) · [Benchmark](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG/blob/main/data/golden_eval_set.json) |
| [Kayfa](https://github.com/morad-elnahla/sales-agent) | A bilingual course advisor with CRM handoff | [Conversation](https://github.com/morad-elnahla/sales-agent/blob/main/images/2.png) · [Monitoring](https://github.com/morad-elnahla/sales-agent/blob/main/monitoring.py) |
| [Abo Setta](https://github.com/morad-elnahla/HVIA-abosetta) | Financial reporting with 415 reconciliation checks | [Dashboard](https://github.com/morad-elnahla/HVIA-abosetta/blob/main/docs/images/showcase-dashboard.png) · [Audit](https://github.com/morad-elnahla/HVIA-abosetta/blob/main/audit/reference.py) |
| [Clinova AI](https://github.com/morad-elnahla/MURA-multiclass-xray-classifier) | X-ray classification across 14 classes, built with a team of eight | [Model evaluation](https://github.com/morad-elnahla/MURA-multiclass-xray-classifier#readme) |

## TIX

**Product search in Egyptian Arabic** · Volunteer engineer for an e-commerce startup · Pre-launch

[Repository](https://github.com/morad-elnahla/TIX) &nbsp; · &nbsp; [Example conversations](https://github.com/morad-elnahla/TIX#features) &nbsp; · &nbsp; [Evaluation code](https://github.com/morad-elnahla/TIX/blob/da1cacc71a2ce0e6b16f71b92247a5ca9d952e6c/eval/retrieval.py#L216-L272)

> هات تفاصيل المنتج التاني  
> *Show me the second product.*

In the [regression test](https://github.com/morad-elnahla/TIX/blob/main/tests/test_customer_followups.py#L54-L68), the shopper sees a dress followed by a blue shirt. Asking about the second product should return the shirt. Running a fresh search could change the order of the results. I kept the catalog IDs in display order so the assistant could look up the item the shopper meant. A request like “show me the women's options on the same budget” also carries the price filter into the next search.

### How much did query expansion help?

A shopper might describe a shoe in Arabic while the store lists it in English. I added Arabic and English aliases to the hybrid search index. The [indexer](https://github.com/morad-elnahla/TIX/blob/da1cacc71a2ce0e6b16f71b92247a5ca9d952e6c/tix/index.py#L52-L77) checks each product's ID, name and catalog path before applying its aliases. If the listing changes, the old aliases no longer apply.

I compared both versions on the same 104 offline queries. A hit means that at least one of the first *k* results matched an expected product ID or catalog path.

| Retrieval metric | Without expansion | With expansion |
| --- | ---: | ---: |
| Recall@5 | 101/104 (97.1%) | **103/104 (99.0%)** |
| Recall@20 | 102/104 (98.1%) | **104/104 (100%)** |

Expansion recovered two more top-five matches. One query still needed more than five results to find a match. These figures measure retrieval on the captured queries. They don’t tell us how often shoppers complete a purchase.

[Baseline](https://github.com/morad-elnahla/TIX/blob/da1cacc71a2ce0e6b16f71b92247a5ca9d952e6c/eval/baseline_retrieval_round12_no_expansions.json) · [December release results](https://github.com/morad-elnahla/TIX#testing) · [Setup](https://github.com/morad-elnahla/TIX#start)

Run the evaluation from the TIX repository root after setup.

```sh
python -m eval.retrieval --cassette latest --expansions data/expansions.json
```

## Hospital Digital Twin

**Bed allocation and bilingual policy search** · AI Engineer Intern at ZAWolf

[Repository](https://github.com/morad-elnahla/hospital-digital-twin) &nbsp; · &nbsp; [Simulation code](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/hospital_agents/bed_flow.py#L210-L247) &nbsp; · &nbsp; [Policy search](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/hospital_agents/policies.py#L185-L209)

### What happens if the ward borrows three beds from the ER?

I built a FastAPI simulator that runs seven agents in parallel. I tested four bed allocations with synthetic data. In one scenario, the ward shortage fell from **9 beds to 6**, and **ER wait times increased**.

To isolate the effect of capacity, I ran the same simulated patient arrivals and service times through both configurations. Comparing the ward and the ER together made it clear where the extra waiting time went.

### How can an Arabic question find an English policy?

> متى يتم تصعيد تأخر خروج المرضى؟  
> *When should a discharge delay be escalated?*

The policies are in English. I added English search terms to Arabic questions before the BM25 lookup. The answer can still cite the original passage, including its page and section.

| Expected source in the first three results | Before | After |
| --- | ---: | ---: |
| Arabic questions | 0/10 | **10/10** |
| English questions | 10/10 | **10/10** |

This small test covers 20 fixed questions. It checks whether the search found the expected source. Clinical review of the [machine-translated vocabulary](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/data/rag_arabic_query_map.json) is still pending.

[Questions](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/data/rag_eval_questions.json) · [Results by question](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/docs/rag_eval_results.json) · [Evaluation notes](https://github.com/morad-elnahla/hospital-digital-twin/blob/c9b039dec156ddd6b6b259b8cefa4a802828d1bb/docs/RAG_EVAL.md)

Run the evaluation from the hospital repository root after setup.

```sh
python db/evaluate_rag.py --k 3
```

## More projects

### [Cottonil BI](https://github.com/morad-elnahla/HVIA_Cottonil) · Retail analytics

At HVIA, I built an Arabic assistant for comparing sales, margins and inventory across **1.14 million sales records**. [Python calculates the metrics](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/src/metrics.py) before the model explains them. In the [conversation test](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/tests/test_assistant_regression.py#L106-L114), a manager asks for Cairo sales in September, then “والربح؟” (*And profit?*). The assistant keeps both Cairo and September until the manager switches to Alexandria.

### [FinCon RAG](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG) · Financial policy search

I combined keyword and vector search to find passages in IFRS, US GAAP and internal policies. The [retrieval pipeline](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG/blob/main/src/generation/chain.py) reranks the passages and loads their parent sections so analysts can check each answer against its source.

### [Kayfa](https://github.com/morad-elnahla/sales-agent) · Course recommendations

I built a bilingual assistant that helps learners compare fees and prerequisites across **13 learning paths**. It saves a summary and next steps to the CRM. I tracked latency, tool calls and estimated cost per reply in a [monitoring dashboard](https://github.com/morad-elnahla/sales-agent/blob/main/monitoring.py).

### [Abo Setta](https://github.com/morad-elnahla/HVIA-abosetta) · Reporting API

I set up FastAPI and PostgreSQL with Docker Compose and automated report checks in GitHub Actions. An [independent calculation](https://github.com/morad-elnahla/HVIA-abosetta/blob/main/audit/reference.py) matched **all 415 totals** against source records across six reporting windows.

### [Clinova AI](https://github.com/morad-elnahla/MURA-multiclass-xray-classifier) · X-ray classification

For our eight-person graduation project, I fine-tuned DenseNet169 on 14 MURA classes. The model identifies the body region and flags abnormalities. It achieved **78.3% top-1 accuracy** and **0.774 macro F1** on 3,197 test images.

---

[Back to profile](https://github.com/morad-elnahla) &nbsp; · &nbsp; [All repositories](https://github.com/morad-elnahla?tab=repositories)
