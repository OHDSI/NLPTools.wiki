# Encouraging Reproducibility and Validity of NLP Implemented by the OHDSI Community 

Natural language processing (NLP) techniques are becoming increasingly sophisticated, and in a complimentary fashion, easier to implement. The ability to extract information from free-text data is a significant boon to observational healthcare research, as critical pieces of information are often locked inside unstructured or semi-structured fields. As NLP algorithms become more common, OHDSI implementers may increase ingestion of NLP derived datapoints into their clinical data tables (e.g., CONDITION_OCCURRENCE.CONDITION_TYPE_CONCEPT_ID), and thus start more frequently using [**NLP** type concept id](https://athena.ohdsi.org/search-terms/terms/32858). Similarly, NLP derived datapoints may increasingly contribute to the results of OHDSI network studies. While this unlocked data availability holds a great deal of potential, these same data contribute significant risk to the validity of findings if the underlying NLP methods are found to be faulty. As a community committed to reproducibility, and demonstrable beneficence to the patients we serve, it is important for the OHDSI contributors to adhere to some standards of reporting regarding the tools and technical precursors of evidence generated via algorithms.

To that end, the NLP Working Group has drafted standards of reporting meant to guide our efforts toward reproducible evidence generation from NLP methodology. These guidelines do not discuss ideal criteria for the validation of model types, but rather focus entirely upon the evaluation of **reporting characterstics** available for an OHDSI member's pipeline. These guidelines are built on the foundational work by [Sunyang Fu and colleagues (2022)](https://ascpt.onlinelibrary.wiley.com/doi/10.1111/cts.13463)[1], who identified and sought solutions to a considerable lack of reporting consistency in the literature on NLP applied to observational healthcare datasets.

*1: {{reference in AMA}}*

### Important note on the scope of these guidelines

The present wiki section's sole focus is on the evaluation of model **reporting**, in contrast to a focus on establishing guidelines for model **evaluation**. Criteria used to evaluate model accuracy and validity in the context of model development is crucial, but highly dependent upon the models used. For example, the criteria required to properly evaluate a BERT-based model trained to extract information from pathology reports is going to differ significantly from those required to evaluate prompt-engineering approaches implemented against a generative pre-trained transformer (GPT). While the NLP Working group encourages model evaluation using tools deemed appropraite for the domain of NLP research, the working group does not presently provide criteria for determing the applicability of, or a unified methodology for, evaluating NLP models. The NLP working group is presently drafting a summary of available approaches for commonly used models, but we emphasize that ultimately, the appropriateness of evaluations are expected assessments from OHDSI contributing members against their locally implemented NLP models. Given the rapid and exciting developments taking place within the NLP research community, it is important that NLP implementers familiarize themselves with evaluation criteria deemed appropriate for their model or model type by the relevant informatics communities. 

## Reporting Guidelines and Scoring System

### Reporting Guidelines

The guidelines are meant to be used as early in pipeline deployment as possible to assist OHDSI contributors in meeting a minimal reporting requirement to encourage confidence in NLP provided data between contributing member institutions. When in doubt, implementers and developers are encouraged to report all criteria and deployment practices required to ensure the method is transparent and reproducible. As many of design decisions are challenging to implement post-hoc, we encourage frequent review of these critiria during pipeline deployment and review. It is our intent that review of criteria during the consideration of design decisions will allow for a conceptual skeleton upon which to build documentation. Adequate documentation of methodology is particularly relevant in network studies where ability to assess NLP derived data of a contributing dataset cannot be performed without appropriately reported information given lack of access to source data. 

### Scoring System

To further advance the assessment of cross-site contributions of NLP derived data to an OMOP instance, we have developed a preliminary scoring system that is intended to quickly communicate quality of reporting. The scoring system works in tandem with the suggested reporting guidelines as a means to weight the importance of certain reporting requirements. The weights reflect the relative importance of each category in ensuring the quality and transparency of NLP-derived data within the context of OHDSI's network studies and data sharing. As development of the scoring system continues, a goal will be for the score to be leveraged in automated data quality checks (e.g., via the XXXXX package assessing contributing partner data applicability). Even when not involved in network studies however, NLP implementers are encouraged to attend to the weights, as these are meant to communicate the NLP WG's initial assessment of the most important factors influencing reproducibility of methodology. 

*Again, the scoring system is designed to be used as a quick reference for the quality of reporting, and is not intended to be used as a comprehensive evaluation of the NLP model itself.*

# Scoring Distribution
**Important Note on Scoring System:** While we are excited to share this preliminary scoring system, we emphasize that *the scoring system is not yet ready for use in production*. We encourage the community to provide feedback on the scoring system, and to consider the scoring system as a work in progress.

## Categories

An overall score is provided, and then broken down into sub-scores summarizing across categories. Weighting toward an overall score occurs both at the level of category as well as at the level of individual items contributing to the category score. Each weighting reflects the NLP working groups assessed importance of the individual items.

### Overall Score (100 pts)

- **Background measurement/evaluation study conducted prior to deployment** (*25 points*)
  - References and background information regarding where and how the original model was evaluated.
- **Cohort and data generalizability assessment** (*20 points*)
  - Generalizability of the included cohort(s) and data is important in assessing potential performance across different sites and populations.
- **Corpus annotation methodology** (*15 points*)
  - Proper annotation is fundamental to the training and performance of NLP algorithms, impacting the model's reliability.
- **NLP Algorithm and framework definition** (*25 points*)
  - Essential for replication, understanding method limitations, and evaluating model performance.
- **NLP evaluation and refinement within the local context** (*15 points*)
  - Ongoing evaluation and refinement of the NLP system post-deployment.

### Background Measurement/Evaluation Study (25 pts)
- Conduct a measurement or evaluation study of the NLP model deployed locally
- If the measurement study is disseminated: 1) provide a reference, and 2) provide evaluation and methods
- If measurement study is NOT disseminated: 1) report evaluation methods with enough information to allow replication, and 2) provide a summary of the full NLP pipeline.

### Cohort and Data Generalizability (20 pts)
- Potential variability between measurement environment and deployment environment (e.g., changes in EHR systems evaluation and deployment of a model; changes in local pathology reporting requirements)
- Detailed cohort definition and methods for constructing the cohort, including any screening procedures used.
  - This is another area in which OHDSI excels! Cohort definitions can be produced in a standardized format via the open source software from the OHDSI community, such as [ATLAS](https://github.com/OHDSI/Atlas/wiki) and [CirceR](https://ohdsi.github.io/Hades/packages.html#_Cohort_construction_and_evaluation_).
  - If screening has included efforts to compare and contrast different cohort characteristics, or cohort diagnostics have been conducted via packages such as those found in [HADES Cohort construction and evaluation](https://ohdsi.github.io/Hades/packages.html#_Cohort_construction_and_evaluation_), provide a permalink or some mechanism for long-term evaluation of those screening procedures used.
- Details regarding the unique structure of your environment in crafting the cohorts.
  - This may include utilization of your metadata table, with documentation of unique data characteristics that might impact this cohort, or across your data as a whole. For example, your healthcare system may have absorbed a new hospital with a well populated oncology program, leading to a significant influx of cancer patients available in a particular year, but limited pathology notes available for NLP prior to that date.

### Corpus Annotation (15 pts)

### NLP Algorithm and framework (25 pts)

### NLP Evaluation and Refinement (15 pts)

## (UNDER CONSTRUCTION)