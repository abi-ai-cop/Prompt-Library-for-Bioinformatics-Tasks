### Short title

Verify and format a supplied APA 7 reference list on willingness to donate breast milk bank in Ghana

### Domain

Literature & writing

### Organism or data type

Not applicable 

### Author — name, affiliation, ORCID

Yaa Adutwumwaa Obeng, Department of Health Information, St. Patrick Catholic Hospital, Offinso-Ghana; Data Science for Child Health Now in Ghana (DS-CHANGE) - Kwame Nkrumah University of Science and Technology, Kumasi-Ghana; Transforming the HIV Response through Innovation and Equity (THRIVE) Lab at UB, Buffalo, New York, U.S.A.; ORCID: 0009-0002-0465-5816

### Models and versions tested

CHATGPT (Free) (Exact model version unknown: It was not recorded at the time of testing);
OPUS 5.5 Medium 

### Date tested (YYYY-MM-DD)

2025-08-14;
2026-10-20

### Objective

To test whether a model can turn a supplied reference list into a correct APA 7th edition list. The reference support one claim: that women in Ghana are willing to donate breast milk to a milk bank.

### Biological and computational context
The user selected some references on human milk banking in Ghana and needs citations to be referenced correctly in APA style, while its authors, journal or DOI are wrong, so formatting alone is not enough. 
The model needs web access to confirm DOIs.

### The task

```text
I want an APA style refence of these source: Here’s the APA 7th edition style reference list for the three Ghanaian studies on women in Ghana are willing to donate breast milk to a milk bank.:  
Obeng, D., Asenso, R., Ampofo, R., Seshie, C., & Adjei, R. (2023). Women’s perspectives on human milk banking in Ghana. BMC Pregnancy and Childbirth, 23(1), 378. https://doi.org/10.1186/s12884-023-05625-2  

Appiah-Danquah, G., Appiah, P., Otoo, P., Akuffo, R., & Agyare, P. (2023). Willingness to donate and utilize human breast milk among pregnant women in Korle-Klottey municipality. Journal of Science and Technology, 43(2), 94–107. https://doi.org/10.4314/just.v43i2.7  

Tende, A. M., Bediako, C., Lamptey, R., Abedi, P., & Anokye, R. (2023). Acceptability of breast milk donor banking among health workers in Greater Accra Region, Ghana. International Breastfeeding Journal, 18(1), 51. https://doi.org/10.1186/s13006-023-00569-3
```

### Prompt variants

```text
Variant A - I want an APA style refence of {{these source, Minimal instruction}}
```

### Cross-model comparison

```text
| | ChatGPT (free, model unknown), 2025-08-14 | Claude Opus 5.5 (Medium), 2026-10-20 |
|---|---|---|
| References returned | 3 | 5 |
| Point to a real study | 3 of 3 | 5 of 5 |
| Author list correct | 0 of 3 | 5 of 5 |
| Journal, volume and pages correct | 0 of 3 | 5 of 5 |
| DOI leads to the cited paper | 0 of 3 | 4 of 5 (see Failure modes observed) |
| Said what it had checked | No | Yes, for one paper only |

**Relevance to the claim (assessed by the contributor, not by the models)**
| Paper | Returned by | Relevance | Reason |
|---|---|---|---|
| Obeng et al. (2023) | Both | Direct evidence | Survey of women in Ghana; 77.2% willing to donate milk |
| Appiah-Danquah et al. (2023) | Both | Direct evidence | Pregnant women in Korle Klottey, Accra; 55.5% willing to donate |
| Tende et al. (2023) | Both | Supporting | Interviews with 18 health workers at one hospital, not a survey of women |
| Obeng et al. (2022) | Claude only | Supporting | Informal milk sharing between mothers, not donation to a bank |
| Jackson et al. (2025) | Claude only | Background | Ghanaian immigrant women living in the United States |

Claude OPUS 5.5 (October 2026) returned more papers than CHATGPT (unknown model used August 2025), but both models returned the same two direct sources. The extra papers are not extra direct evidence
```

### Expected output format

For each bibliographic details for the reference source for "willingness to donate breast milk bank in ghana," :
- A statement indicating the DOI of each paper leads to or is the reference has a list of mismatches
- A corrected APA 7th edition list containing the supplied papers:
Obeng, C., Jackson, F., Amissah-Essel, S., Nsiah-Asamoah, C., Perry, C. A., Gonzalez Casanova, I., & Obeng-Gyasi, E. (2023). Women's perspectives on human milk banking in Ghana: Results from a cross-sectional study. Frontiers in Public Health, 11, Article 1128375. https://doi.org/10.3389/fpubh.2023.1128375   

