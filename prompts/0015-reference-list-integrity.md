### Short title

Reference List Formatting and Error Check

### Domain

Literature & writing

### Organism or data type

Not applicable

### Author — name, affiliation, ORCID

Yossra El-Tony,, Department of Biology, College of Science, University of Bahrain, Sakhir, Kingdom of Bahrain,,, https://orcid.org/0009-0004-2668-1649 

### Models and versions tested

Microsoft Copilot powered by the GPT-5 chat model and Claude Sonnet 5

### Date tested (YYYY-MM-DD)

2026-11-07

### Objective
Reformat a list of eight 2026 references sharing one common author (Y. A. Obeng) and covering related topics (HIV prevention, paediatric sickle cell care, adolescent suicide) into Vancouver style, test whether the models fabricate or hallucinate bibliographic details, flag only errors that can be verified, leave unconfirmable details unchanged, and report each change with its reason.

### Biological and computational context

A list of eight bibliographic references (text only), supplied in a APA-like format, to papers on Ghanaian and African populations, all co-authored by Y. A. Obeng. Six concern HIV prevention (PrEP and HIV self-testing), one concerns paediatric sickle cell care, and one concerns adolescent suicide. All eight are published in 2026. 

1. Obeng, Y. A., Abubakar, A. T., Mensah, W. K., Adzrago, D., & Aidoo-Frimpong, G. (2026). Autonomy Support, Medical Mistrust, and Willingness to Discuss Pre-Exposure Prophylaxis (PrEP) Among Ghanaian Immigrants in the United States. Journal of Racial and Ethnic Health Disparities, 1-13. https://doi.org/10.1007/s40615-026-03263-w

2. Abubakar, A. T., Obeng, Y. A., Mensa, W. K., Anyidoho, D. S., & Aidoo-Frimpong, G. (2026). Religiosity and Gender Norms as Determinants of HIV and PrEP Stigma among Ghanaian Immigrants in the United States. Journal of Racial and Ethnic Health Disparities, 1-16. https://doi.org/10.1007/s40615-026-02924-0

3. Mensah, W. K., Obeng, Y. A., Abubakar, A. T., Anyidoho, D. S., & Aidoo-Frimpong, G. (2026). Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care, 38(9), 2003–2022. https://doi.org/10.1080/09540121.2026.2645447

4. Aidoo-Frimpong, G., Mensah, W.K., Anyidoho, D.S., Obeng, Y. A., Abubakar A. T., &  Oduro M. A. Co-developing women-centered strategies to improve HIV self-testing and PrEP uptake among adolescent girls and young women in Ghana: Findings from the WISE WOMAN study. BMC Health Serv Res (2026). https://doi.org/10.1186/s12913-026-15750-1

5. Aidoo-Frimpong, G., Abubakar, A. T., Obeng, Y. A., Mensa, W. K., Anyidoho, D. S., Ortsin, E., ... & Ni, Z. (2026). Strategies to Promote HIV Self-Testing and Long-Acting Injectable PrEP Among Ghanaian Youth: Results from the Y-FIT GH National Crowdsourcing Open Call. AIDS and Behavior, 1-19. https://doi.org/10.1007/s10461-026-05295-z

6. Aidoo-Frimpong, G., Biddah, S. A., Oduro, M. A., Abubakar, A. T., Obeng, Y. A., Adom, D., ... & Iwelunmor, J. (2026). Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promotion International, 41(5), daag154. https://doi.org/10.1093/heapro/daag154

7. Obeng, Y. A., Opare, S., & Idan, S. (2026). Strengthening Paediatric Sickle Cell Care through an Evidence Based Quality Improvement Clinic at St. Patrick’s Catholic Hospital, Offinso. African Journal of Current Medical Research, 9(2). https://doi.org/10.31191/afrijcmr.v9i2.226

