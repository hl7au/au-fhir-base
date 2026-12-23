### Usage Notes

**Profile specific implementation guidance:**
- Results that are free text or report form are represented in `DiagnosticReport.presentedForm`.
- Results that are structured in FHIR resources are referenced in `DiagnosticReport.result`. Each referenced Observation resource represents an individual imaging examination and result value or component result values.
- For DiagnosticReport resources reporting a study:
  - `DiagnosticReport.code` identifies the study procedure (e.g. Chest X-ray)
  - `DiagnosticReport.result` references Observation resources containing results of examinations performed as part of the study
- See each Identifier profile page for guidance related to that identifier type.
- The radiology laboratory is sent as a reference to an Organization in `DiagnosticReport.performer`.
- Each radiologist is sent as a references to a PractitionerRole resource in `DiagnosticReport.performer`.
- This profile supports the sex, gender, and related concepts of: Sex Parameter for Clinical Use:
   - When exchanging concepts of sex or gender, refer to the guidance in [Sex and Gender](sexgender.html) and the [Gender Harmony Implementation Guide](http://hl7.org/xprod/ig/uv/gender-harmony/).  
