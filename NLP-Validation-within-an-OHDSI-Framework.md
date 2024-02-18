# Encouraging Reproducibility and Validity of NLP Implemented by the OHDSI Community 

temp

Natural language processing (NLP) techniques are becoming increasingly sophisticated, and in a complimentary fashion, easier to implement. The ability to extract information from free-text data is a significant boon to observational healthcare research, as critical pieces of information are often locked inside unstructured or semi-structured fields. As NLP algorithms become more common, OHDSI implementers may increase ingestion of NLP derived datapoints into their clinical data tables (e.g., CONDITION_OCCURRENCE.CONDITION_TYPE_CONCEPT_ID), and thus start more frequently using [**NLP** type concept id](https://athena.ohdsi.org/search-terms/terms/32858). Similarly, NLP derived datapoints may increasingly contribute to the results of OHDSI network studies. While this unlocked data availability holds a great deal of potential, these same data contribute significant risk to the validity of findings if the underlying NLP methods are found to be faulty. As a community committed to reproducibility, and demonstrable beneficence to the patients we serve, it is important for the OHDSI contributors to adhere to some standards of reporting regarding the tools and technical precursors of evidence generated via algorithms.

To that end, the NLP Working Group has drafted guidance on evaluating NLP implementation within the OHDSI framework and standards of reporting meant to guide our efforts toward reproducible evidence generation from NLP methodology. These guidelines are built on the foundational work by [Sunyang Fu and colleagues (2022)](https://ascpt.onlinelibrary.wiley.com/doi/10.1111/cts.13463)[1], who identified and sought solutions to a considerable lack of reporting consistency in the literature on NLP applied to observational healthcare datasets.

*1: {{reference in AMA}}*


## Overall recommendations
- Conduct a measurement or evaluation study of the NLP model deployed locally
- If the measurement study is disseminated: 1) provide a reference, and 2) provide evaluation and methods
- If measurement study is NOT disseminated: 1) report evaluation methods with enough information to allow replication, and 2) provide a summary of the full NLP pipeline.

## Evaluation of CDM Environment, Data Source, and Cohort
- Potential variability between measurement environment and deployment environment (e.g., changes in EHR systems evaluation and deployment of a model; changes in local pathology reporting requirements)
- Detailed cohort definition and methods for constructing the cohort, including any screening procedures used.
  - This is another area in which OHDSI excels! Cohort definitions can be produced in a standardized format via the open source software from the OHDSI community, such as [ATLAS](https://github.com/OHDSI/Atlas/wiki) and [CirceR](https://ohdsi.github.io/Hades/packages.html#_Cohort_construction_and_evaluation_).
  - If screening has included efforts to compare and contrast different cohort characteristics, or cohort diagnostics have been conducted via packages such as those found in [HADES Cohort construction and evaluation](https://ohdsi.github.io/Hades/packages.html#_Cohort_construction_and_evaluation_), provide a permalink or some mechanism for long-term evaluation of those screening procedures used.
- Details regarding the unique structure of your environment in crafting the cohorts.
  - This may include utilization of your metadata table, with documentation of unique data characteristics that might impact this cohort, or across your data as a whole. For example, your healthcare system may have absorbed a new hospital with a well populated oncology program, leading to a significant influx of cancer patients available in a particular year, but limited pathology notes available for NLP prior to that date.

## (UNDER CONSTRUCTION)