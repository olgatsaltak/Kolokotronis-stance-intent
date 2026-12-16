# Reading the Revolution with AI

Code for the MSc thesis *Reading the Revolution with AI: Explainable and Retrieval-Augmented Classification of Stance and Intent in the Kolokotronis Archive* (Olga Tsaltaki, MSc in Digital Methods for the Humanities, Athens University of Economics and Business; supervisor: J. Pavlopoulos).

The thesis evaluates open-weight large language models, zero-shot, on stance and intent in the correspondence of Theodoros Kolokotronis (1,137 documents, written in polytonic Greek), with and without retrieved historical context. Appendix E of the thesis lists every notebook in this repository.

## Notebooks

An asterisk stands for the model name.

| Notebook | Task | Produces |
|---|---|---|
| T1_VAST_balanced_* | 1 | Stance predictions on the balanced VAST sample, one notebook per model; the Gemma-3-4B run used the same code with the model name changed and has no separate notebook |
| T1_VAST_full_* | 1 | Stance predictions on the full VAST test set, one notebook per model |
| T1_VAST_metrics_balanced, T1_VAST_metrics_full | 1 | VAST scores per model and per class |
| T1_UniWay_download | 1 | Download of the UniWay dataset |
| T1_UniWay_classification | 1 | Intent predictions on the UniWay test set (one model per run) |
| T1_UniWay_metrics | 1 | UniWay scores per model and per class |
| T2_RAG_Pipeline_Pilot_lettertext | 2 | Retrieval pilot, letter 14 |
| T2_RAG_Pipeline_Pilot2_broad_lettertext | 2 | Retrieval pilot, letter 737, broad corpus |
| T2_RAG_Pipeline_Pilot2_focused_lettertext | 2 | Retrieval pilot, letter 737, focused corpus, k = 4 |
| T2_RAG_Pipeline_Pilot2_focused_lettertext_parameters2 | 2 | Retrieval pilot, letter 737, focused corpus, k = 2 |
| T3_Intent_Evaluation_with_RAG | 3 | Intent classification under the four conditions |
| T4_Stance_RAG_Evaluation | 4 | Stance without the annotation criteria |
| T4_Stance_RAG_Evaluation_with_definitions | 4 | Stance with the annotation criteria |
| T4_Stance_RAG_Evaluation_with_definitions_explainability | 4 | Self-explanation run and quotation provenance |
| T4_Stance_chunks_80_40 | 4 | Second setting: splits the 18 letters into 124 chunks of 80 words |
| T4_Stance_RAG_Evaluation_with_definitions_setting2 | 4 | Second setting: 80-word windows and majority vote |
| T4_Stance_Commercial | 4 | DeepSeek under the four conditions |
| T5_Corpus_Run | 5 | Stance over the full corpus |
| T5b_Corpus_Findings | 5 | Corpus findings: stance by year and by type of sender |

The notebooks are kept with their outputs, as they were when they produced the results reported in the thesis.

## Running the notebooks

The notebooks were written for Google Colab and read their inputs from a Google Drive folder (`/content/drive/MyDrive/OGeros/Data`). To run them elsewhere, change the `DATA` and `OUT` paths at the top of each notebook.

- **Hardware:** a single GPU (T4 for the benchmarks, T4 or L4 for the later tasks). Models are loaded in 4-bit through bitsandbytes, with greedy decoding.
- **Hugging Face:** the gated models (Gemma, Llama) need a Hugging Face access token. Each notebook has `login("X")`; replace `"X"` with your own token.
- **DeepSeek:** `T4_Stance_Commercial` needs a DeepSeek API key in place of the placeholder. DeepSeek-V4.1-Flash-1017 was called through the `deepseek-chat` alias on 27 October 2026; the provider updates the model behind this alias, so later runs may differ.
- **Retrieval:** Greek Wikipedia through `wikipedia-api`, and the sentence-transformers model `paraphrase-multilingual-MiniLM-L12-v2`.

## Sources and licences

- **Kolokotronis archive.** The letters, their metadata and transcriptions come from the Αρχείο Θεοδώρου Κολοκοτρώνη (ΑΜΚΕ), *Αρχειακός Τόπος Θεοδώρου Κολοκοτρώνη*, licensed under CC BY-NC 4.0.
- **Wikipedia.** Text retrieved from Greek Wikipedia is licensed under CC BY-SA 4.0.
- **VAST.** Allaway, E., & McKeown, K. (2020). Zero-Shot Stance Detection: A Dataset and Model using Generalized Topic Representations. EMNLP 2020.
- **UniWay.** Rizou, S., et al. (2023). Efficient intent classification and entity recognition for university administrative services employing deep learning models. *Intelligent Systems with Applications*, 19, 200247. Obtained through the gen-a repository (https://github.com/greek-nlp/gen-a).

## Citation

Tsaltaki, O. (2026). *Reading the Revolution with AI: Explainable and Retrieval-Augmented Classification of Stance and Intent in the Kolokotronis Archive* (MSc thesis). Athens University of Economics and Business.
