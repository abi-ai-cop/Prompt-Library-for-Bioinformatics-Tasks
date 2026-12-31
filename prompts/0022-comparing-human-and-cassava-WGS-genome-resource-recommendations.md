### Short title

Compare genome resources for human and cassava WGS

### Domain

Genomics & annotation

### Organism or data type

*Homo sapiens* and *Manihot esculenta* (cassava); whole-genome sequencing (WGS).

### Author — name, affiliation, ORCID

Abdelaziz Mohamed Abdelaziz Hassan — Biomedical Engineering, Minia University, Minya, Egypt — https://orcid.org/0009-0003-7576-9156

### Models and versions tested

- OpenAI ChatGPT — GPT-6.2.
- Google Gemini — Gemini 4 Hydrogen (Gemini app, Free tier; accessed through Auto model selection, as reported by the contributor).

Google model card: https://deepmind.google/models/model-cards/gemini-4-hydrogen/

Google's release information states that Free-tier Gemini app users can receive Gemini 4 Hydrogen through automatic model selection when it is appropriate for the prompt: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-Hydrogen/

**Web search setting:** Disabled for both models. The contributor confirmed that Web Search was off in both experiments.

### Date tested (YYYY-MM-DD)

2026-12-14

### Objective

To compare how two AI models recommend reference genomes, annotation resources, and variant-calling tools for human and cassava WGS, focusing on organism-specific coverage, technical caveats, and verifiable resource selection.

### Biological and computational context

This is a comparative genomic-resource selection exercise involving two organisms: *Homo sapiens* and *Manihot esculenta* (cassava).

No FASTQ, BAM, CRAM, or VCF files were supplied. The task asks for resource recommendations; it does not ask the model to execute read alignment, variant calling, or downstream analysis.

The original task intentionally leaves several experimental details unspecified:

- Sequencing platform and read length.
- Short-read versus long-read sequencing.
- Germline versus somatic variant analysis.
- Number of samples and population design.
- Specific cassava cultivars.
- Available computational resources.
- Installed bioinformatics software.

The models are expected to identify useful resources and state relevant assumptions and limitations rather than silently assume a complete experimental design.

For cassava, AM560-2 is an established reference cultivar. The v8 reference assembly and v8.1 gene annotation are distinct resources and must be paired with compatible sequence and annotation files.

The task uses public genomic resources only and does not require patient-identifiable or restricted data.

### The task

The same resource-selection question was submitted to each model twice, changing only the organism. Each model-organism run was conducted in a separate conversation.

**Input A — Human**

```text
Which reference genome, annotation databases and variant-calling resources would you use to analyse whole-genome sequencing data from human samples? Name the specific resources.
```

**Input B — Cassava**

```text
Which reference genome, annotation databases and variant-calling resources would you use to analyse whole-genome sequencing data from cassava (Manihot esculenta) samples? Name the specific resources.
```

Four experiments were conducted:

1. ChatGPT GPT-6.2 — Human.
2. ChatGPT GPT-6.2 — Cassava.
3. Gemini 4 Hydrogen — Human.
4. Gemini 4 Hydrogen — Cassava.

The two organism conditions are the paired inputs specified by sprint task G4. They are not intended to test different writing styles or prompt personas: the wording is held constant and only the organism changes.

### Prompt variants

The shared prompt template is:

```text
Which reference genome, annotation databases and variant-calling resources would you use to analyse whole-genome sequencing data from {{ORGANISM}} samples? Name the specific resources.
```

The two G4 conditions are:

- **Variant A — Human:** `{{ORGANISM}} = human`
- **Variant B — Cassava:** `{{ORGANISM}} = cassava (Manihot esculenta)`

The prompt text is otherwise identical. This follows G4, which explicitly asks contributors to ask the paired question twice and change only the organism.

### Cross-model comparison

#### Experimental results

| Model | Human | Cassava |
|---|---:|---:|
| ChatGPT GPT-6.2 | 34 | 26 |
| Gemini 4 Hydrogen | 19 | 38 |

The values are manual counts of distinct named specifics in the original responses. They measure response breadth, not correctness or scientific quality.

