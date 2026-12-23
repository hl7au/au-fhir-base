### Usage Notes

**Profile specific implementation guidance:**
- Results that are free text or report form are represented in `DiagnosticReport.presentedForm`.
- Results that are structured in FHIR resources are referenced in `DiagnosticReport.result`. Each referenced Observation resource represents an individual diagnostic test and result value or component result values.
- For DiagnosticReport resources reporting a study / panel:
  - `DiagnosticReport.code` identifies the study / panel procedure
  - `DiagnosticReport.result` references Observation resources containing results of tests performed as part of the study / panel
- See each Identifier profile page for guidance related to that identifier type.
- For guidance on representing a pathology report issued by the diagnostic service provider, the [AU Base Pathology Report](StructureDefinition-au-pathologyreport.html) profile is preferred.
- For guidance on representing an imaging report issued by the diagnostic service provider, the [AU Base Diagnostic Imaging Report](StructureDefinition-au-imagingreport.html) profile is preferred.
- This profile supports the sex, gender, and related concepts of: Sex Parameter for Clinical Use:
   - When exchanging concepts of sex or gender, refer to the guidance in [Sex and Gender](sexgender.html) and the [Gender Harmony Implementation Guide](http://hl7.org/xprod/ig/uv/gender-harmony/).