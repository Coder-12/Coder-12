# Aklesh Mishra

**Research Engineer | LLM Post-Training, Evaluation & Reliable Agent Systems**

I work at the intersection of **reward modeling, reasoning-model evaluation, verifiable post-training, and agentic AI engineering**. My projects emphasize reproducible experiments, trustworthy feedback signals, controlled baselines, and failure analysis—not just headline benchmark scores.

## Selected research

- **[High Accuracy Without Verification](https://github.com/Coder-12/stable-outcome-reward-modeling)** — Audited my own pairwise reward model and found two scorer defects, leakage from reserved questions and label shortcuts that solve the task without a model. Withdrew the earlier 96.3% result and published the correction with fixed, tested code. [Report](https://github.com/Coder-12/stable-outcome-reward-modeling/blob/main/paper/High_Accuracy_Without_Verification.pdf) · [Dataset](https://huggingface.co/datasets/LossFunctionLover/orm-pairwise-preference-pairs)
- **[Verifiable Agentic RL Lab](https://github.com/Coder-12/verifiable-agentic-rl-lab)** — Built a strict symbolic verifier and evaluated a small reasoning model using sampling, LoRA, and GRPO. On 200 frozen Countdown tasks, untouched-model greedy success was **4.5%**, versus **23.0% best-of-8 verifier selection** (an inference-time comparison). Controlled RLVR runs **did not establish reliable held-out correctness gains**; the negative result and limitations are documented.
- **[MAGI-RM](https://github.com/Coder-12/magi-rm)** — Shared-encoder reward-model pipeline on OPT-1.3B with solution-level and step-level heads over 5,801 LLM-labeled GSM8K solution chains. Audited it, fixed a pooling bug that gave every input the same representation, and added regression tests. Trained-model performance is not yet established.

## Agentic and LLM systems

- **[Nexus RAG](https://github.com/Coder-12/nexus-rag)** — Domain-specific retrieval-augmented question answering with dense + BM25 retrieval, reranking, citations, refusal handling, and evaluation workflows.
- **[MARCS](https://github.com/Coder-12/MARCS)** — Research prototype for LLM-assisted code review, journaled patch application, recovery, safety checks, and traceable reports; not presented as production-hardened.
- **[SERA](https://github.com/Coder-12/SERA)** — Research-paper ingestion pipeline with arXiv retrieval, PDF processing, embeddings, and metadata storage.

**Current direction:** execution-verified Python code repair and agent training, starting with authentic-task feasibility and independent verification; supervised adaptation and RL are conditional on evidence.

**Technical focus:** Python · PyTorch · Transformers / PEFT / TRL · LoRA / GRPO · LLM evaluation · RAG / retrieval · FastAPI · Docker

**Interested in:** research engineering and applied AI engineering roles spanning LLM evaluation, alignment/post-training, and reliable agents.

[LinkedIn](https://linkedin.com/in/akleshmishra) · [Hugging Face](https://huggingface.co/LossFunctionLover) · **Email:** akleshmishra7@gmail.com