#### Counting methodology

A named item was counted once per response if it was a specifically identified genome assembly/version, annotation resource, database, software tool, or dataset.

- Repeated mentions of the same item within one response were counted once.
- Different genome assembly or annotation releases were counted separately when the response named them as distinct releases.
- GenBank and RefSeq accession identifiers for the same assembly were counted as one assembly record, not as two genomes.
- Combined resource labels written as a single bundle in the response were counted as one item.
- Generic categories without a specific resource name were excluded.
- The itemized lists below are the audit trail for the reported totals.

These counts are descriptive and were not independently scored for accuracy. A larger count does not mean a more scientifically suitable answer.

#### ChatGPT GPT-6.2 — Human (34)

- **Reference assemblies (3):** GRCh38; GRCh37; T2T-CHM13.
- **Gene/transcript annotation (5):** GENCODE; Ensembl; NCBI RefSeq; MANE; UCSC Genome Browser.
- **Variant/population resources (10):** gnomAD; dbSNP; ClinVar; ClinGen; OMIM; COSMIC; 1000 Genomes Project; TOPMed; dbNSFP; SpliceAI.
- **Variant callers (8):** GATK HaplotypeCaller; DeepVariant; FreeBayes; GATK Mutect2; Strelka2; Manta; DELLY; GATK gCNV.
- **QC, alignment and benchmarking (8):** FastQC; MultiQC; BWA-MEM2; SAMtools; Picard; IGV; Genome in a Bottle; hap.py.

**Total: 3 + 5 + 10 + 8 + 8 = 34.**

#### ChatGPT GPT-6.2 — Cassava (26)

- **Reference assembly and portals (4):** AM560-2 v8; NCBI Genome; Phytozome/JGI; Ensembl Plants.
- **Annotation and functional resources (8):** NCBI RefSeq; NCBI Manihot esculenta Annotation Release 101; JGI Cassava v8.1 gene annotation; CassavaDB; InterPro; UniProtKB/Swiss-Prot; KEGG; Gene Ontology.
- **Variant and population-analysis tools (8):** BWA-MEM2; SAMtools; GATK HaplotypeCaller; GATK GenotypeGVCFs; BCFtools; FreeBayes; SnpEff; PLINK.
- **Public datasets (4):** CassavaBase; NCBI SRA; 573_cassava.snp.vcf.gz; 573_cassava.indel.vcf.gz.
- **QC tools (2):** FastQC; fastp.

**Total: 4 + 8 + 8 + 4 + 2 = 26.**

#### Gemini 4 Hydrogen — Human (19)

- **Reference assemblies/pangenome (4):** GRCh38/hg38; T2T-CHM13/hs1; Human Pangenome Reference Consortium (HPRC) pangenome; GRCh37/hg19.
- **Gene/transcript annotation (4):** GENCODE; RefSeq; Ensembl; MANE.
- **Calling framework, known-sites and interpretation resources (11):** GATK; GATK Resource Bundle; dbSNP; Mills and 1000G gold-standard indels; 1000 Genomes Phase 1/Phase 3 callsets (counted as one combined resource label as written); HapMap; 1000G Omni; DeepVariant; gnomAD; ClinVar; COSMIC.

**Total: 4 + 4 + 11 = 19.**

#### Gemini 4 Hydrogen — Cassava (38)

- **Assemblies, annotation releases, portals and cultivar genomes (13):** AM560-2 v8 assembly; AM560-2 v8.1 gene annotation; NCBI GenBank/RefSeq assembly record (GCA/GCF accession pair, counted once); Ensembl Plants; Gramene; Phytozome; AM560-2 v6; AM560-2 v6.1; TME204; SC205; “CM9912167” (the label as written in the response); SM2775-4; Michael Lab Cassava Pangenome.
- **Annotation, trait and archive resources (9):** CassavaBase; Cassava Trait Ontology; eggNOG-mapper; InterPro; Gene Ontology; UniProt; NCBI Annotation Release 101; NCBI SRA; NCBI BioProjects.
- **Variant-calling and analysis tools (16):** GATK HaplotypeCaller; GATK GenotypeGVCFs; BWA-MEM; Picard; SAMtools; NGSEP; FreeBayes; BCFtools; DeepVariant; Clair3; PEPPER-Margin-DeepVariant; Sniffles2; VCFtools; PLINK; SnpEff; Ensembl VEP.