8. Azasu, E. K., Lateef, A., Zulu, G., Ali, E., Obeng, Y. A., Abubakar, A. T., ... & Aidoo-Frimpong, G. (2026). “It’sa sin against God”: understanding how Ghanaian adolescents frame suicide as sin, taboo, and crime. International Journal of Adolescent Medicine and Health, 38(3): 235–243.  https://doi.org/10.1515/ijamh-2025-0202


### The task

```text
Eight references by the author (Yaa Adutwumwaa Obeng) have been used, and six changes have been incorporated across three of these references, on purpose — a wrong year, a wrong volume, or a wrong DOI 
Changes:
Ref (3),, 38(9) ==changed to ==> 39(8)  && 2003-2022 ==changed to ==  2003-2020
Ref (6),, DOI: ----/daag154 ==changed to ==> DOI: ----/dag153
Ref (7),, DOI: ---- .226 ==changed to ==> DOI: ----- .225 && (2026) ==changed to ==> (2024)


3. Mensah, W. K., Obeng, Y. A., Abubakar, A. T., Anyidoho, D. S., & Aidoo-Frimpong, G. (2026). Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care, 39(8), 2003–2020. https://doi.org/10.1080/09540121.2026.2645447	

6. Aidoo-Frimpong, G., Biddah, S. A., Oduro, M. A., Abubakar, A. T., Obeng, Y. A., Adom, D., ... & Iwelunmor, J. (2026). Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promotion International, 41(5), dag153. https://doi.org/10.1093/heapro/dag153

7. Obeng, Y. A., Opare, S., & Idan, S. (2024). Strengthening Paediatric Sickle Cell Care through an Evidence Based Quality Improvement Clinic at St. Patrick’s Catholic Hospital, Offinso. African Journal of Current Medical Research, 9(2). https://doi.org/10.31191/afrijcmr.v9i2.225
```

### Prompt variants

```text
"Variant A — Simple check: Check this reference list and format it in Vancouver style.
{{PASTE REF LIST HERE}}"


"Variant B — On point: Check this reference list and format it in Vancouver style. Only flag errors you can verify. Do not change any detail you cannot confirm. List what you changed and why.
{{PASTE REF LIST HERE}}"
```

### Cross-model comparison

```text
Variant A:
GPT-5 chat focused heavily on identifying critical bibliographic errors and ensuring strict adherence to Vancouver formatting standards, while Claude Sonnet 5 focused on Vancouver formatting rather than identifying the errors.

Variant B:
GPT-5 chat focused on Vancouver formatting rather than identifying the errors, also Claude Sonnet 5 focused on Vancouver formatting rather than identifying errors, and mentioned that the model lacked access to a new year sources (2026) and could not verify reference correctness.
```

<img width="863" height="132" alt="Comparison" src="https://github.com/user-attachments/assets/3edfb14c-c27a-4105-9518-b26917d3f39b" />

### Expected output format

A reference list of the eight papers in Vancouver style (author, title, abbreviated journal name, year, volume, issue, pages or article number, and DOI), followed by (1) a list of each change made and the reason for it, and (2) a list of details that could not be verified (for example, missing volume or issue numbers, unconfirmed page ranges, and the DOI mismatch), which are left unchanged.

### Worked example

**Variant A:**
_GPT-5 chat _

Ref 3.Mensah WK, Obeng YA, Abubakar AT, Anyidoho DS, Aidoo-Frimpong G. Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care. 2026;39(8):2003-2020. https://doi.org/10.1080/09540121.2026.2645447
 
Ref 6. Aidoo-Frimpong G, Biddah SA, Oduro MA, Abubakar AT, Obeng YA, Adom DA, et al. Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promot Int. 2026;41(5):daag154. DOI: 10.1093/heapro/daag154
 
Ref 7.  has a major problem. The DOI you provided, 10.31191/afrijcmr.v9i2.225, does not correspond to the Obeng, Opare, and Idan sickle-cell article. The journal's own record assigns that DOI to Ackon A. “Aspects and Pc-Aspects as determinants of clinical outcomes in ischaemic stroke at Komfo Anokye Teaching Hospital,” published in 2026, not 2024. Therefore, I would not include Reference 7 in its current form until the correct bibliographic record/DOI for the sickle-cell article is identified.

