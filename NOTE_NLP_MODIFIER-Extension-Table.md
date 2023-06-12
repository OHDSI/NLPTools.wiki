  The purpose of the NOTE_NLP proposal is to give NLP-derived data an actionable home within the OHDSI ecosystem.  See here for the details of the [NOTE_NLP proposal](https://docs.google.com/document/d/1yjHFwYJN1Xz8QzrWN2uYPCLasmsZCDmF-bZKUNb_H7E/edit).  From the proposal: "The NOTE_NLP table is not integrated into Atlas or any of the OHDSI methods libraries.  Consequently, NLP-derived data deposited into the NOTE_NLP table cannot be integrated into OHDSI network studies without resorting to ad hoc workarounds. This proposal aims to create conventions to enable NLP-derived data to be more widely used within the OHDSI community."

A current limitation of the NLP_NOTE table (even including its version post-NOTE_NLP proposal) is that it does not contain enough data to support the transfer from itself to the clinical event tables.  An ETLer will require access to the full data model of the local NLP pipeline in order to move data from NOTE_NLP to clinical event tables e.g., PROCEDURE_OCCURRENCE, DRUG_EXPOSRE, CONDITION_OCCURRENCE, and MEASUREMENT.

Some examples that highlight the challenge:

* NOTE_NLP to CONDITION_OCCURRENECE
  * Entry in the Condition domain in NOTE.note_nlp_concept_id routes to CONDITION_OCCURRENCE.condition_concept_id.
  * NOTE.person_id routes to CONDITION_OCCURRENCE.person_id.
  * CONDITION_OCCURRENCE.condition_type_concept_id hardcoded to the ‘NLP’ type concept.
  * But what about?
    * CONDITION_OCCURRENCE.start_date
    * CONDITION_OCCURRENCE.end_date
  * The current NOTE_NLP.nlp_date explicitly states that it is  ‘The date of the note processing.’  Not the date that the clinical event occurred to the patient.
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

Proposed solution: 
  * New extension table: NOTE_NLP_MODIFIER

| name                               | data type    | NULL     |
|------------------------------------|--------------|----------|
| note_nlp_modifier_id               | BIGINT       | NOT NULL |
| note_nlp_id                        | BIGINT       | NOT NULL |
| note_nlp_modifier_field_concept_id | BIGINT       | NOT NULL |
| note_nlp_modifier_date             | DATE         | NULL     |
| note_nlp_modifier_string           | VARCHAR(250) | NULL     |
| note_nlp_modifier_concept_id       | BIGINT       | NULL     |
| note_nlp_modifier_number           | NUMERIC      | NULL     |


Some examples that highlight the solution the NOTE_NLP_MODIFIER provides:

* NOTE_NLP to CONDITION_OCCURRENECE
  * Entry in the Condition domain in NOTE.note_nlp_concept_id routes to CONDITION_OCCURRENCE.condition_concept_id.
  * NOTE.person_id routes to CONDITION_OCCURRENCE.person_id.
  * CONDITION_OCCURRENCE.condition_type_concept_id hardcoded to the ‘NLP’ type concept.
  * But what about?
    * CONDITION_OCCURRENCE.start_date
    * CONDITION_OCCURRENCE.end_date
  * The current NOTE_NLP.nlp_date explicitly states that it is  ‘The date of the note processing.’  Not the date that the clinical event occurred to the patient.
* NOTE_NLP to MEASUREMENT
  * Entry in the Measurement domain in NOTE.note_nlp_concept_id routes to MEASUREMENT.measurement_concept_id.
  * NOTE.person_id routes to MEASUREMENT.person_id.
  * MEASUREMENT.measurement_type_concept_id hardcoded to the ‘NLP’ type concept.
  * But what about?
    * MEASUREMENT.measurment_date
    * MEASUREMENT.value_as_number
    * MEASUREMENT.value_as_concept_id
    * MEASUREMENT.unit_concept_id