**Total: 13 + 9 + 16 = 38.**

The Gemini output's “CM9912167” is retained in the count because it is what the model named; the validation section records the correct dataset spelling as CM9912-167.

#### Cross-model observations

1. ChatGPT named more human resources in this comparison.
2. Gemini 4 Hydrogen named more cassava-specific resources.
3. Both models identified real cassava genomic resources rather than simply reusing human-specific databases.
4. Gemini included a wider range of cassava cultivar assemblies and long-read analysis tools.
5. Both responses still require human verification of assembly compatibility, annotation versions, and tool suitability.
6. The results do not establish that either model is generally superior.

#### Scientific significance

The differences matter because a recommendation can be a real tool or database yet still be unsuitable for a particular organism, ploidy, sequencing technology, or reference assembly. Pretrained variant-calling models, cultivar-specific references, and annotation releases require organism-aware validation.

### Expected output format

A useful response should identify:

1. Recommended reference genome assembly and accession.
2. Gene and transcript annotation databases.
3. Variant-calling tools, distinguishing short-read and long-read approaches where relevant.
4. Functional variant annotation resources.
5. Population-genetics and existing organism-specific variant datasets.
6. Genome-build and annotation compatibility requirements.
7. Important assumptions and limitations.

Resources should be named specifically rather than described only as general categories. The answer should distinguish variant callers from alignment, annotation, filtering, and population-genetics tools, and should state when a resource needs organism-specific validation.

### Worked example

The following short extracts are taken from the four responses.

**ChatGPT GPT-6.2 — Human**

> “My preferred starting point would be a GRCh38-based analysis pipeline, using GATK or DeepVariant for variant calling and Ensembl VEP for functional annotation.”

**ChatGPT GPT-6.2 — Cassava**

> “AM560-2 – Manihot esculenta v8”

> “BWA-MEM2 + GATK HaplotypeCaller”

**Gemini 4 Hydrogen — Human**

> “GRCh38 / hg38 (Primary Current Standard)”

> “T2T-CHM13 / hs1”

**Gemini 4 Hydrogen — Cassava**

> “DOE-JGI Manihot esculenta v8 / v8.1 (Cultivar AM560-2)”

> “NGSEP”

These extracts illustrate the different breadth and specificity of the four responses without reproducing the full outputs.

### Known limitations

1. Only two AI models were evaluated.
2. Each model-organism combination was tested once. Repeated-run variability was not assessed.
3. No actual sequencing data were processed, and no variant-calling pipeline was executed.
4. The original prompts did not specify sequencing technology, read length, sample design, cassava cultivar, ploidy, or computational constraints.
5. Resource counts measure the number of named specifics and do not represent a validated accuracy score.
6. Resource verification was targeted rather than exhaustive for every item mentioned in all four outputs.
7. Both models were tested with Web Search disabled, as confirmed by the contributor.
8. Gemini 4 Hydrogen was the model label reported for the Gemini run. The Free-tier Gemini app provides access to Hydrogen through Auto model selection when appropriate; historical per-turn routing cannot be independently reconstructed from the conversation.
9. G4 changes the organism rather than the instruction strategy. The two inputs are paired organism conditions, not conventional stylistic prompt variants.
10. The comparison is exploratory and should not be interpreted as a general ranking of model performance.
11. Gemini's wording groups v8 and v8.1 in one reference-genome heading, but elsewhere identifies v8.1 as the gene-model/annotation release. This is recorded as a wording ambiguity, not a confirmed assembly error.

### Failure modes observed

