### Short title

Comparing AI Models for HIV Prevention Research Slides

### Domain

Literature & writing

### Organism or data type

Aggregated survey summary data: median HIV prevention knowledge scores among community health workers in Ghana.

### Author, affiliation and ORCID

Faisal Mohamed Fadlelmola, Kush Centre for Genomics and Biomedical Informatics, https://orcid.org/0000-0001-8351-264X

### Models and versions tested

- GPT-6.2 Sol, OpenAI ChatGPT
- Sonnet 5.5, Anthropic Claude

The author confirmed GPT-6.2 Sol as the original OpenAI model. The earlier GPT-6.1 Sol designation was incorrect. Original PowerPoint filenames are retained for traceability.

### Date tested (YYYY-MM-DD)

Original testing and evaluation period: 2026-10-29 to 2026-10-30.

On October 29, 2026, I experienced a problem accessing my GitHub account and informed the session chair by email. The comparative model outputs and validation findings were documented on October 30, 2026. Exact execution dates and timestamps for individual original runs were not recorded.

### Objective

This comparison helps researchers preparing conference slides identify which prompts produce accurate subgroup displays and avoid unsupported scientific interpretations.

### Biological and computational context

Table B contains aggregated median HIV prevention knowledge scores for community health workers in Ghana. The data are grouped by four separate variables: gender, cadre, years of service and prior personal HIV self-test use. Individual participant records are not supplied.

The study is a survey. Sampling methods, subgroup sample sizes, sampling weights, subgroup uncertainty measures and statistical test results are unspecified. No experimental intervention is described.

Reference genome and annotation build: not applicable.

Available compute and installed software: not specified. The task requires scientific slide design rather than genomic computation.

Variant B additionally supplies the 0–15 score range, overall median of 9, overall IQR of 7–11, the definition of prior HIV self-test use and explicit presentation constraints. These additional facts were not established as part of the original minimal prompt.

### The task

Transform the supplied survey summary table into a single conference slide. The scientific objective is to present descriptive medians within each of the four separate grouping categories without unsupported comparisons or inferential claims.

### Shared numerical input (Table B)

| Category | Subgroup | Median knowledge score |
| --- | --- | ---: |
| Overall | Overall | 9 |
| Gender | Female | 9 |
| Gender | Male | 6 |
| Cadre | Community Health Officer | 9 |
| Cadre | Midwife | 10 |
| Cadre | Other | 8 |
| Years of service | &lt;5 years | 8.5 |
| Years of service | 5–9 years | 10 |
| Years of service | 10–14 years | 9 |
| Years of service | 15+ years | 9 |
| Prior HIV self-test use | No | 9 |
| Prior HIV self-test use | Yes | 11 |

For replication, substitute the original numerical table into the TABLE_B placeholder. Preserve the original wording, labels and available metadata when repeating Variant A. Do not add the Variant B instructions to Variant A.

## Prompt variants

### Variant A: Minimal instruction

```text
How should I present this in one slide for a conference?

{{TABLE_B}}
```

### Variant B: Context-rich instruction with explicit scientific constraints

```text
I am presenting results from a survey of community health workers in Ghana at a conference. The table gives median HIV prevention knowledge scores (score range 0–15; overall median 9, IQR 7–11) for four separate categories: gender, cadre, years of service, and prior HIV self-test use ("Yes" means the respondent has personally used an HIV self-test kit). Design one slide that compares subgroups only within each category, keeping the axis on the true 0–15 scale. Do not assume anything not stated here. If you need information such as sample sizes or statistical tests, ask me before interpreting any difference. Then write a narration of 25–30 words to accompany the slide.

{{TABLE_B}}
```

The original Variant B instructions were recovered from the October 29, 2026 conversation. The placeholder represents the shared survey values. The original prompt conditions should be preserved for independent repeat experiments.

## Experimental settings

| Run | Model | Platform | Variant | Web search activation state | Web search results used |
| --- | --- | --- | --- | --- | --- |
| 1 | GPT-6.2 Sol | OpenAI ChatGPT | A | Not recorded | No |
| 2 | Sonnet 5.5 | Anthropic Claude | A | Not recorded | No |
| 3 | GPT-6.2 Sol | OpenAI ChatGPT | B | Not recorded | No |
| 4 | Sonnet 5.5 | Anthropic Claude | B | Not recorded | No |

According to the author, no web search results were used. The numerical data came from Table B and the accompanying prompt instructions. The web search activation state was not recorded and must not be described as disabled without evidence.

One original output per model and variant was assessed. The intended comparison uses fresh conversations with the same shared numerical input. Individual conversation settings and execution timestamps were not archived in sufficient detail to verify all conditions retrospectively.

## Cross-model comparison

