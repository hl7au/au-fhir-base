### Usage Notes

**Profile specific implementation guidance:**
- The [BodyStructure Reference](http://hl7.org/fhir/R4/extension-bodysite.html) extension may be suitable for use where
   - body site is not implicit in the code found in `Observation.code` and  
   - body site information cannot be adequately captured by a single inline coded element in `Observation.bodySite`.
- The Observation resource can represent a result using a single value in `Observation.value`, or can represent a set of results using either `Observation.component.value` or `Observation.hasMember`. For further guidance, see the [Observation Grouping](https://hl7.org/fhir/R4/observation.html#obsgrouping) section in the FHIR standard.
- When sending observations that group the set of results of a multi-modality procedure:
  - A multi-modality procedure observation is sent with individual component examinations in `Observation.hasMember`.
  - An individual component examination observation is referenced by that multi-modality procedure observation (`Observation.hasMember`) rather than directly at the diagnostic report level (`DiagnosticReport.result`).