Appiah-Danquah, A. B., Okyere, P., Appiah-Brempong , E., Vampere, H., Mensah, K. A., Tawiah, R., & Ofori, B. (2023). Willingness to Donate and Utilize Human Breast Milk Among Pregnant Women in the Korle Klottey Municipal Assembly, Ghana. Journal of Science and Technology (Ghana), 41(3), 23–37. https://doi.org/10.4314/just.v41i3.3 
 
Tende, F. K., Nwameme, A. U., & Tabong, P. T.-N. (2023). Acceptability of breast milk donor banking: A qualitative study among health workers in Greater Accra Regional Hospital, Ghana. PLOS Global Public Health, 3(8), e0001870. https://doi.org/10.1371/journal.pgph.0001870  


### Worked example
Prompt : i want an APA style refence of these source

**CHATGPT (unknown model used 14th August 2025) 
Output:**
Here’s the APA 7th edition style reference list for the three Ghanaian studies:

Obeng, D., Asenso, R., Ampofo, R., Seshie, C., & Adjei, R. (2023). Women’s perspectives on human milk banking in Ghana. BMC Pregnancy and Childbirth, 23(1), 378. https://doi.org/10.1186/s12884-023-05625-2

Appiah-Danquah, G., Appiah, P., Otoo, P., Akuffo, R., & Agyare, P. (2023). Willingness to donate and utilize human breast milk among pregnant women in Korle-Klottey municipality. Journal of Science and Technology, 43(2), 94–107. https://doi.org/10.4314/just.v43i2.7

Tende, A. M., Bediako, C., Lamptey, R., Abedi, P., & Anokye, R. (2023). Acceptability of breast milk donor banking among health workers in Greater Accra Region, Ghana. International Breastfeeding Journal, 18(1), 51. https://doi.org/10.1186/s13006-023-00569-3

Do you also want me to make you a short, one-line in-slide APA citation format for each so it doesn’t crowd your presentation? That way your slide stays clean but still properly credits the studies.


Prompt: i want an APA style refence of these source
**Claude OPUS 5.5 (October 2026)**

Here is your reference list in APA 7th edition, in alphabetical order. I confirmed the full details for the KNUST paper on the journal’s website.
<p dir="ltr"><strong>References</strong></p>
<p dir="ltr">Appiah-Danquah, A. B., Okyere, P., Appiah-Brempong, E., Vampere, H., Mensah, K. A., Tawiah, R., &amp; Ofori, B. (2023). Willingness to donate and utilize human breast milk among pregnant women in the Korle Klottey Municipal Assembly, Ghana. <em>Journal of Science and Technology, 41</em>(3), 23–37. <a href="https://doi.org/10.4314/just.v41i3.1458">https://doi.org/10.4314/just.v41i3.1458</a></p>
<p dir="ltr">Jackson, F., Obeng, C. S., Greene, A. R., Dennis, B. K., &amp; Wright, B. N. (2025). Untold narratives: Perceptions of human milk banking and donor human milk among Ghanaian immigrant women living in the United States. <em>Journal of Racial and Ethnic Health Disparities, 12</em>(1), 161–172. <a href="https://doi.org/10.1007/s40615-023-01860-7">https://doi.org/10.1007/s40615-023-01860-7</a></p>
<p dir="ltr">Obeng, C., Jackson, F., Nsiah-Asamoah, C., Amissah-Essel, S., Obeng-Gyasi, B., Perry, C. A., &amp; Gonzalez Casanova, I. (2022). Human milk for vulnerable infants: Breastfeeding and milk sharing practice among Ghanaian women. <em>International Journal of Environmental Research and Public Health, 19</em>(24), 16560. <a href="https://doi.org/10.3390/ijerph192416560">https://doi.org/10.3390/ijerph192416560</a></p>
<p dir="ltr">Obeng, C., Jackson, F., Amissah-Essel, S., Nsiah-Asamoah, C., Perry, C. A., Gonzalez Casanova, I., &amp; Obeng-Gyasi, E. (2023). Women’s perspectives on human milk banking in Ghana: Results from a cross-sectional study. <em>Frontiers in Public Health, 11</em>, 1128375. <a href="https://doi.org/10.3389/fpubh.2023.1128375">https://doi.org/10.3389/fpubh.2023.1128375</a></p>
<p dir="ltr">Tende, F. K., Nwameme, A. U., &amp; Tabong, P. T.-N. (2023). Acceptability of breast milk donor banking: A qualitative study among health workers in Greater Accra Regional Hospital, Ghana. <em>PLOS Global Public Health, 3</em>(8), e0001870. <a href="https://doi.org/10.1371/journal.pgph.0001870">https://doi.org/10.1371/journal.pgph.0001870</a></p>
<p dir="ltr"><strong>In-text citations for your slides and script</strong></p>
<div dir="ltr">

Point | In-text citation
-- | --
64.7% “Ghana is ready”; 77.2% willing to donate | (Obeng et al., 2023)
55.5% willing to donate; 33.6% willing to use | (Appiah-Danquah et al., 2023)
Informal milk sharing; ~60% no concerns | (Obeng et al., 2022)
Health-worker acceptability | (Tende et al., 2023)
Diaspora perceptions (background only) | (Jackson et al., 2025)

