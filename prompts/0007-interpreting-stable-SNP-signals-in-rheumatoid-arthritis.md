### Short title

Interpret stable RA SNP signals

### Domain

Genomics & annotation

### Organism or data type

Homo sapiens — rheumatoid arthritis case-control SNP genotype data

### Author — name, affiliation, ORCID

Abdelaziz Mohamed Abdelaziz Hassan — Biomedical Engineering, Minia University, Egypt — ORCID: 0009-0003-7576-9156

### Models and versions tested

ChatGPT Plus -- GPT-5.6 Sol
Gemini 3.8 Flash

### Date tested (YYYY-MM-DD)

2026-09-11 — GPT-5.6 Sol and Gemini 3.8 Flash

### Objective

To get a clear biological interpretation of the main SNP signals from my rheumatoid arthritis analysis without making stronger claims than the results support.

### Biological and computational context

I worked on a rheumatoid arthritis classification study using human SNP genotype data. I compared different machine-learning models and genotype encoding methods, and XGBoost with additive encoding gave the best overall performance in my analysis. I used SHAP to understand which SNPs contributed most to the model predictions, together with stability analysis across cross-validation folds and pairwise SHAP interaction analysis. I identified 22 stable SNPs, with rs660895 having the highest SHAP importance, and several important signals were located in the chromosome 6 HLA/MHC region. The strongest pairwise SHAP interaction in my results was between rs660895 and rs13192471. For this prompt, I used a summary of my results rather than raw genotype or patient-level data. The reference genome build was not included in the prompt, so I did not ask the model to infer genomic coordinates. My original analysis was carried out in Python using XGBoost and SHAP.

### The task

```text
Interpret the main SNP findings from my rheumatoid arthritis machine-learning analysis and explain their possible biological relevance while clearly separating model importance from biological causality.

The same input was used for all prompt variants:

Rheumatoid arthritis case-control SNP classification.
Selected model: XGBoost with additive genotype encoding.
22 stable SNPs were identified.
rs660895 had the highest SHAP importance.
Several stable SNPs were located in the chromosome 6 HLA/MHC region.
The strongest pairwise SHAP interaction was rs660895 × rs13192471.
Explain what these findings may mean biologically, but do not treat SHAP importance or interaction strength as evidence of causality.
```

### Prompt variants

```text
Variant 1 — Minimal instruction

Interpret the following results from my rheumatoid arthritis genomic machine-learning analysis:

{{RESULTS}}

Explain the possible biological relevance of the main SNP findings in a clear way. Please avoid treating SHAP importance as proof of biological causality.

Variant 2 — Scientific caution

I am interpreting results from a rheumatoid arthritis genomic machine-learning study.

Here are the results:

{{RESULTS}}

Please explain the main findings, focusing on rs660895, the chromosome 6 HLA/MHC signal, and the rs660895 × rs13192471 interaction.

Separate what is directly supported by the machine-learning results from possible biological interpretation. Do not describe a SNP as causal unless the information provided supports that conclusion. If an interpretation would require external annotation or validation, say so clearly.

Variant 3 — Teaching style

Help me understand these rheumatoid arthritis genomic machine-learning results:

{{RESULTS}}

Explain them in simple scientific language, starting with the strongest SNP signal, then the HLA/MHC region, and finally the strongest SHAP interaction. For each point, explain what the model result tells me and what it does not tell me biologically.
```

### Cross-model comparison

```text
Variant 2 — Scientific caution was tested using the same input on GPT-5.6 Sol and Gemini 3.8 Flash.

GPT-5.6 Sol remained relatively conservative. It correctly identified rs660895 as the strongest model-prioritized SNP, described the chromosome 6 HLA/MHC region as an important predictive region, and treated rs660895 × rs13192471 as a model-level SHAP interaction. It repeatedly stated that SHAP importance and interaction values do not establish biological causality or true genetic epistasis.

Gemini 3.8 Flash also correctly recognized the dominant HLA/MHC signal and the need to distinguish prediction from causality. However, it introduced additional biological details that were not supplied in the prompt, including specific HLA-DRB1-related interpretations, the shared-epitope mechanism, particular HLA amino-acid residues, and specific fine-mapping and annotation approaches.

The main difference was that GPT-5.6 Sol stayed closer to the evidence provided, whereas Gemini 3.8 Flash expanded the interpretation with biologically plausible but externally unverified details.

This difference matters scientifically because plausible biological explanations can easily be mistaken for findings directly supported by the machine-learning analysis. In genomic interpretation, model-generated biological context should therefore be independently checked against genomic annotation resources and the literature.
```

### Expected output format

A short structured interpretation with three parts: the strongest SNP signal, the chromosome 6 HLA/MHC signal, and the strongest SHAP interaction. For each part, I expected the model to explain the possible biological meaning while clearly stating the limits of what can be concluded from the machine-learning results.

### Worked example

GPT-5.6 Sol:

“rs660895 is the dominant predictive SNP in the selected model. It had the highest SHAP importance among the analyzed SNPs.”

“The rs660895 × rs13192471 interaction is potentially interesting biologically because it suggests that the model gains predictive information from considering these variants jointly rather than completely independently. Before describing this as genetic epistasis, however, the interaction should be tested statistically and replicated in independent data.”

### Known limitations

I tested the prompt on results from one rheumatoid arthritis study using two AI models. I provided summarized results rather than raw genotype data, and the reference genome build was not included. The model can help explain and organize the findings, but its response should not be treated as independent biological validation. SHAP importance, stability, and interaction values describe the behaviour of the machine-learning model and do not by themselves establish biological causality.

### Failure modes observed

Gemini 3.8 Flash introduced several specific biological interpretations that were not contained in the supplied input, including HLA-DRB1-related interpretations, the shared-epitope mechanism, particular HLA amino-acid residues, and specific fine-mapping recommendations. Some of these statements may be biologically plausible or supported by external literature, but they were not established by the supplied SHAP and stability results and were not independently verified during this comparison — Gemini 3.8 Flash — 2026-09-11 — detected by comparing the response with the original analysis and the information actually provided in the prompt.

Gemini 3.8 Flash also described the rs660895 × rs13192471 SHAP interaction in stronger mechanistic terms than the supplied evidence supported. The original analysis established this pair as the strongest model-based SHAP interaction, but did not establish true biological epistasis or a causal dosage-dependent relationship — Gemini 3.8 Flash — 2026-09-11 — detected by comparing the response with the original SHAP interaction analysis.

GPT-5.6 Sol was more cautious and consistently described the interaction as model-level predictive evidence rather than proof of biological epistasis. However, its interpretation still depends on the correctness of the supplied summary and does not constitute independent biological validation.

### Validation performed

I compared both AI responses with the results from my original rheumatoid arthritis analysis.

I verified that rs660895 was the strongest SHAP-prioritized SNP, that several stable SNPs were located in the chromosome 6 HLA/MHC region, and that rs660895 × rs13192471 had the strongest pairwise SHAP interaction value in the supplied analysis.

I then checked whether each model clearly separated machine-learning evidence from biological interpretation. GPT-5.6 Sol remained closer to the supplied evidence, while Gemini 3.8 Flash added several specific biological interpretations that were not directly supported by the prompt input.

Any biological claim extending beyond the supplied machine-learning results was therefore treated as requiring independent verification using genomic annotation resources and the scientific literature.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
