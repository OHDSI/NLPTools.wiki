This page documents a proposal to add an extension table to hang off the NOTE_NLP table to enable the full translation of NLP-derived data into the OMOP clinical event tables.

# NOTE_NLP Proposal Overview

The purpose of the NOTE_NLP proposal is to give NLP-derived data an actionable home within the OHDSI ecosystem.  See here for the details of the [NOTE_NLP proposal](https://docs.google.com/document/d/1yjHFwYJN1Xz8QzrWN2uYPCLasmsZCDmF-bZKUNb_H7E/edit).  The NOTE_NLP table is not integrated into Atlas or any of the OHDSI methods libraries.  Consequently, NLP-derived data deposited into NOTE_NLP cannot be integrated into OHDSI network studies without ad hoc workarounds. This proposal aims to create conventions to enable NLP-derived data to be more widely used within the OHDSI community.

# NOTE_NLP_MODIFIER Extension

A current limitation of the NLP_NOTE table (even including its version after NOTE_NLP proposal) is that it does not contain enough data to support the transfer from itself to the clinical event tables.  An ETLer will require access to the full data model of the local NLP pipeline in order to move data from NOTE_NLP to clinical event tables e.g., PROCEDURE_OCCURRENCE, DRUG_EXPOSURE, CONDITION_OCCURRENCE, and MEASUREMENT.

## Challenges

Some examples that highlight the challenges:

* NOTE_NLP to CONDITION_OCCURRENECE
  * Entry in the Condition domain in NOTE.note_nlp_concept_id routes to CONDITION_OCCURRENCE.condition_concept_id.
  * NOTE.person_id routes to CONDITION_OCCURRENCE.person_id.
  * CONDITION_OCCURRENCE.condition_type_concept_id hardcoded to the ‘NLP’ type concept.
  * But what about?
    * CONDITION_OCCURRENCE.start_date
    * CONDITION_OCCURRENCE.end_date
  * The current NOTE_NLP.nlp_date explicitly states that it is ‘The date of the note processing.’  Not the date that the clinical event occurred to the patient.
* NOTE_NLP to MEASUREMENT
  * Entry in the Measurement domain in NOTE.note_nlp_concept_id routes to MEASUREMENT.measurement_concept_id.
  * NOTE.person_id routes to MEASUREMENT.person_id.
  * MEASUREMENT.measurement_type_concept_id hardcoded to the ‘NLP’ type concept.
  * But what about?
    * MEASUREMENT.measurment_date
    * MEASUREMENT.value_as_number
    * MEASUREMENT.value_as_concept_id
    * MEASUREMENT.unit_concept_id

We need a solution that enables the separation of responsibilities between NLP programmers and data architects.
  * NLP programmers deposit outputs into the NOTE_NLP table.
  * Data architects ETL the content of the NOTE_NLP table to the clinical event tables and update the polymorphic foreign key enabling the NOTE_NLP table to point to entries/rows in any clinical event tables.

## NOTE_NLP_MODIFIER
 
To solve the above challenges, add a new extension table NOTE_NLP_MODIFIER that hangs off of NOTE_NLP.

NOTE_NLP_MODIFIER

| name                               | data type    | NULL     |
|------------------------------------|--------------|----------|
| note_nlp_modifier_id               | BIGINT       | NOT NULL |
| note_nlp_id                        | BIGINT       | NOT NULL |
| note_nlp_modifier_field_concept_id | BIGINT       | NOT NULL |
| note_nlp_modifier_date             | DATE         | NULL     |
| note_nlp_modifier_string           | VARCHAR(250) | NULL     |
| note_nlp_modifier_concept_id       | BIGINT       | NULL     |
| note_nlp_modifier_number           | NUMERIC      | NULL     |


## Challenges Solved

The NLP programmer adds modifying rows in NOTE_NLP_MODIFIER that fill out the details not present in NOTE_NLP.  This enables full translation from NOTE, NOTE_NLP, and NOTE_NLP_MODIFER into the OMOP clinical event table.s

* NOTE_NLP to CONDITION_OCCURRENECE
  * Entry 1
    * NOTE_NLP_MODIFIER.note_nlp_modifier_field_concept_id = 1147130 = 'condition_occurrence.condition_start_date'
    * NOTE_NLP_MODIFIER.note_nlp_modifier_date = '1/1/2010'

* NOTE_NLP to MEASUREMENT
    * Entry 1
      * NOTE_NLP_MODIFIER.note_nlp_modifier_field_concept_id = 1147141 = 'measurement.measurement_date'
      * NOTE_NLP_MODIFIER.note_nlp_modifier_date = '1/1/2010' 
   * Entry 2
      * NOTE_NLP_MODIFIER.note_nlp_modifier_field_concept_id = 1147145 = 'measurement.value_as_number'
      * NOTE_NLP_MODIFIER.note_nlp_modifier_number = 1.2
