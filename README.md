<img src="profile.svg" width="100%" alt="Morad El-Nahla — AI Engineer">

I build **AI agents and retrieval systems for Arabic and English**. I’ve built a shopping assistant that understands Egyptian Arabic and a hospital simulator that shows how moving beds between departments affects wait times.

**Open to AI engineering roles** · Egypt · [LinkedIn](https://www.linkedin.com/in/morad-elnahla/) · [Email](mailto:moradelnahla@gmail.com)

## Selected projects

| Project | Engineering highlights |
| :--- | :--- |
| **[TIX](https://github.com/morad-elnahla/TIX)** | An Egyptian Arabic shopping assistant keeps track of budgets and product choices. Query expansion raised Recall@5 from [97.1%](https://github.com/morad-elnahla/TIX/blob/main/eval/baseline_retrieval_round12_no_expansions.json) to [99.0%](https://github.com/morad-elnahla/TIX#testing) on 104 offline queries. |
| **[Hospital Digital Twin](https://github.com/morad-elnahla/hospital-digital-twin)** | In a seven-agent simulation with synthetic data, moving three ER beds to a ward reduced its shortage from **9 beds to 6** but increased ER wait times. |
| **[Cottonil BI](https://github.com/morad-elnahla/HVIA_Cottonil)** | Retail managers can compare sales and margins in Arabic across **1.14 million sales records**. [Python calculates the metrics](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/src/metrics.py) before the language model explains them. |
| **[FinCon RAG](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG)** | For financial policy questions, the [retrieval pipeline](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG/blob/main/src/generation/chain.py) combines BM25 and vector search, reranks passages and cites the relevant sections. |
| **[Kayfa Sales Agent](https://github.com/morad-elnahla/sales-agent)** | A bilingual course advisor helps learners compare [13 learning paths](https://github.com/morad-elnahla/sales-agent/blob/main/data/json/kayfa_roadmaps.json). Its [monitoring dashboard](https://github.com/morad-elnahla/sales-agent/blob/main/monitoring.py) tracks tool calls, latency and cost per reply. |
| **[Abo Setta](https://github.com/morad-elnahla/HVIA-abosetta)** | An [independent audit](https://github.com/morad-elnahla/HVIA-abosetta/blob/main/audit/reference.py) matched **415 of 415** retail report totals to their source records across six reporting windows. |

## How I evaluate bilingual search

> متى يتم تصعيد تأخر خروج المرضى؟  
> *When should a discharge delay be escalated?*

The hospital simulator searches policies written in English. I added English search terms to Arabic questions while keeping citations tied to the original text. On a fixed test set, the expected policy appeared in the top three results for **10 of 10 Arabic questions**, up from 0 of 10. English stayed at 10 of 10.

[See the 20 test questions](https://github.com/morad-elnahla/hospital-digital-twin/blob/master/data/rag_eval_questions.json) · [Reproduce the evaluation](https://github.com/morad-elnahla/hospital-digital-twin/blob/master/docs/RAG_EVAL.md)

## Engineering background

**Tools** · Python, SQL, LangGraph, PydanticAI, FastAPI, PostgreSQL, Docker, GitHub Actions

**Internships** · ZAWolf (hospital simulation), HVIA (retail analytics), Kayfa (AI sales assistant)

**BSc in Artificial Intelligence** · Kafr El-Sheikh University, 2026

For my [team graduation project](https://github.com/morad-elnahla/MURA-multiclass-xray-classifier), I fine-tuned DenseNet169 to classify X-rays across 14 MURA classes. The model achieved **78.3% top-1 accuracy** and **0.774 macro F1** on 3,197 test images.