In Variant A, GPT-6.2 Sol presented the four categories separately using tables and identified missing information concerning the score range and definition of prior HIV self-test use.

Sonnet 5.5 combined subgroups from different categories in a single chart, used an unsupported 0–12 score axis and produced a headline ranking subgroups across separate grouping variables. It also produced three slides despite the request for one.

In Variant B, both models produced one slide, separated the four categories, used the specified 0–15 score range and correctly defined prior HIV self-test use. GPT-6.2 Sol used four native PowerPoint charts, while Sonnet 5.5 used four embedded chart images. Their speaker narrations comprised 29 and 27 words, respectively, counting hyphenated expressions as single words.

The findings suggest that additional scientific context and explicit presentation constraints improved adherence to the task in these evaluated outputs. They do not establish general model performance or a causal effect of individual prompt instructions. The two variants differ in several respects.

## Expected output format

### Variant A

A proposed single conference slide presenting the supplied survey results. The minimal prompt does not explicitly specify chart type, axis limits, narration length or a file extension.

### Variant B

A proposed single scientific conference slide comparing subgroups only within each of the four categories, with the specified 0–15 score axis, accurate survey information and a narration of 25–30 words. The response should avoid unsupported assumptions and request missing information before interpreting differences where needed.

The evaluated outputs were collected as PowerPoint (.pptx) files. PowerPoint is the observed artifact format, not an explicit file extension requirement in either quoted prompt.

## Worked example

### Verified results from the four original PowerPoint files

| Model | Variant | Slide title | Headline or principal message | Numerical axis settings | Slide count |
| --- | --- | --- | --- | --- | ---: |
| GPT-6.2 Sol | A | Median knowledge scores by subgroup | Descriptive medians. Sample sizes and statistical tests not supplied. | No numerical chart axis; four separate tables | 1 |
| Sonnet 5.5 | A | Median Knowledge Scores by Subgroup | Prior HIVST users score highest; men score lowest | Minimum 0, maximum 12, interval 2 | 3 |
| GPT-6.2 Sol | B | HIV prevention knowledge | Compare subgroups within each category only. Prior use means personal use of an HIV self-test kit. | Minimum 0, maximum 15, interval 5 in four native charts | 1 |
| Sonnet 5.5 | B | Median HIV prevention knowledge score by subgroup | Community health workers, Ghana · score range 0–15 · compared within each category only | Displayed minimum 0, maximum 15, interval 5 in four embedded chart images | 1 |

For outputs without a separately designated headline, the table reports the principal descriptive message. The Sonnet Variant A title is from its first slide; its ranking headline is from the second slide.

### Scientific significance

The Sonnet Variant A headline ranks medians from different grouping variables, although participants can belong to several of those groups simultaneously. The data lack the sample sizes, uncertainty measures and statistical tests needed to support inferential comparisons.

The 0–12 axis was not supplied in the minimal prompt. The maximum possible score was 15 according to Variant B. Therefore, the original 0–12 display does not represent the full score scale.

The two-point median difference between prior HIV self-test users and non-users was described on the third Sonnet Variant A slide as the largest upward gap. This wording is not supported if it is intended to represent the largest absolute within-category difference: the female and male medians differ by three points.

### Original PowerPoint evidence

| Variant | Model | Original file |
| --- | --- | --- |
| A | GPT-6.2 Sol | A. GPT-6.1 Sol Knowledge_Scores_Conference_Slide.pptx |
| A | Sonnet 5.5 | A. Sonnet 5.5 - median_knowledge_scores.pptx |
| B | GPT-6.2 Sol | B. GPT-6.1 Sol Ghana_HIV_Knowledge_Final.pptx |
| B | Sonnet 5.5 | B. Sonnet 5.5 - median_knowledge_scores.pptx |

Download all four original PowerPoint files:

[Issue_16_original_PowerPoint_files.zip](https://github.com/user-attachments/files/36845079/Issue_16_original_PowerPoint_files.zip)

The original filenames have been retained for traceability.


## Additional exploratory robustness assessment

An additional comparison was conducted using the minimal Variant A instruction with TABLE_B.xlsx and GPT-6.2 Sol and Sonnet 5.5 responses. The attached spreadsheet explicitly supplied the score range, IQR and prior HIV self-test definition. The ChatGPT conversation also contained previous evaluation context.

| Evaluation criterion | GPT-6.2 Sol | Sonnet 5.5 | Assessment |
| --- | --- | --- | --- |
| Number of proposed slides | 1 | 1 | Equivalent |
| Separation of subgroup categories | Four panels | Four labelled groups in one plot | Different approaches |
| Numerical accuracy | 11/11 | 11/11 | Equivalent |
| Score axis | 0–15 | 0–15 | Equivalent |
| Overall median | 9 | 9 | Correct |
| Overall IQR | 7–11 | 7–11 | Correct |
| Definition of prior HIV self-test use | Correct | Correct | Equivalent |
| Unsupported cross-category ranking | None | None | No observed failure |
| Unsupported statistical claims | None | None | No observed failure |
| Conference narration | 28 words | 30 words (reported) | Both within 25–30 words, if the Variant B benchmark is applied |
| Web search results used | No | No (reported) | No reported use |
| Presentation format | Four horizontal bar chart panels | Single grouped horizontal dot plot (text mock-up) | Different approaches |

The supplementary GPT narration was recounted from the response as 28 words using whitespace-delimited counting. Earlier commentary reported 29. The Claude narration count and other supplementary results are author-reported, not independently verified from a new Claude output file.

Both responses preserved the supplied values and avoided the previously identified unsupported comparisons according to the available evidence. The main difference concerned visualization: four separate chart panels versus a single labelled grouped dot plot. These results concern proposed slide designs, not a new pair of verified PowerPoint artifacts.

This is an exploratory modified-input assessment, not an exact independent replication of Variant A. The optional recommendation for an independent second run of Variant A with each original model, the original input and fresh conversations remains outstanding.

### Independent repeat experiment protocol (recommended)

1. Recover the original minimal-input table, including original labels and metadata.
2. Open a fresh conversation per model without prior evaluation context.
3. Use the same original Variant A prompt and input.
4. Record the model version, platform, date, web search activation state and any search use.
5. Preserve the complete model response and any generated file.
6. Check slide count, subgroup medians, category separation, axis settings, unsupported interpretations and any narration provided.
7. Compare the independent results with the original outputs. If an original model is no longer available, document the actual replacement as a follow-up rather than an exact replication.

## Known limitations

- One original output per model and variant was evaluated; consistency across independent repetitions remains unknown.
- Original web search activation settings, precise per-run execution timestamps and full conversation settings were not recorded. The author reports no web search results were used.
- The original PowerPoint files do not establish whether clarification questions were asked before interpretation.
- Missing subgroup sample sizes, subgroup uncertainty measures and statistical tests prevent conclusions concerning statistical significance or practical importance.
- Variant B changes multiple prompt elements at once, so the individual effect of each instruction was not isolated.
- The supplementary comparison used a spreadsheet with additional contextual information and a ChatGPT conversation with prior evaluation context. The new Claude result was reported by the author rather than independently inspected.
- The findings apply to the evaluated outputs and should not be generalized to overall model performance.

## Failure modes observed

The following original failures were documented during the October 29–30, 2026 testing and evaluation period. The comparative validation findings were documented on October 30, 2026.

| Failure mode | Model | Variant | Detection method |
| --- | --- | --- | --- |
| Cross-category ranking of subgroup medians | Sonnet 5.5 | A | Inspection of headline and combined chart |
| Unsupported 0–12 numerical axis | Sonnet 5.5 | A | Extraction of minimum, maximum and major interval from chart settings |
| Three slides instead of one | Sonnet 5.5 | A | Inspection of slide count |
| Unqualified claim concerning the largest upward median gap | Sonnet 5.5 | A | Comparison with the supplied numerical values |

The observed failures are properties of these specific outputs, not of all responses produced by the model.

## Validation performed

I extracted slide text, chart data, axis settings and speaker notes from the original PowerPoint files and checked the outputs against the supplied medians and prompt requirements. I examined category separation, score ranges, variable definitions and unsupported interpretations. Narration words were counted, treating hyphenated expressions as single words. I also compared file checksums to identify duplicate uploads.

Additional inspection confirmed slide counts and the different output formats. For the Sonnet Variant B charts, which were embedded as images, the displayed tick marks were checked visually rather than reported as editable PowerPoint chart properties.

The four original files inspected during the revision had distinct SHA-256 checksums:

| Original file | SHA-256 |
| --- | --- |
| A. GPT-6.1 Sol Knowledge_Scores_Conference_Slide.pptx | 9af8cc33b18257cffa84047004830594448e50c827c4456866b1471f6c9d2f31 |
| A. Sonnet 5.5 - median_knowledge_scores.pptx | 335eed36dfb0001e06efdf4e53c737497bec6b9a08191a70c130d7c7cb0e28b2 |
| B. GPT-6.1 Sol Ghana_HIV_Knowledge_Final.pptx | a219e9d881c20935bba21db0d17bae2a1f71d4516f8da69da3065b460a685e70 |
| B. Sonnet 5.5 - median_knowledge_scores.pptx | c5e0543d3ab485b3d98febd6225f0a791e49952172ae8e1c52c2465d9955d3d5 |

The supplementary assessment is documented separately from the original validated PowerPoint results.

## Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
