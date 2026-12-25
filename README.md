<img src="profile.svg?v=2" width="100%" alt="Morad El-Nahla · AI Engineer building AI agents and search systems for Arabic and English">

<p align="center">
  <a href="https://www.linkedin.com/in/morad-elnahla/"><img src="assets/linkedin.svg" width="118" alt="LinkedIn"></a>
  <a href="mailto:moradelnahla@gmail.com"><img src="assets/email.svg" width="123" alt="Email Morad"></a>
  <a href="https://github.com/morad-elnahla?tab=repositories"><img src="assets/repos.svg" width="146" alt="Browse my repositories"></a>
</p>

### Selected projects

<p align="center">
  <a href="https://github.com/morad-elnahla/TIX"><img src="assets/tix.svg" width="408" alt="TIX · Egyptian Arabic shopping assistant · 99.0% Recall@5 on 104 offline queries"></a>
  <a href="https://github.com/morad-elnahla/hospital-digital-twin"><img src="assets/hospital.svg" width="408" alt="Hospital Digital Twin · Seven agents simulate bed transfers with synthetic data"></a>
  <a href="https://github.com/morad-elnahla/HVIA_Cottonil"><picture><source media="(prefers-color-scheme: light)" srcset="assets/cottonil-light.svg"><img src="assets/cottonil.svg" width="408" alt="Cottonil BI · Explore 1.14 million sales records in Arabic"></picture></a>
  <a href="https://github.com/morad-elnahla/Echo_INC_Milestone_RAG"><picture><source media="(prefers-color-scheme: light)" srcset="assets/fincon-light.svg"><img src="assets/fincon.svg" width="408" alt="FinCon RAG · Financial policy search with section citations"></picture></a>
  <a href="https://github.com/morad-elnahla/sales-agent"><picture><source media="(prefers-color-scheme: light)" srcset="assets/kayfa-light.svg"><img src="assets/kayfa.svg" width="408" alt="Kayfa · Bilingual sales assistant for 13 learning paths with CRM integration"></picture></a>
  <a href="https://github.com/morad-elnahla/HVIA-abosetta"><picture><source media="(prefers-color-scheme: light)" srcset="assets/abosetta-light.svg"><img src="assets/abosetta.svg" width="408" alt="Abo Setta · All 415 report totals matched the source data"></picture></a>
</p>

### My toolkit

<p align="center">
  <img src="assets/stack-1.svg" width="408" alt="Python, LangGraph, PyTorch, FastAPI">
  <img src="assets/stack-2.svg" width="408" alt="Streamlit, MongoDB, PostgreSQL, Docker">
</p>

### About me

I'm based in **Egypt** and open to **AI engineering roles**. During internships at **ZAWolf**, **HVIA** and **Kayfa**, I built tools for hospital simulation, retail analytics and course recommendations.

I earned my BSc in Artificial Intelligence at **Kafr El-Sheikh University** in 2026. For my [team graduation project](https://github.com/morad-elnahla/MURA-multiclass-xray-classifier), I fine-tuned DenseNet169 to classify X-rays across 14 classes.

<details>
<summary><strong>Engineering notes</strong> · Implementation and evaluation</summary>

- **TIX** · A shopper can ask “هات تفاصيل المنتج التاني” (“Show me the second product”). The assistant resolves the item using its catalog ID from the previous results. Query expansion raised Recall@5 from [97.1%](https://github.com/morad-elnahla/TIX/blob/main/eval/baseline_retrieval_round12_no_expansions.json) to [99.0%](https://github.com/morad-elnahla/TIX#testing) on 104 offline queries.
- **Hospital Digital Twin** · Adding English search terms to Arabic questions improved top-three policy retrieval from 0/10 to 10/10 for Arabic. English held at 10/10. [See the 20 questions](https://github.com/morad-elnahla/hospital-digital-twin/blob/master/data/rag_eval_questions.json) · [Reproduce the evaluation](https://github.com/morad-elnahla/hospital-digital-twin/blob/master/docs/RAG_EVAL.md)
- **Cottonil BI** · [Python calculates branch metrics](https://github.com/morad-elnahla/HVIA_Cottonil/blob/main/src/metrics.py) before the model explains them. The assistant carries date and branch filters across turns.
- **FinCon RAG** · The [retrieval pipeline](https://github.com/morad-elnahla/Echo_INC_Milestone_RAG/blob/main/src/generation/chain.py) combines BM25 and vector search, reranks passages and retrieves their parent sections.
- **Kayfa** · The [monitoring dashboard](https://github.com/morad-elnahla/sales-agent/blob/main/monitoring.py) records tool calls, latency and estimated cost per reply across [13 learning paths](https://github.com/morad-elnahla/sales-agent/blob/main/data/json/kayfa_roadmaps.json).
- **Abo Setta** · An [independent audit](https://github.com/morad-elnahla/HVIA-abosetta/blob/main/audit/reference.py) compared 415 totals with source records across six reporting windows.
- **X-ray classification** · The model achieved 78.3% top-1 accuracy and 0.774 macro F1 on 3,197 MURA test images.

</details>

<details>
<summary><strong>GitHub activity</strong> · 2026 snapshot</summary>

<img src="assets/activity.svg" width="100%" alt="273 GitHub contributions from January 1 through December 24, 2026. Monthly counts from January to December were 0, 19, 9, 16, 0, 81, 1, 12, 5, 44, 52 and 34.">

</details>