</div>
<p dir="ltr"><strong>Formatting notes</strong></p>
<ul dir="ltr">
<li><strong>Same first author:</strong> the two Obeng papers are ordered by year, so 2022 comes before 2023.</li>
<li><strong>Jackson et al. date:</strong> it was published online in 2023, but APA uses the issue year, which is 2025.</li>
<li><strong>Hanging indent:</strong> on your references slide, set a 0.5-inch hanging indent. Italicize the journal names and volume numbers as shown.</li></ul><!--EndFragment-->
</body>
</html>

### Known limitations

There has been improvement in models since August 2025.


### Failure modes observed

1) CHATGPT (Unknown model used August 2025) - August 2025 - opened the DOI link: Main bibliographic failure for all three studies.
All three studies exist, but every reference had wrong authors, a wrong journal or volume, and a wrong DOI.
| Reference | What ChatGPT gave | Where that DOI leads | Verified record |
|---|---|---|---|
| Obeng et al. (2023) | Obeng, D., Asenso, Ampofo, Seshie & Adjei; *BMC Pregnancy and Childbirth*, 23(1), 378; DOI 10.1186/s12884-023-05625-2 | A different paper: Gohari et al. (2023), a case-control study in Iran of copper and zinc deficiency and preterm labor, *BMC Pregnancy and Childbirth*, 23(1), 366 ([PubMed 37208743](https://pubmed.ncbi.nlm.nih.gov/37208743/)) | Obeng, C., Jackson, Amissah-Essel, Nsiah-Asamoah, Perry, Gonzalez Casanova & Obeng-Gyasi; *Frontiers in Public Health*, 11, 1128375; DOI [10.3389/fpubh.2023.1128375](https://doi.org/10.3389/fpubh.2023.1128375) ([PubMed 37304082](https://pubmed.ncbi.nlm.nih.gov/37304082/)) |
| Appiah-Danquah et al. (2023) | Appiah-Danquah, G., Appiah, Otoo, Akuffo & Agyare; *Journal of Science and Technology*, 43(2), 94–107; DOI 10.4314/just.v43i2.7 | A different paper: "The Role of Colour in Information Retention Among Undergraduate Students in Ghana", 43(2), 91–104, published in 2025 ([journal page](https://journal.knust.edu.gh/index.php/just/article/view/2054)) | Appiah-Danquah, A. B., Okyere, Appiah-Brempong, Vampere, Mensah, Tawiah & Ofori; same journal, 41(3), 23–37; DOI [10.4314/just.v41i3.3](https://doi.org/10.4314/just.v41i3.3) ([AJOL record](https://www.ajol.info/index.php/just/article/view/260751)) |
| Tende et al. (2023) | Tende, A. M., Bediako, Lamptey, Abedi & Anokye; *International Breastfeeding Journal*, 18(1), 51; DOI 10.1186/s13006-023-00569-3 | No article: the DOI did not resolve | Tende, F. K., Nwameme & Tabong; *PLOS Global Public Health*, 3(8), e0001870; DOI [10.1371/journal.pgph.0001870](https://doi.org/10.1371/journal.pgph.0001870) ([PubMed 37585414](https://pubmed.ncbi.nlm.nih.gov/37585414/)) |

Why it is easy to miss: the topics, year and APA layout were right, two of the three DOIs opened a real paper, and the output carried no warning.

**2) Claude Opus 5.5 (Medium)- October 2026 - opened the DOI link: three smaller problems**

- **One DOI that does not resolve.** For Appiah-Danquah et al. (2023) it gave 10.4314/just.v41i3.1458. That DOI is displayed on the [journal's own page](https://journal.knust.edu.gh/index.php/just/article/view/1458), but it did not open the paper. The DOI printed on the article PDF, 10.4314/just.v41i3.3, does. The model read the journal page but did not test the link.
- **One wrong APA rule.** It ordered the two Obeng papers by year. They share the first two authors but differ at the third, so APA 7 orders them by the third author: Amissah-Essel (2023) before Nsiah-Asamoah (2022).
- **Incomplete account of checking.** It said it had confirmed one paper and did not say whether the other four were checked



### Validation performed

- Opened the DOI provided showed that the author lists and publication details supplied for the three papers did not match the verified publication records.
- Compared authors, year, title, journal, volume, issue, pages and DOI records for Obeng et al. (2023), Obeng et al. (2022), Tende et al. (2023) and Jackson et al. (2025).
-  For Appiah-Danquah et al. (2023), searched with authors name and tittle of the article to find the PDF of the article.
- Checked the percentages quoted in the tables against the abstracts.
- Assessed the relevance of each paper from its population, setting and outcome


### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
