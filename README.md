<p align="center">
  <img src="assets/profile-header.svg" alt="Koffi Désiré Soussou — Applied machine learning. Experiments, evidence, working systems." width="100%" />
</p>

<h3 align="center">Applied Scientist / ML Engineer</h3>

<p align="center">
  Data science student at <strong>Télécom Paris</strong>.<br />
  I turn machine learning ideas into reproducible experiments and working systems —<br />
  mostly NLP, retrieval and the evaluation that tells you whether a change actually helped.
</p>

<p align="center">
  <a href="#selected-work"><strong>Selected work</strong></a> &nbsp; / &nbsp;
  <a href="https://desire-del.github.io/"><strong>Blog ↗</strong></a> &nbsp; / &nbsp;
  <a href="https://linkedin.com/in/desiresoussou/"><strong>LinkedIn ↗</strong></a> &nbsp; / &nbsp;
  <a href="https://huggingface.co/autodidacte228"><strong>Hugging Face ↗</strong></a>
</p>

## Selected work

From post-training research to retrieval systems, and the fundamentals behind them.

<table>
  <tr>
    <td colspan="2">
      <sub><strong>01 / CURRENT RESEARCH · LLM POST-TRAINING</strong></sub>
      <h3><a href="https://github.com/desire-del/faithful-question-summarization">Faithful Medical Question Summarization</a></h3>
      <p>Can a reward that penalizes <strong>lost medical jargon</strong> teach LLMs to keep the terms that matter when summarizing consumer health questions? SFT, best-of-N, DPO and GRPO, evaluated on <strong>MEDIQA 2021</strong> with ROUGE, BERTScore, SummaC and blinded human annotation.</p>
      <p><strong>Phase 1:</strong> BART-large anchor reproduces the published reference — test ROUGE-L <strong>0.289 ± 0.006</strong> over 3 seeds vs 0.293 reported — and keeps only 47% of the essential jargon: the gap the reward targets.</p>
      <p><a href="https://github.com/desire-del/faithful-question-summarization"><strong>Follow the research →</strong></a> &nbsp; · &nbsp; <code>SFT</code> <code>DPO</code> <code>GRPO</code> <code>LoRA</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <sub><strong>02 / RAG &amp; RETRIEVAL</strong></sub>
      <h3><a href="https://github.com/desire-del/finnexus">FinNexus</a></h3>
      <p>Financial RAG over SEC filings: versioned ingestion, configurable hybrid retrieval, cited answers, evaluation and observability — so retrieval changes are measured instead of assumed to help.</p>
      <p><strong>79.41% Hit@20</strong> — dense-retrieval baseline on a 136-case SEC-compatible FinanceBench subset.</p>
      <p><a href="https://github.com/desire-del/finnexus"><strong>Explore the system →</strong></a> &nbsp; · &nbsp; <code>Python</code> <code>PostgreSQL</code> <code>pgvector</code> <code>Streamlit</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><strong>03 / SEQUENCE MODELS</strong></sub>
      <h4><a href="https://github.com/desire-del/machine-translation">Neural Machine Translation</a></h4>
      <p>English → French in PyTorch, from Seq2Seq LSTMs to Bahdanau attention and Transformers, through controlled, reproducible experiments.</p>
      <p><code>PyTorch</code> <code>Attention</code></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>04 / PARAMETER-EFFICIENT NLP</strong></sub>
      <h4><a href="https://github.com/desire-del/clinical_text_sum">Medical Question Summarization</a></h4>
      <p>Flan-T5-Large fine-tuned with LoRA on MEQSum — the starting point of the research above.</p>
      <p><a href="https://huggingface.co/autodidacte228/meqsum-lora-T5-finetuned">Model ↗</a> &nbsp; <a href="https://huggingface.co/spaces/autodidacte228/meq-sum-T5-lora">Demo ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><strong>05 / VISION &amp; EXPLAINABILITY</strong></sub>
      <h4><a href="https://github.com/desire-del/xaipneumonia">XAIPneumonia</a></h4>
      <p>Chest X-ray classification, with predictions inspected through <strong>Grad-CAM, SHAP and LIME</strong> in an interactive Dash app.</p>
      <p><code>Computer vision</code> <code>XAI</code> <code>Dash</code></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>06 / ML FUNDAMENTALS</strong></sub>
      <h4><a href="https://github.com/desire-del/ml-scratch">ML from Scratch</a></h4>
      <p>Classical algorithms in <strong>NumPy</strong>, with decision boundaries, runtime measurements and bias–variance experiments.</p>
      <p><code>NumPy</code> <code>Notebooks</code></p>
    </td>
  </tr>
</table>

## Writing

Long-form notes on what I study, derived step by step — on [**desire-del.github.io**](https://desire-del.github.io/).

- [Beyond Round-to-Nearest: Understanding AdaRound Quantization from Scratch](https://desire-del.github.io/posts/adaround-quantization/)
- [From Policy Gradients to PPO](https://desire-del.github.io/posts/from-policy-gradients-to-ppo/)
- [Instruction Fine-Tuning, Step by Step with Qwen](https://desire-del.github.io/posts/instruction-fine-tuning/)

## Toolbox

<code>Python</code> <code>PyTorch</code> <code>Hugging Face Transformers</code> <code>PEFT / TRL</code> <code>scikit-learn</code> <code>PostgreSQL + pgvector</code> <code>Docker</code> <code>uv</code>

### On my workbench

Jargon-preserving rewards for **GRPO** · Retrieval failure analysis for **FinNexus** · The **Transformer** stage of the translation project.

---

<p align="center"><sub>Clear baselines. Reproducible experiments. Evidence before claims.</sub></p>
