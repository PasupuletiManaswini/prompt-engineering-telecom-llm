# Prompt Engineering and LLM Performance Evaluation for Telecom Knowledge Systems

How well do small, open-source language models answer **telecommunications** questions, and does the way you write the prompt make a difference?

This project tests several **prompt engineering strategies** (zero-shot, few-shot, chain-of-thought style, instruction-tuned and role-based) on three open-source LLMs. It uses **TeleQnA**, a benchmark of multiple-choice questions about 3GPP standards, 5G/LTE, networking and telecom research.

---

## What is this project?

Large language models are increasingly used as assistants in specialised fields like telecom. But telecom questions use very technical language (3GPP releases, network functions, protocols), and general-purpose models often get them wrong.

This project asks two questions:

1. **Can small open-source LLMs answer telecom multiple-choice questions correctly?**
2. **Which prompting strategy gives the best results?**

Each model reads a question with its answer options (A–E) and must reply with a single letter. Its answer is compared with the correct one to calculate accuracy.

---

## Dataset

**[TeleQnA (processed)](https://huggingface.co/datasets/ymoslem/TeleQnA-processed)** on Hugging Face: 9,000 training and 1,000 test multiple-choice questions on telecom standards and research. Each question has up to 5 options and one correct answer.

Example question:
> *Which services have high priority for support at the II-NNI? [3GPP Release 17]*
> A) Basic Voice  B) Originating Identification Presentation (OIP)  C) Malicious Communication Identification (MCID)  D) Communication Waiting (CW)  E) …

The dataset downloads automatically inside the notebook, so no files are needed.

---

## Models

| Model | Type | Size |
|---|---|---|
| [EleutherAI/gpt-neo-1.3B](https://huggingface.co/EleutherAI/gpt-neo-1.3B) | Decoder-only (causal LM) | 1.3B parameters |
| [gpt2-medium](https://huggingface.co/gpt2-medium) | Decoder-only (causal LM) | 355M parameters |
| [google/flan-t5-base](https://huggingface.co/google/flan-t5-base) | Encoder-decoder, instruction-tuned | 250M parameters |

---

## Prompting strategies

| Strategy | Idea |
|---|---|
| **Zero-shot** | Give the question and options only, and ask for one letter. |
| **Few-shot** | Add a solved example (question + answer) before the real question. |
| **Chain-of-thought style** | Tell the model to "think carefully" before answering, with a strict single-letter output format. |
| **Instruction-tuned** | Give clear step-by-step instructions on how to choose and format the answer. |
| **Role-based** | Assign a persona: *"You are a professional telecommunications engineer with deep expertise in LTE and 5G."* |

---

## Results

| Model | Strategy | Questions tested | Accuracy |
|---|---|---|---|
| GPT-Neo 1.3B | Zero-shot | 20 TeleQnA | 10% |
| GPT-Neo 1.3B | Few-shot | 20 TeleQnA | 10% |
| GPT-2 Medium | Zero-shot (expert role) | 20 TeleQnA | 10% |
| FLAN-T5 Base | Strict / CoT-style | 20 TeleQnA | **25%** |
| FLAN-T5 Base | CoT-style | 2 sample questions | 0% |
| FLAN-T5 Base | Instruction-tuned | 2 sample questions | 50% |
| FLAN-T5 Base | Role-based | 2 sample questions | 50% |

With 4–5 options per question, random guessing scores about **20–25%**.

### Key findings

- **Small general-purpose models perform at or below chance on telecom questions.** GPT-Neo and GPT-2 scored 10%. GPT-2 answered "A" for every question, which shows it was not really reasoning about the options.
- **Instruction-tuned models follow the format better.** FLAN-T5 was trained on instruction-following tasks, gave valid letters and spread its answers across options, scoring the highest (25%). That is still close to chance level.
- **Prompting alone can't make up for missing domain knowledge.** Changing the prompt style made little difference. The models simply don't know enough about 3GPP and telecom standards.
- **Next steps:** improving accuracy needs domain knowledge, through fine-tuning on telecom data, retrieval-augmented generation (RAG) over 3GPP documents, or larger models.

---

## Tech stack

Python · PyTorch · Hugging Face Transformers · Hugging Face Datasets · pandas · Google Colab (T4 GPU)

---

## How to run

**Google Colab (recommended):**
1. Open the notebook in [Google Colab](https://colab.research.google.com) (**File → Upload notebook**).
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Click **Runtime → Run all**.

The first run downloads about 7.5 GB of models (GPT-Neo ~5.3 GB, GPT-2 Medium ~1.5 GB, FLAN-T5 ~1 GB).

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook
```
A GPU is strongly recommended. GPT-Neo 1.3B is slow on CPU.

---

## Limitations

- **Small samples:** 20 TeleQnA questions per test, and the instruction-tuned and role-based prompts were only tried on 2 sample questions, so their accuracies are indicative only.
- **Different models per strategy:** not every strategy was tested on every model, so comparisons between strategies are approximate.
- **Simple answer extraction:** the predicted letter is taken from the model's text output, which can occasionally mis-read long answers.

### Future work

- Evaluate all strategies on the **same 100+ questions** with the same model for a fair comparison.
- Add stronger instruction-tuned models (e.g. FLAN-T5 Large, Mistral-7B-Instruct, Llama 3).
- Use **RAG** with 3GPP specifications, or **fine-tune** on the TeleQnA training split.
- Report accuracy per category (standards, research, lexicon).

---

## Project structure

```
Prompt_Engineering_and_LLM_Performance_Evaluation_for_Telecom_Knowledge_Systems_.ipynb
                     Full notebook: dataset loading, prompts, evaluation and results
requirements.txt     Python dependencies
README.md            Project overview (this file)
```

---

## Author

**Pasupuleti Manaswini**: [GitHub](https://github.com/PasupuletiManaswini)

## References

- Maatouk et al., *TeleQnA: A Benchmark Dataset to Assess Large Language Models Telecommunications Knowledge* (2023)
- Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* (2022)