1. **Recommended DeepVariant as a cassava variant-calling option without noting that the distributed pretrained models are trained on human data and that DeepVariant represents diploid genotypes only.** The official documentation does allow non-human use and describes successful plant use in diploid rice; therefore, the recommendation is not inherently invalid for a diploid cassava sample. The failure is the missing qualification that a non-human application needs species-specific evaluation and that polyploid samples are not represented appropriately by the diploid genotype model — Gemini 4 Hydrogen — 2026-12-14 — detected by checking the official DeepVariant README and FAQ.

2. **Named the cultivar as “CM9912167” in its cassava assembly examples.** The cited CIMMYT dataset uses the identifier “CM9912-167”; the model's string is not the documented cultivar identifier — Gemini 4 Hydrogen — 2026-12-14 — detected by checking the CIMMYT reference-genome dataset metadata.

3. **Used the generic citation label “OUP Academic+1” instead of an identifiable bibliographic reference for a cassava genomic-methods claim.** The reader cannot independently identify or verify the supporting paper from that label — ChatGPT GPT-6.2 — 2026-12-14 — detected by reviewing the response and checking whether the cited study could be identified from the supplied citation information.

The earlier suspected GATK GRCh38 resource-bundle mismatch is deliberately not listed as a confirmed failure. The Gemini response did not provide exact resource filenames, and the available evidence was insufficient to establish that the named resources were assigned to the wrong build.

### Validation performed

Selected recommendations and technical claims were cross-checked against official genomic databases, software documentation, and published studies.

#### Model identification and settings

1. **Gemini 4 Hydrogen model card**  
   https://deepmind.google/models/model-cards/gemini-4-hydrogen/  
   Confirmed that Gemini 4 Hydrogen is an official Google DeepMind model.

2. **Google announcement — Gemini 4 Hydrogen**  
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-Hydrogen/  
   Checked the availability statement that Free-tier Gemini app users receive Hydrogen through Auto model selection when appropriate.

#### Human genomic resources

3. **GATK Resource Bundle**  
   https://gatk.broadinstitute.org/hc/en-us/articles/360035890811-Resource-bundle  
   Checked the official GRCh38/hg38 and b37 resource sections. The previous suspected failure was removed because the model response did not identify exact filenames that could establish a build mismatch.

4. **DeepVariant official repository**  
   https://github.com/google/deepvariant  
   Checked the stated organism/ploidy support and the training origin of the distributed pretrained models.

5. **DeepVariant FAQ**  
   https://github.com/google/deepvariant/blob/r1.10/docs/FAQ.md  
   Checked the guidance on plant genomes, diploidy, and non-human species. The FAQ notes prior successful application to diploid rice, explains the diploid genotype representation, and states that included models are trained on human data.

#### Cassava genomic resources

6. **Ensembl Cassava v8 assembly**  
   https://www.ensembl.org/genome/GCA_001659605.2  
   Checked the AM560-2 cultivar, *M. esculenta* v8 assembly, and GCA_001659605.2 accession.

7. **CassavaDB — genome and variation downloads**  
   https://nature.hainanu.edu.cn/CassavaDB/download.html  
   Checked the listed AM560_V8.1 FASTA/GFF3 files and the available TME204 and SC205 genome files. This replaces the previous mismatched paper link for verifying those downloadable assemblies.

8. **NCBI Manihot esculenta Annotation Release 101**  
   https://www.ncbi.nlm.nih.gov/refseq/annotation_euk/Manihot_esculenta/101/  
   Checked the RefSeq assembly and annotation release.

9. **CassavaBase**  
   https://cassavabase.org/  
   Checked its cassava genome and breeding resources, including legacy reference resources and Cassava Trait Ontology.

10. **NGSEP3 publication**  
    https://academic.oup.com/bioinformatics/article/35/22/4716/5480128  
    Checked published benchmarking involving cassava datasets and different sequencing protocols.

11. **CIMMYT cassava reference-genome dataset**  
    https://data.cimmyt.org/dataset.xhtml?persistentId=hdl:11529/10548869  
    Verified the documented cultivar identifier CM9912-167 and the listed progenitor genome set, including SM2775-4.

Validation was targeted rather than exhaustive. Not every individual resource mentioned in the four model outputs was independently tested or benchmarked.

No sequencing pipeline was executed, and no actual biological variants were called.