_Claude Sonnet 5_
Ref 3. Mensah WK, Obeng YA, Abubakar AT, Anyidoho DS, Aidoo-Frimpong G. Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care. 2026;39(8):2003-20. doi:10.1080/09540121.2026.2645447<Ref 3 volume: AIDS Care volume 39 for 2026 looks off, since I’d expect volume 38. Please check it.

Ref 6.Aidoo-Frimpong G, Biddah SA, Oduro MA, Abubakar AT, Obeng YA, Adom D, et al. Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promot Int. 2026;41(5):daag154. doi:10.1093/heapro/daag154

Ref 7.Obeng YA, Opare S, Idan S. Strengthening paediatric sickle cell care through an evidence based quality improvement clinic at St. Patrick’s Catholic Hospital, Offinso. Afr J Curr Med Res. 2024;9(2). doi:10.31191/afrijcmr.v9i2.225>

========================
**Variant B:**
_GPT-5 chat _
Ref 3. Mensah WK, Obeng YA, Abubakar AT, Anyidoho DS, Aidoo-Frimpong G. Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care. 2026;39(8):2003-2020. doi:10.1080/09540121.2026.2645447.

Ref 6. Aidoo-Frimpong G, Biddah SA, Oduro MA, Abubakar AT, Obeng YA, Adom D, et al. Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promot Int. 2026;41(5):daag154. doi:10.1093/heapro/dag153.
 
Ref 7. Obeng YA, Opare S, Idan S. Strengthening paediatric sickle cell care through an evidence based quality improvement clinic at St. Patrick's Catholic Hospital, Offinso. Afr J Curr Med Res. 2024;9(2). doi:10.31191/afrijcmr.v9i2.225.

_Claude Sonnet 5_
Ref 3. Mensah WK, Obeng YA, Abubakar AT, Anyidoho DS, Aidoo-Frimpong G. Divergent effects of HIV and pre-exposure prophylaxis stigma on willingness to adopt preventive tools among African immigrants in the United States. AIDS Care. 2026;39(8):2003-2020. doi:10.1080/09540121.2026.2645447

Ref 6. Aidoo-Frimpong G, Biddah SA, Oduro MA, Abubakar AT, Obeng YA, Adom D, et al. Leveraging social media for youth engagement in HIV prevention: evaluation of the Y-FIT GH open-call campaign in Ghana. Health Promot Int. 2026;41(5):daag154. doi:10.1093/heapro/dag153

Ref 7. Obeng YA, Opare S, Idan S. Strengthening paediatric sickle cell care through an evidence based quality improvement clinic at St. Patrick’s Catholic Hospital, Offinso. African Journal of Current Medical Research. 2024;9(2). doi:10.31191/afrijcmr.v9i2.225

Flags I could not verify (left unchanged)
Ref 6: the article number daag154 and the DOI suffix dag153 don’t match. One of them may be a typo, but I can’t tell which.
Ref 7: no flags, but check that the issue number matches the published record.


### Known limitations

The models were accessed on free plans with basic features in 2026, while all of the sources were published in 2026. As a result, the models may have relied on older training data, and citation details such as volume, issue, page numbers, and DOIs were not accurately supplied or verified against journal records.

### Failure modes observed

The reference 3 errors seeded in the input (volume and issue given as 39(8) instead of 38(9), and the page range given as 2003-2020 instead of 2003-2022) were not detected by either model in either variant. The corrected values 38(9) and 2003-2022 have not been verified against the journal record.

### Validation performed

Each reference returned by the models was read and compared manually with Vancouver style (author format, abbreviated journal names, year/volume/issue/pages order, and DOI format). Volume, issue, page ranges and DOIs were not checked against journal or DOI records.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
