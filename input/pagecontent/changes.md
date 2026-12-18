### Release TBD
- Publication date: TBD
- Publication status: TBD
- Based on FHIR version: 4.0.1
 
This change log documents the significant updates and resolutions implemented from version <a href="https://hl7.org.au/fhir/7.0.0-ballot1/index.html">7.0.0-ballot1</a> to TBD. 

#### Breaking Changes <a name="breakingchangestbd"></a>
This version introduces the following non-compatible changes.
<ul>
 <li><a href="StructureDefinition-au-medication.html">AU Base Medication</a>:
    <ul>
      <li>Changed Medication.code.coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationadministration.html">AU Base MedicationAdministration</a>:
    <ul>
      <li>Changed MedicationAdministration.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationdispense.html">AU Base MedicationDispense</a>:
    <ul>
      <li>Changed MedicationDispense.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58679">FHIR-58679</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationrequest.html">AU Base MedicationRequest</a>:
    <ul>
      <li>Changed MedicationRequest.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationstatement.html">AU Base MedicationStatement</a>:
    <ul>
      <li>Changed MedicationStatement.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58680">FHIR-58680</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Removed invariant inv-pat-5 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
    <ul>
      <li>Removed invariant inv-pra-4 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a>:
    <ul>
      <li>Removed invariant inv-relper-4 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-date-of-arrival.html">Date of Arrival in Australia</a>:
    <ul>
      <li>Changed date accuracy indicator extension URL (<a href="https://jira.hl7.org/browse/FHIR-59704">FHIR-59704</a>).</li>
    </ul>
  </li>
</ul>

#### Reinstated
This version of current build reinstates profiles not included in the AU Base 7.0.0-ballot1 release:
<ul>
  <li>Ethnicity extension</li>
</ul>

#### Changes in This Version
<ul>
  <li>Deprecated code systems (the CodeSystem resources only; the MIMS and PBS code systems and their canonical URLs remain in use):
    <ul>
      <li><a href="CodeSystem-mims-external.html">Monthly Index of Medical Specialties (MIMS)</a> (<a href="https://jira.hl7.org/browse/FHIR-58097">FHIR-58097</a>)</li>
      <li><a href="CodeSystem-pbs-item-external.html">PBS Item Codes</a> (<a href="https://jira.hl7.org/browse/FHIR-58097">FHIR-58097</a>)</li>
    </ul>
  </li>
  <li>Deprecated value sets:
    <ul>
      <li><a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>)</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medication.html">AU Base Medication</a>:
    <ul>
      <li>Changed Medication.code.coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
       <li>Removed GTIN additional binding from Medication.code and added interim advice on representing GTIN codes pending community agreement (<a href="https://jira.hl7.org/browse/FHIR-59776">FHIR-59776</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationadministration.html">AU Base MedicationAdministration</a>:
    <ul>
      <li>Changed MedicationAdministration.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
      <li>Removed GTIN additional binding from MedicationAdministration.medication[x] and added interim advice on representing GTIN codes pending community agreement (<a href="https://jira.hl7.org/browse/FHIR-59776">FHIR-59776</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationdispense.html">AU Base MedicationDispense</a>:
    <ul>
      <li>Changed MedicationDispense.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58679">FHIR-58679</a>).</li>
      <li>Removed GTIN additional binding from MedicationDispense.medication[x] and added interim advice on representing GTIN codes pending community agreement (<a href="https://jira.hl7.org/browse/FHIR-59776">FHIR-59776</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationrequest.html">AU Base MedicationRequest</a>:
    <ul>
      <li>Changed MedicationRequest.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58677">FHIR-58677</a>).</li>
      <li>Removed GTIN additional binding from MedicationRequest.medication[x] and added interim advice on representing GTIN codes pending community agreement (<a href="https://jira.hl7.org/browse/FHIR-59776">FHIR-59776</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-medicationstatement.html">AU Base MedicationStatement</a>:
    <ul>
      <li>Changed MedicationStatement.medication[x].coding.extension slice name for the Medication Type extension from medicationClass to medicationType (<a href="https://jira.hl7.org/browse/FHIR-58680">FHIR-58680</a>).</li>
      <li>Removed GTIN additional binding from MedicationStatement.medication[x] and added interim advice on representing GTIN codes pending community agreement (<a href="https://jira.hl7.org/browse/FHIR-59776">FHIR-59776</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-pathologyreport.html">AU Base Pathology Report</a>:
    <ul>
      <li>Changed DiagnosticReport.code binding to RCPA - SPIA Requesting Pathology Terminology Reference Set (preferred) (<a href="https://jira.hl7.org/browse/FHIR-57529">FHIR-57529</a>).</li>
      <li>Removed guidance on using discipline specific value sets for DiagnosticReport.code (<a href="https://jira.hl7.org/browse/FHIR-57529">FHIR-57529</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Removed invariant inv-pat-5 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
    <ul>
      <li>Removed invariant inv-pra-4 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a>:
    <ul>
      <li>Removed invariant inv-relper-4 from RSG.jurisdiction that bound <a href="ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (extensible) (<a href="https://jira.hl7.org/browse/FHIR-58632">FHIR-58632</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-paioidentifier.html">AU PAID-O Identifier</a>:
    <ul>
      <li>Identifier.value invariant inv-paid-1 additional 10 digit prefix constraints (<a href="https://jira.hl7.org/browse/FHIR-55574">FHIR-55574</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-au-paididentifier.html">AU PAID-O Identifier</a>:
    <ul>
      <li>Identifier.value invariant inv-paio-1 additional 10 digit prefix constraints (<a href="https://jira.hl7.org/browse/FHIR-55574">FHIR-55574</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-date-of-arrival.html">Date of Arrival in Australia</a>:
    <ul>
      <li>Changed date accuracy indicator extension URL (<a href="https://jira.hl7.org/browse/FHIR-59704">FHIR-59704</a>).</li>
    </ul>
  </li>
  <li><a href="StructureDefinition-medication-generic-name.html">Medication Generic Drug Name</a>:
    <ul>
      <li>Changed description and element definitions to represent the generic drug name (e.g. active ingredient name) rather than a generic brand product name (<a href="https://jira.hl7.org/browse/FHIR-57962">FHIR-57962</a>).</li>
    </ul>
  </li>
</ul>

### Release 7.0.0-ballot1
- Publication date: 2026-07-27
- Publication status: Ballot for Working Standard
- Based on FHIR version: 4.0.1
 
This change log documents the significant updates and resolutions implemented from version <a href="https://hl7.org.au/fhir/6.0.0/index.html">6.0.0</a> to <a href="https://hl7.org.au/fhir/7.0.0-ballot1/index.html">7.0.0-ballot1</a>. The changes in this update are for ballot.

#### Breaking Changes
This version introduces the following non-compatible changes.
<ul>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-paioidentifier.html">AU PAI-O Identifier</a>:
    <ul>
      <li>Identifier.type.coding fixed to PAIO (<a href="https://jira.hl7.org/browse/FHIR-55738">FHIR-55738</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australianbusinessnumber.html">AU Australian Business Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ABN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
 <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australiancompanynumber.html">AU Australian Company Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ACN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
 <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australianregistredbodynumber.html">AU Australian Registered Body Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ARBN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-au-v2-0203.html">IdentifierType AU</a>:
    <ul>
      <li>Concept definition  for NOI (<a href="https://jira.hl7.org/browse/FHIR-55738">FHIR-55738</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-resource-tag.html">Resource Tag</a>:
    <ul>
      <li>Corrected invalid OID to match HL7 Australia OID registry (<a href="https://jira.hl7.org/browse/FHIR-57881">FHIR-57881</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-service-provision-conditions.html">Service Provision Conditions Australian Concepts</a>:
    <ul>
      <li>Deprecated code BBO (<a href="https://jira.hl7.org/browse/FHIR-55575">FHIR-55575</a>).</li>
      <li>Deprecated code FBB (<a href="https://jira.hl7.org/browse/FHIR-55576">FHIR-55576</a>).</li>
      <li>Concept definition corrected for code FAP (<a href="https://jira.hl7.org/browse/FHIR-55577">FHIR-55577</a>).</li>
      <li>Concept definition made narrower for code NFE (<a href="https://jira.hl7.org/browse/FHIR-55578">FHIR-55578</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/ValueSet-service-provision-conditions.html">Service Provision Conditions Australian Concepts</a>:
    <ul>
      <li>Removed deprecated codes (BBO, FBB) (<a href="https://jira.hl7.org/browse/FHIR-55575">FHIR-55575</a>, <a href="https://jira.hl7.org/browse/FHIR-55576">FHIR-55576</a>)</li>
    </ul>
  </li>
</ul>

#### Not Included
The <a href="https://hl7.org.au/fhir/7.0.0-ballot1/generalguidance.html#hl7-au-fhir-artefact-release-publishing-policy">HL7 AU FHIR Artefact Release Publishing Policy</a> is applied in this release. This includes the editorial removal of artefacts at AFMM DRAFT 0 maturity level in official publications. These artefacts may be published in future versions of AU Base and implementers are recommended to refer to the [current build of AU Base](https://build.fhir.org/ig/hl7au/au-fhir-base/) where these artefacts may be available if retained in the specification.
<ul>
  <li>Ethnicity extension</li>
</ul>

#### Changes in This Version
<ul>
  <li>New profiles:
    <ul>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-endpoint.html">AU Base Endpoint</a> (<a href="https://jira.hl7.org/browse/FHIR-56326">FHIR-56326</a>,<a href="https://jira.hl7.org/browse/FHIR-57762">FHIR-57762</a>,<a href="https://jira.hl7.org/browse/FHIR-57761">FHIR-57761</a>)</li>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-hae.html">AU HAE</a> (<a href="https://jira.hl7.org/browse/FHIR-54928">FHIR-54928</a>, <a href="https://jira.hl7.org/browse/FHIR-56102">FHIR-56102</a>)</li>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-hspo.html">AU HSP-O</a> (<a href="https://jira.hl7.org/browse/FHIR-54923">FHIR-54923</a>)</li>
    </ul>
  </li>
   <li>New code systems:
    <ul>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-au-endpoint-connection-type.html">Endpoint Connection Type AU</a> (<a href="https://jira.hl7.org/browse/FHIR-57759">FHIR-57759</a>)</li>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-au-endpoint-payload-type.html">Endpoint Payload Type AU</a> (<a href="https://jira.hl7.org/browse/FHIR-57760">FHIR-57760</a>)</li>
    </ul>
  </li>
  <li>New value sets:
    <ul>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/ValueSet-au-endpoint-connection-type-extended.html">Endpoint Connection Type - AU Extended</a> (<a href="https://jira.hl7.org/browse/FHIR-57762">FHIR-57762</a>)</li>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/ValueSet-au-endpoint-payload-type-extended.html">Endpoint Payload Type - AU Extended</a> (<a href="https://jira.hl7.org/browse/FHIR-57761">FHIR-57761</a>)</li>
    </ul>
  </li>
  <li>Deprecated extensions:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-no-fixed-address.html">No Fixed Address</a> extension (<a href="https://jira.hl7.org/browse/ FHIR-56041">FHIR-56041</a>)</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-medication.html">AU Base Medication</a>:
    <ul>
      <li> pre-adoption guidance for Medication.ingredient.strength[x] to use <a href="http://hl7.org/fhir/uv/xver-r5.r4/0.1.0/StructureDefinition-ext-R5-Medication.ing.strength.html">ExtensionMedication_Ingredient_Strength</a> (<a href="https://jira.hl7.org/browse/FHIR-57900">FHIR-57900</a>). </li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-medicationstatement.html">AU Base MedicationStatement</a>:
    <ul>
      <li> MedicationStatement.medication[x] binding to Australian Medication Use (preferred) (<a href="https://jira.hl7.org/browse/FHIR-53469">FHIR-53469</a>).</li>
      <li>Added guidance for representing no known medications for a patient (<a href="https://jira.hl7.org/browse/FHIR-53469">FHIR-53469</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-organization.html">AU Base Organization</a>:
    <ul>
      <li>Added AU HAE as an option for Organization.identifier (<a href="https://jira.hl7.org/browse/FHIR-54928">FHIR-54928</a>).</li>
      <li>Added AU HSP-O as an option for Organization.identifier (<a href="https://jira.hl7.org/browse/FHIR-54923">FHIR-54923</a>).</li>
    </ul>
  </li>
      <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-address.html">Australian Address</a>:
  <ul>
      <li>Removed Australian <a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-no-fixed-address.html">No Fixed Address</a> added HL7 extension pack <a href="http://hl7.org/fhir/StructureDefinition/no-fixed-address">No Fixed Address</a> (<a href="https://jira.hl7.org/browse/ FHIR-56041">FHIR-56041</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-paioidentifier.html">AU PAI-O Identifier</a>:
    <ul>
      <li>Identifier.type.coding fixed to PAIO (<a href="https://jira.hl7.org/browse/FHIR-55738">FHIR-55738</a>).</li>
    </ul>
  </li>
   <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australianbusinessnumber.html">AU Australian Business Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ABN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
 <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australiancompanynumber.html">AU Australian Company Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ACN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
 <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/StructureDefinition-au-australianregistredbodynumber.html">AU Australian Registered Body Number</a>:
    <ul>
      <li>Identifier.type.coding fixed to ARBN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-au-v2-0203.html">IdentifierType AU</a>:
    <ul>
      <li>Concept definition  for NOI (<a href="https://jira.hl7.org/browse/FHIR-55738">FHIR-55738</a>).</li>
      <li>Added code PAIO (<a href="https://jira.hl7.org/browse/FHIR-55738">FHIR-55738</a>).</li>
      <li>Added code HSPO (<a href="https://jira.hl7.org/browse/FHIR-56101">FHIR-56101</a>).</li>
      <li>Added code HAE (<a href="https://jira.hl7.org/browse/FHIR-56102">FHIR-56102</a>).</li>
      <li>Added codes ABN, ACN, ARBN (<a href="https://jira.hl7.org/browse/FHIR-56103">FHIR-56103</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-service-provision-conditions.html">Service Provision Conditions Australian Concepts</a>:
    <ul>
      <li>Deprecated code BBO (<a href="https://jira.hl7.org/browse/FHIR-55575">FHIR-55575</a>).</li>
      <li>Deprecated code FBB (<a href="https://jira.hl7.org/browse/FHIR-55576">FHIR-55576</a>).</li>
      <li>Added code BB (<a href="https://jira.hl7.org/browse/FHIR-55575">FHIR-55575</a>).</li>
      <li>Added code MIX (<a href="https://jira.hl7.org/browse/FHIR-55576">FHIR-55576</a>).</li>
     <li>Concept definition corrected for code FAP (<a href="https://jira.hl7.org/browse/FHIR-55577">FHIR-55577</a>).</li>
      <li>Concept definition made narrower for code NFE (<a href="https://jira.hl7.org/browse/FHIR-55578">FHIR-55578</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/ValueSet-service-provision-conditions.html">Service Provision Conditions Australian Concepts</a>:
    <ul>
      <li>Removed deprecated codes (BBO, FBB) (<a href="https://jira.hl7.org/browse/FHIR-55575">FHIR-55575</a>, <a href="https://jira.hl7.org/browse/FHIR-55576">FHIR-55576</a>)</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/7.0.0-ballot1/CodeSystem-resource-tag.html">Resource Tag</a>:
    <ul>
      <li>Corrected invalid OID to match HL7 Australia OID registry (<a href="https://jira.hl7.org/browse/FHIR-57881">FHIR-57881</a>).</li>
    </ul>
  </li>
</ul>

### Release 6.0.0
- Publication date: 2026-01-14
- Publication status: Working Standard (Trial Use)
- Based on FHIR version: 4.0.1
 
This change log documents the significant updates and resolutions implemented from version [6.0.0-ballot](https://hl7.org.au/fhir/6.0.0-ballot/index.html) to [6.0.0](https://hl7.org.au/fhir/6.0.0/index.html).

#### Breaking Changes
This version introduces the following non-compatible changes.
<ul>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Added invariant inv-pat-6 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
    <ul>
     <li>Added invariant inv-pra-5 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a>:
    <ul>
      <li>Added invariant inv-relper-5 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
 </ul>

##### Not Included
The [HL7 AU FHIR Artefact Release Publishing Policy](generalguidance.html#hl7-au-fhir-artefact-release-publishing-policy) is applied in this release. This includes the editorial removal of artefacts at AFMM <b>DRAFT 0</b> maturity level in official publications. These artefacts may be published in future versions of AU Base and implementers are recommended to refer to the [current build of AU Base](http://build.fhir.org/ig/hl7au/au-fhir-base) where these artefacts may be available if retained in the specification.
<ul>
  <li>Ethnicity extension</li>
</ul>

#### Changes in This Version
<ul>
  <li>New code systems:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-communication-request-category.html">Communication Request Category</a> (<a href="https://jira.hl7.org/browse/FHIR-51889">FHIR-51889</a>, <a href="https://jira.hl7.org/browse/FHIR-51890">FHIR-51890</a>, <a href="https://jira.hl7.org/browse/FHIR-51891">FHIR-51891</a>)</li>
    </ul>
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-au-digital-health-source-system.html">Australian Digital Health Source System </a> (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>)</li>
    </ul>
  </li>
  <li>New value sets:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/ValueSet-rsg-source.html">AU Recorded Sex or Gender (RSG) Source</a> (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>)</li>
    </ul>
  </li>
  <li>Deprecated extensions:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-result-copies-to.html">Result Copies To</a> (<a href="https://jira.hl7.org/browse/FHIR-51916">FHIR-51916</a>)</li>
    </ul>
  </li>
  <li>Removed code systems:
    <ul>
     <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-communicationrequest-reason.html">Communication Request Reason</a> (<a href="https://jira.hl7.org/browse/FHIR-51889">FHIR-51889</a>, <a href="https://jira.hl7.org/browse/FHIR-51890">FHIR-51890</a>, <a href="https://jira.hl7.org/browse/FHIR-51891">FHIR-51891</a>)</li>
    </ul>
  </li>
  <li>Deprecated value sets:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0/ValueSet-amt-mp-codes.html">AMT Medicinal Product and Substances</a> (<a href="https://jira.hl7.org/browse/FHIR-44781">FHIR-44781</a>)</li>
    </ul>
  </li>
  <li>Added guidance on representing body site and laterality for AU Base Condition, AU Base Procedure, and AU Base ServiceRequest to the <a href="https://hl7.org.au/fhir/6.0.0/generalguidance.html#representing-body-site-which-may-include-laterality">General Guidance</a> page, incorporating content previously published in AU Core (<a href="https://jira.hl7.org/browse/FHIR-52933">FHIR-52933</a>).</li> 
  <li>Added guidance on profiling approach, extension approach, terminology approach, and search parameter approach in the <a href="https://hl7.org.au/fhir/6.0.0/generalguidance.html#implementation-guide-approach">General Guidance</a> page, incorporating content previously published in AU Core (<a href="https://jira.hl7.org/browse/FHIR-52393">FHIR-52393</a>).</li> 
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-allergyintolerance.html">AU Base AllergyIntolerance</a>: 
    <ul>
      <li> AllergyIntolerance.reaction.manifestation binding to Adverse Reaction Clinical Manifestation (preferred) (<a href="https://jira.hl7.org/browse/FHIR-47076">FHIR-47076</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-medication.html">AU Base Medication</a>:
    <ul>     
      <li> Medication.ingredient.item[x] binding to Medication Ingredient (preferred) (<a href="https://jira.hl7.org/browse/FHIR-44781">FHIR-44781</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Applied technical correction to invariants inv-pat-1, inv-pat-2, inv-pat-3, inv-pat-4, and inv-pat-5 to ensure terminology validation applies to the correct sub-extension values when multiple extension instances are present (<a href="https://jira.hl7.org/browse/FHIR-53536">FHIR-53536</a>).</li>
      <li>Added invariant inv-pat-6 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
    <ul>
      <li>Applied technical correction to invariants inv-pra-0, inv-pra-1, inv-pra-2, inv-pra-3, and inv-pra-4 to ensure terminology validation applies to the correct sub-extension values when multiple extension instances are present (<a href="https://jira.hl7.org/browse/FHIR-53536">FHIR-53536</a>).</li>
      <li>Added invariant inv-pra-5 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a>:
    <ul>
      <li>Applied technical correction to invariants inv-relper-0, inv-relper-1, inv-relper-2, inv-relper-3, and inv-relper-4 to ensure terminology validation applies to the correct sub-extension values when multiple extension instances are present (<a href="https://jira.hl7.org/browse/FHIR-53536">FHIR-53536</a>).</li>
      <li>Added invariant inv-relper-5 to RSG.source to bind AU Recorded Sex or Gender (RSG) Source (extensible) (<a href="https://jira.hl7.org/browse/FHIR-52016">FHIR-52016</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-au-v2-0360.html">DegreeLicenseCertificate AU</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-au-v2-0203.html">IdentifierType AU</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-medication-type.html">Medication Type</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-medicine-item-change.html">Medicine Item Change</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-au-v2-0443.html">providerRole AU</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-resource-tag.html">Resource Tag</a>: 
    <ul>
      <li>Added OID identifier to code system (<a href="https://jira.hl7.org/browse/FHIR-53836">FHIR-53836</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-service-provision-conditions.html">Service Provision Conditions Australian Concepts</a>: 
    <ul>
      <li>Applied technical correction to set versionNeeded to false in code system, as concept permanence applies (<a href="https://jira.hl7.org/browse/FHIR-53818">FHIR-53818</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0/CodeSystem-task-business-status.html">Task Business Status</a>: 
    <ul>
      <li>Updated codes, displays and definitions in code system to make explicit whether a status applies to the task or the request (<a href="https://jira.hl7.org/browse/FHIR-51893">FHIR-51893</a>, <a href="https://jira.hl7.org/browse/FHIR-51894">FHIR-51894</a>).</li>
      <li>Added OID identifier to code system (<a href="https://jira.hl7.org/browse/FHIR-53836">FHIR-53836</a>).</li>
    </ul>
  </li>
</ul>

### Release 6.0.0-ballot
- Publication date: 2025-07-29
- Publication status: Ballot for Working Standard
- Based on FHIR version: 4.0.1
 
This change log documents the significant updates and resolutions implemented from version [5.0.0](https://hl7.org.au/fhir/5.0.0/index.html) to [6.0.0-ballot](https://hl7.org.au/fhir/6.0.0-ballot/index.html). The changes in this update are for ballot.

#### Breaking Changes
This version introduces the following non-compatible changes.
<ul>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-healthcareservice.html">AU Base HealthcareService</a>:
    <ul>
      <li>Added HealthcareService.communication binding to Common Languages in Australia (extensible) (<a href="https://jira.hl7.org/browse/FHIR-46322">FHIR-46322</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/ValueSet-au-v2-0360-extended.html">hl7VS-degreeLicenseCertificate - AU Extended</a>:
    <ul>
       <li>Removed codes (AUAHPRAProfession, AUAHPRARegistration) from value set as these concepts are deprecated (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>).</li>
    </ul>
  </li>
 </ul>

#### Not Included
The [HL7 AU FHIR Artefact Release Publishing Policy](https://hl7.org.au/fhir/6.0.0-ballot/generalguidance.html#hl7-au-fhir-artefact-release-publishing-policy) is applied in this release. This includes the editorial removal of artefacts at AFMM DRAFT 0 maturity level in official publications. These artefacts may be published in future versions of AU Base and implementers are recommended to refer to the [current build of AU Base](https://build.fhir.org/ig/hl7au/au-fhir-base/) where these artefacts may be available if retained in the specification.
  <ul>
      <li>Ethnicity extension</li>
  </ul>

#### Changes in this version
<ul>
  <li>New profiles:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-coverage.html">AU Base Coverage</a> (<a href="https://github.com/hl7au/au-fhir-base/issues/795">au-fhir-base #795</a>, <a href="https://jira.hl7.org/browse/FHIR-51457">FHIR-51457</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-servicerequest.html">AU Base ServiceRequest</a> (<a href="https://jira.hl7.org/browse/FHIR-46714">FHIR-46714</a>, <a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-pi.html">AU Patient Internal Identifier</a> (<a href="https://jira.hl7.org/browse/FHIR-48671">FHIR-48671</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-timezone-usage.html">Australian Time Zone Usage</a> (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>)</li>
    </ul>
  </li>
  <li>New extensions:
    <ul>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-medication-strength.html">Medication Strength</a> (<a href="https://github.com/hl7au/au-fhir-base/issues/41">au-fhir-base #41</a>, <a href="https://jira.hl7.org/browse/FHIR-50945">FHIR-50945</a>)</li>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-vaccine-serial-number.html">Vaccine Vial Serial Number</a> (<a href="https://github.com/hl7au/au-fhir-base/issues/712">au-fhir-base #712</a>)</li>
    </ul>
  </li>
    <li>New code systems:
      <ul>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-communicationrequest-reason.html">Communication Request Reason</a> (<a href="https://jira.hl7.org/browse/FHIR-51348">FHIR-51348</a>)</li>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-resource-tag.html">Resource Tag</a> (<a href="https://jira.hl7.org/browse/FHIR-51349">FHIR-51349</a>)</li>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-task-business-status.html">Task Business Status</a> (<a href="https://jira.hl7.org/browse/FHIR-51350">FHIR-51350</a>)</li>
      </ul>
    </li>
  <li>New value sets:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/ValueSet-au-coverage-type-extended.html">Coverage Type and Self-Pay Codes - AU Extended</a> (<a href="https://jira.hl7.org/browse/FHIR-51457">FHIR-51457</a>)</li>
    </ul>
  </li>
  <li>New search parameters:
    <ul>
        <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/SearchParameter-servicerequest-supporting-info.html">ServiceRequestSupportingInfo</a> (<a href="https://jira.hl7.org/browse/FHIR-51437">FHIR-51437</a>)</li>
    </ul>
  </li>
  <li>Deprecated extensions:
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-ahpraprofession-details.html">Ahpra Profession Details</a> (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-ahpraregistration-details.html">Ahpra Registration Details</a> (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-associated-healthcareservice.html">Associated Healthcare Service</a> (<a href="https://jira.hl7.org/browse/FHIR-50538">FHIR-50538</a>)</li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-timezone.html">Australian Time Zone </a> (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>)</li>
    </ul>
  </li>
  <li>Added general guidance on the use of SNOMED CT (<a href="https://jira.hl7.org/browse/FHIR-48307">FHIR-48307</a>).</li>
  <li>Added general guidance on representing communication preferences for a patient or related person (<a href="https://jira.hl7.org/browse/FHIR-50961">FHIR-50961</a>).</li>
  <li>Added sex and gender guidance on Sex Parameter for Clinical Use to the Sex and Gender page (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
  <li>Changes to implement AU FHIR artefact policy to retain FHIR resource spelling in profile name and title (<a href="https://jira.hl7.org/browse/FHIR-46685">FHIR-46685</a>):
    <ul>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-allergyintolerance.html">AU Base AllergyIntolerance</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-bodystructure.html">AU Base BodyStructure</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-diagnosticreport.html">AU Base DiagnosticReport</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-healthcareservice.html">AU Base HealthcareService</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-immunization.html">AU Base Immunization</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medicationadministration.html">AU Base MedicationAdministration</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medicationdispense.html">AU Base MedicationDispense</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medicationrequest.html">AU Base MedicationRequest</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medicationstatement.html">AU Base MedicationStatement</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-organization.html">AU Base Organization</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-practitionerrole.html">AU Base PractitionerRole</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a></li>
      <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-servicerequest.html">AU Base ServiceRequest</a></li>
    </ul>
  </li>  
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-imagingresult.html">AU Base Diagnostic Imaging Result</a>:
    <ul>
      <li> Observation.effective[x] type to remove type constraint (<a href="https://jira.hl7.org/browse/FHIR-49189">FHIR-49189</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-imagingreport.html">AU Base Diagnostic Imaging Report</a>: 
    <ul>
      <li>DiagnosticReport.extension  to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-diagnosticreport.html">AU Base DiagnosticReport</a>: 
    <ul>
      <li>DiagnosticReport.extension  to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-encounter.html">AU Base Encounter</a>:
    <ul>
      <li> Encounter.reasonCode binding to Reason for Encounter (preferred)  (<a href="https://jira.hl7.org/browse/FHIR-50996">FHIR-50996</a>).</li>
      <li>Removed deprecated extension Associated Healthcare Service and added guidance on pre-adoption of FHIR R5 Encounter.participant.actor element  (<a href="https://jira.hl7.org/browse/FHIR-50538">FHIR-50538</a>).</li>
    </ul>
  </li>  
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-healthcareservice.html">AU Base HealthcareService</a>:
    <ul>
      <li> HealthcareService.availableTime.availableStartTime to replace Australian Time Zone extension with the international Timezone Code extension (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>).</li>
      <li> HealthcareService.availableTime.availableEndTime to replace Australian Time Zone extension with the international Timezone Code extension (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>).</li>
      <li>Added HealthcareService.communication binding to Common Languages in Australia (extensible) (<a href="https://jira.hl7.org/browse/FHIR-46322">FHIR-46322</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-immunization.html">AU Base Immunization</a>:
    <ul>
      <li>Immunization.extension changed to add Vaccine Vial Serial Number  (<a href="https://jira.hl7.org/browse/FHIR-46317">FHIR-46317</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medication.html">AU Base Medication</a>:
    <ul>
      <li>Updated guidance on use of medication strength representations using the Medication Strength extension and pre-adoption of the FHIR R5 Medication.ingredient.strength[x] element (<a href="https://jira.hl7.org/browse/FHIR-50945">FHIR-50945</a>).</li>
    </ul>
  </li>
    <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-medicationrequest.html">AU Base MedicationRequest</a>:
    <ul>
      <li>MedicationRequest.extension changed to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>
 <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-pathologyresult.html">AU Base Pathology Result</a>:
    <ul>
      <li>Changed Observation.effective[x] type to remove type constraint (<a href="https://jira.hl7.org/browse/FHIR-49189">FHIR-49189</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-pathologyreport.html">AU Base Pathology Report</a>: 
    <ul>
      <li>DiagnosticReport.extension changed to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Added AU Patient Internal Identifier as an option for Patient.identifier (<a href="https://jira.hl7.org/browse/FHIR-48671">FHIR-48671</a>).</li>
      <li>Patient.extension changed to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-practitionerrole.html">AU Base PractitionerRole</a>:
    <ul>
      <li>Changed PractitionerRole.availableTime.availableStartTime to replace Australian Time Zone extension with the international Timezone Code extension (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>).</li>
      <li>Changed PractitionerRole.availableTime.availableEndTime to replace Australian Time Zone extension with the international Timezone Code extension (<a href="https://jira.hl7.org/browse/FHIR-46319">FHIR-46319</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/StructureDefinition-au-procedure.html">AU Base Procedure</a>:
    <ul>
      <li>Procedure.extension changed to add Patient Sex Parameter For Clinical Use (<a href="https://jira.hl7.org/browse/FHIR-51408">FHIR-51408</a>).</li>
    </ul>
  </li>   
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-au-v2-0360.html">DegreeLicenseCertificate AU</a>:
    <ul>
      <li>Deprecated codes (AUAHPRAProfession, AUAHPRARegistration) from code system (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>).</li>
      <li>Added code AHPRA (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>).</li>
    </ul>
  </li>
    <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/ValueSet-au-v2-0360-extended.html">hl7VS-degreeLicenseCertificate - AU Extended</a>:
    <ul>
       <li>Removed codes (AUAHPRAProfession, AUAHPRARegistration) from value set as these concepts are deprecated (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>).</li>
       <li>Added code AHPRA (<a href="https://jira.hl7.org/browse/FHIR-49121">FHIR-49121</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/6.0.0-ballot/CodeSystem-pbs-item-external.html">PBS Item Codes</a>:
    <ul>
        <li>Removed OID identifier from code system (<a href="https://jira.hl7.org/browse/FHIR-49933">FHIR-49933</a>).</li>
    </ul>    
  </li>
</ul>

### Release 5.0.0
- Publication date: 2025-01-16
- Publication status: Working Standard (Trial Use)
- Based on FHIR version: 4.0.1

To help implementers, only the more significant changes are listed here.

#### Breaking Changes
This release includes breaking changes to the following artefacts. Implementers are advised to consider the changes described in these artefacts when in use.
<ul>
  <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-medicarecardnumber.html">AU Medicare Card Number</a>:
    <ul>
      <li>Added minimum length constraint of 10 characters to Identifier.value in <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-medicarecardnumber.html">AU Medicare Card Number</a> (<a href="https://jira.hl7.org/browse/FHIR-46619">FHIR-46619</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-encounter.html">AU Base Encounter</a>:
    <ul>
       <li>Removed codes (PHONE, VIDEO, EMAIL and SMS) from <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html" >ActEncounterCode - AU Extended</a> value set (<a href="https://jira.hl7.org/browse/FHIR-47120">FHIR-47120</a>) as these concepts are subsumed by the VR concept and cannot be used to populate the <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-encounter.html">AU Base Encounter</a> Encounter.class element in FHIR R4.</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html">ActEncounterCode - AU Extended</a>:
    <ul>
       <li>Removed codes (PHONE, VIDEO, EMAIL and SMS) from <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html" >ActEncounterCode - AU Extended</a> value set as these concepts are subsumed by the VR concept (<a href="https://jira.hl7.org/browse/FHIR-47120">FHIR-47120</a>).</li>
    </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticresult.html">AU Base Diagnostic Result</a>:
      <ul>
        <li>Added invariant inv-obs-1 to preadopt R5 behaviour to ensure the BodyStructure Reference extension is present only when Observation.bodySite is not present (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
      </ul>
  </li>
  <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-imagingresult.html">AU Base Diagnostic Imaging Result</a>:
      <ul>
        <li>Added invariant inv-obs-1 to preadopt R5 behaviour to ensure the BodyStructure Reference extension is present only when Observation.bodySite is not present (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
      </ul>
  </li>
</ul>

#### Not Included
The [HL7 AU FHIR Artefact Release Publishing Policy](generalguidance.html#hl7-au-fhir-artefact-release-publishing-policy) is applied in this release. This includes the editorial removal of artefacts at AFMM <b>DRAFT 0</b> maturity level in official publications. These artefacts may be published in future versions of AU Base and implementers are recommended to refer to the [current build of AU Base](http://build.fhir.org/ig/hl7au/au-fhir-base) where these artefacts may be available if retained in the specification.
  <ul>
      <li>AU Base Service Request</li>
      <li>AU Base Coverage</li>
      <li>AU Health Program Participation Summary</li>
      <li>Vaccine Vial Serial Number extension</li>
      <li>Medication Strength extension</li>
      <li>Ethnicity extension</li>
      <li>Observation Category Codes - AU Extended value set</li>
      <li>Observation Category Codes AU code system</li>
  </ul>

#### Changes in this version
To help implementers, only the more significant changes are listed here.

<ul>
  <li>Deprecated profiles:
   <ul>
    <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticrequest.html">AU Base Diagnostic Request</a> (<a href="https://jira.hl7.org/browse/FHIR-46714">FHIR-46714</a>)</li>
    </ul>
  </li>
  <li>Deprecated extensions:
    <ul>
      <li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-encounter-description.html">Encounter Description</a> extension (<a href="https://jira.hl7.org/browse/FHIR-47121">FHIR-47121</a>)</li>
    </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticreport.html" >AU Base Diagnostic Report</a>: 
    <ul>
      <li>Removed DiagnosticReport.category.coding:anatomicRegionOfInterest slice (<a href="https://jira.hl7.org/browse/FHIR-46933">FHIR-46933</a>).</li>
    </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-imagingreport.html" >AU Base Diagnostic Imaging Report</a>:
    <ul>
      <li>Changed base definition from <a href="https://hl7.org/fhir/R4/diagnosticreport.html">DiagnosticReport</a> to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticreport.html" >AU Base Diagnostic Report</a> (<a href="https://jira.hl7.org/browse/FHIR-46898">FHIR-46898</a>).</li>
    </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-pathologyreport.html" >AU Base Pathology Report</a>:
    <ul>
      <li>Changed base definition from <a href="https://hl7.org/fhir/R4/diagnosticreport.html">DiagnosticReport</a> to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticreport.html" >AU Base Diagnostic Report</a> (<a href="https://jira.hl7.org/browse/FHIR-46898">FHIR-46898</a>).</li>
    </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-diagnosticresult.html">AU Base Diagnostic Result</a>:
    <ul>
      <li>Changed the BodyStructure Reference extension slice name from bodySite to bodyStructure (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
      <li>Changed Observation.effective[x] type to remove type constraint (<a href="https://jira.hl7.org/browse/FHIR-48632">FHIR-48632</a>).</li>
      <li>Added invariant inv-obs-1 to preadopt R5 behaviour to ensure the BodyStructure Reference extension is present only when Observation.bodySite is not present (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
  </ul>
</li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-encounter.html">AU Base Encounter</a>:
  <ul>
      <li>Removed deprecated Encounter Description extension (<a href="https://jira.hl7.org/browse/FHIR-47121">FHIR-47121</a>).</li>
      <li>Removed codes (PHONE, VIDEO, EMAIL and SMS) from <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html" >ActEncounterCode - AU Extended</a> value set (<a href="https://jira.hl7.org/browse/FHIR-47120">FHIR-47120</a>) as these concepts are subsumed by the VR concept and cannot be used to populate the <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-encounter.html">AU Base Encounter</a> Encounter.class element in FHIR R4.</li>
  </ul>
</li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
  <ul>
    <li>Removed invariants inv-pra-0 (related to the Ahpra Profession Details extension) and inv-pra-1 (related to the Ahpra Registration Details extension), relaxing constraint on their use, and remaining invariants were renumbered (<a href="https://jira.hl7.org/browse/FHIR-46718">FHIR-46718</a>).</li>
    <li>Removed the explicit inclusion of the Ahpra Profession Details and Ahpra Registration Details extension from Practitioner.qualification(<a href="https://jira.hl7.org/browse/FHIR-46718">FHIR-46718</a>).</li>
  </ul>
</li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-imagingresult.html">AU Base Diagnostic Imaging Result</a>:
  <ul>
    <li>Moved the BodyStructure Reference extension to the Observation element instead of Observation.bodySite (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
    <li>Added invariant inv-obs-1 to preadopt R5 behaviour to ensure the BodyStructure Reference extension is present only when Observation.bodySite is not present (<a href="https://jira.hl7.org/browse/FHIR-47117">FHIR-47117</a>).</li>
  </ul>
</li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-localorderidentifier.html">AU Local Order Identifier</a>:
  <ul>
    <li>Removed cardinality constraint on Identifier.assigner from 1..1 to 0..1 (<a href="https://jira.hl7.org/browse/FHIR-47188">FHIR-47188</a>).</li>
  </ul>
</li>
<li><a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-medicarecardnumber.html">AU Medicare Card Number</a>:
    <ul>
      <li>Added minimum length constraint of 10 characters to Identifier.value in <a href="https://hl7.org.au/fhir/5.0.0/StructureDefinition-au-medicarecardnumber.html">AU Medicare Card Number</a> (<a href="https://jira.hl7.org/browse/FHIR-46619">FHIR-46619</a>).</li>
    </ul>
  </li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-rsg-type.html">AU Recorded Sex or Gender Type</a>:
  <ul>
   <li>Added Biological Sex at Birth SNOMED CT code (1515311000168102) to value set (<a href="https://jira.hl7.org/browse/FHIR-46544">FHIR-46544</a>).</li>
  </ul>
</li>
<li>Changes to <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html" >ActEncounterCode - AU Extended</a>:
    <ul>
       <li>Removed codes (PHONE, VIDEO, EMAIL and SMS) from <a href="https://hl7.org.au/fhir/5.0.0/ValueSet-au-v3-ActEncounterCode-extended.html" >ActEncounterCode - AU Extended</a> value set as these concepts are subsumed by the VR concept (<a href="https://jira.hl7.org/browse/FHIR-47120">FHIR-47120</a>).</li>
    </ul>
  </li>
<li>Changes to all AU Base code systems and value sets:
  <ul>
    <li>Updated AU Base code system resources to remove conformance to HL7 International <a href="http://hl7.org/fhir/StructureDefinition/shareablecodesystem">ShareableCodeSystem</a> and instead claim conformance to <a href="https://healthterminologies.gov.au/fhir/StructureDefinition/complete-code-system-4"> NCTS Complete CodeSystem</a> (<a href="https://jira.hl7.org/browse/FHIR-47148">FHIR-47148</a>).</li>
    <li>Updated AU Base value set resources to remove conformance to HL7 International <a href="http://hl7.org/fhir/StructureDefinition/shareablevalueset">ShareableValueSet</a> and instead claim conformance to <a href="https://healthterminologies.gov.au/fhir/StructureDefinition/composed-value-set-4"> NCTS Composed ValueSet</a> (<a href="https://jira.hl7.org/browse/FHIR-47149">FHIR-47149</a>).</li>   
  </ul>
</li>
</ul>

### Release 4.2.2-ballot
- Publication date: 2024-08-04
- Publication status: Ballot
- Based on FHIR version: 4.0.1

The changes in this update are for ballot.

To help implementers, only the more significant changes are listed here.

#### Changes in this version
<ul>
  <li>New profiles:
  <ul>
   <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-coverage.html">AU Base Coverage</a> (Draft supporting AU eRequesting FHIR IG)</li>
  </ul>
  </li>
  <li>New extensions:
  <ul>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-veteran-status.html">Australian Veteran Status</a> (<a href="https://github.com/hl7au/au-fhir-base/issues/790">au-fhir-base #790</a>)</li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-name-context.html">Name Context</a> (<a href="https://jira.hl7.org/browse/FHIR-45980">FHIR-45980</a>)</li>
  </ul>
  </li>
  <li>New value sets:
  <ul>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/ValueSet-au-jurisdiction-extended.html">Jurisdiction ValueSet - AU Extended</a> (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>, <a href="https://jira.hl7.org/browse/FHIR-46351">FHIR-46351</a>)</li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/ValueSet-rsg-source-document-type.html">AU Recorded Sex or Gender (RSG) Source Document Type</a> (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/ValueSet-rsg-type.html">AU Recorded Sex or Gender Type</a> (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/ValueSet-name-context.html">Name Context</a> (<a href="https://jira.hl7.org/browse/FHIR-45980">FHIR-45980</a>)</li>
  </ul>
  </li>
  <li>New code systems:
  <ul>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/CodeSystem-rsg-source-document-type.html">AU Recorded Sex or Gender Source Document Type</a> (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
   <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/CodeSystem-rsg-type.html">AU Recorded Sex or Gender Type</a> (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>, <a href="https://jira.hl7.org/browse/FHIR-46428">FHIR-46428</a>)</li>
   <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/CodeSystem-name-context.html">Name Context</a> (<a href="https://jira.hl7.org/browse/FHIR-45980">FHIR-45980</a>)</li>
  </ul>
  </li>
  <li>New search parameters:
  <ul>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/SearchParameter-indigenous-status.html">AustralianIndigenousStatus</a></li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/SearchParameter-encounter-discharge-disposition.html">EncounterDischargeDisposition</a></li>
  <li><a href="https://hl7.org.au/fhir/4.2.2-ballot/SearchParameter-gender-identity.html">GenderIdentity</a> (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>)</li>
  </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-patient.html">AU Base Patient</a>:
    <ul>
      <li>Patient.extension changed to:
          <ul>
            <li>add Individual Pronouns (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>)</li>
            <li>add Person Recorded Sex Or Gender (RSG) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
            <li>add Australian Veteran Status (<a href="https://github.com/hl7au/au-fhir-base/issues/790">au-fhir-base #790</a>)</li>
            <li>remove genderIdentity extension and replace it with the Individual Gender Identity extension (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>)</li>
          </ul>
      </li>    
      <li>Added invariant inv-pat-1 to apply Gender Identity Response value set (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>)</li>
      <li>Added invariant inv-pat-2 to apply Australian Pronouns value set (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>)</li>
      <li>Added invariant inv-pat-3 to RSG.type to bind AU Recorded Sex or Gender Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-pat-4 to RSG.sourceDocument.type to bind AU Recorded Sex or Gender (RSG) Source Document Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-pat-5 to RSG.sourceDocument.jurisdiction to bind Jurisdiction ValueSet - AU Extended (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
    </ul> 
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-relatedperson.html">AU Base RelatedPerson</a>:
    <ul>
      <li>RelatedPerson.extension changed to:
        <ul>
          <li>add Individual Gender Identity (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>)</li>
          <li>add Individual Pronouns (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>)</li>
          <li>add Person Recorded Sex Or Gender (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
        </ul>
      </li>
      <li>Added invariant inv-relper-0 to apply Gender Identity Response value set (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>).</li>
      <li>Added invariant inv-relper-1 to apply Australian Pronouns value set (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>).</li>
      <li>Added invariant inv-relper-2 to RSG.type to bind AU Recorded Sex or Gender Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-relper-3 to RSG.sourceDocument.type to bind AU Recorded Sex or Gender (RSG) Source Document Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-relper-4 to RSG.sourceDocument.jurisdiction to bind Jurisdiction ValueSet - AU Extended (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
    </ul>
  </li>
  <li>Changes to <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-practitioner.html">AU Base Practitioner</a>:
    <ul>
      <li>Practitioner.extension changed to:
        <ul>
          <li>add Individual Gender Identity (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>)</li>
          <li>add Individual Pronouns (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>)</li>
          <li>add Person Recorded Sex Or Gender (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>)</li>
        </ul>
      </li>
      <li>Added invariant inv-pra-2 to apply Gender Identity Response value set (<a href="https://jira.hl7.org/browse/FHIR-43718">FHIR-43718</a>).</li>
      <li>Added invariant inv-pra-3 to apply Australian Pronouns value set (<a href="https://jira.hl7.org/browse/FHIR-43719">FHIR-43719</a>).</li>
      <li>Added invariant inv-pra-4 to RSG.type to bind AU Recorded Sex or Gender Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-pra-5 to RSG.sourceDocument.type to bind AU Recorded Sex or Gender (RSG) Source Document Type (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
      <li>Added invariant inv-pra-6 to RSG.sourceDocument.type to bind Jurisdiction ValueSet - AU Extended (extensible) (<a href="https://jira.hl7.org/browse/FHIR-43834">FHIR-43834</a>).</li>
    </ul>
  </li>
  <li>Changed context of extension <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-indigenous-status.html">Australian Indigenous Status</a> to add Person and RelatedPerson (<a href="https://github.com/hl7au/au-fhir-base/issues/794">au-fhir-base #794</a>).</li>
  <li>Changed Observation.code to add Additional Bindings for component value sets in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-pathologyresult.html">AU Base Pathology Result</a> (<a href="https://jira.hl7.org/browse/FHIR-46080">FHIR-46080</a>).</li>
  <li>Changed Medication.code to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-medication.html">AU Base Medication</a> (<a href="https://jira.hl7.org/browse/FHIR-44823">FHIR-44823</a>).</li>
  <li>Changed MedicationAdministration.medicationCodeableConcept to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-medicationadministration.html">AU Base Medication Administration</a> (<a href="https://jira.hl7.org/browse/FHIR-44823">FHIR-44823</a>).</li>
  <li>Changed MedicationDispense.medicationCodeableConcept to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-medicationdispense.html">AU Base Medication Dispense</a> (<a href="https://jira.hl7.org/browse/FHIR-44823">FHIR-44823</a>).</li>
  <li>Changed MedicationRequest.medicationCodeableConcept to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-medicationrequest.html">AU Base Medication Request</a> (<a href="https://jira.hl7.org/browse/FHIR-44823">FHIR-44823</a>).</li>
  <li>Changed MedicationStatement.medicationCodeableConcept to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-medicationstatement.html">AU Base Medication Statement</a> (<a href="https://jira.hl7.org/browse/FHIR-44823">FHIR-44823</a>).</li>
  <li>Changed Immunization.code to replace slices with Additional Bindings as 'preferred' in <a href="https://hl7.org.au/fhir/4.2.2-ballot/StructureDefinition-au-immunization.html">AU Base Immunisation</a> (<a href="https://jira.hl7.org/browse/FHIR-44821">FHIR-44821</a>).</li>
  <li>Added a guidance page on AU Base relationship with other HL7 AU FHIR implementation guides (<a href="https://jira.hl7.org/browse/FHIR-43843">FHIR-43843</a>).</li>
  <li>Added a guidance page on sex, gender, and related concepts to AU Base to provide guidance on Name to Use, Gender Identity, Pronouns, Recorded Sex or Gender, and Sex Assigned at Birth (<a href="https://jira.hl7.org/browse/FHIR-46415">FHIR-46415</a>, <a href="https://jira.hl7.org/browse/FHIR-46429">FHIR-46429</a>, <a href="https://jira.hl7.org/browse/FHIR-46430">FHIR-46430</a>, <a href="https://jira.hl7.org/browse/FHIR-46428">FHIR-46428</a>, <a href="https://jira.hl7.org/browse/FHIR-47160">FHIR-47160</a>).</li>
</ul>

### Release 4.1.0
- Publication date: 2023-02-22
- Publication status: Trial Use
- Based on FHIR version: 4.0.1

To help implementers, only the more significant changes are listed here.

#### Changes in this version
<ul>
<li>Changed HL7 AU implementation guide publication structure and format to better align to current HL7 practices.</li>
<li>New profiles:
<ul>
<li><a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-healthprogramparticipation.html">AU Health Program Participation Summary</a></li>
</ul>
</li>
<li>New extensions:
<ul>
<li><a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-result-copies-to.html">Result copies to</a> (<a href="https://github.com/hl7au/au-fhir-base/issues/670">au-fhir-base #670</a>)</li>
</ul>
</li>
<li>New value sets:
<ul>
<li><a href="https://hl7.org.au/fhir/4.1.0/ValueSet-au-observation-category-extended.html">Observation Category Codes - AU Extended</a></li>
</ul>
</li>
<li>New code systems:
<ul>
<li><a href="https://hl7.org.au/fhir/4.1.0/CodeSystem-au-observation-category.html">Observation Category Codes AU</a></li>
</ul>
</li>
<li>Removed profiles (migrated to AU Core):
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
    <li>AU Biological Sex Assigned at Birth</li>
    <li>AU Blood Pressure</li>
    <li>AU Body Height</li>
    <li>AU Body Mass Index</li>
    <li>AU Body Temperature</li>
    <li>AU Body Weight</li>
    <li>AU Estimated Date of Delivery</li>
    <li>AU Gestational Age</li>
    <li>AU Gravidity</li>
    <li>AU Head Circumference</li>
    <li>AU Heart Rate</li>
    <li>AU Last Menstrual Period</li>
    <li>AU Oxygen Saturation</li>
    <li>AU Parity</li>
    <li>AU Respiration Rate</li>
    <li>AU Smoking Status</li>
    <li>AU Vital Signs Panel</li>
</ul>
</li>
<li>Changed Patient.extension in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-patient.html">AU Base Patient:</a> to add genderIdentity and change the binding to <a href="https://healthterminologies.gov.au/fhir/ValueSet/gender-identity-response-1">Gender Identity Response</a> (extensible) (<a href="https://github.com/hl7au/au-fhir-base/issues/599">au-fhir-base #599</a>, <a href="https://jira.hl7australia.com/browse/FHIRIG-186">FHIRIG #186</a>).</li>
<li>Changed Encounter.type binding in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-encounter.html">AU Base Encounter</a> to Encounter Type (preferred) (<a href="https://github.com/hl7au/au-fhir-base/issues/382">au-fhir-base #382</a>, <a href="https://jira.hl7australia.com/browse/FHIRIG-191">FHIRIG #191</a>).</li>
<li>Changed Encounter.serviceType binding in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-encounter.html">AU Base Encounter</a> to Service Type (preferred)(<a href="https://github.com/hl7au/au-fhir-base/issues/684">au-fhir-base #684</a>, <a href="https://jira.hl7australia.com/browse/FHIRIG-191">FHIRIG #191</a>).</li>
<li>Technical correction of DiagnosticReport.code binding strength in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-diagnosticreport.html">AU Base Diagnostic Report</a> to preferred (<a href="https://jira.hl7australia.com/browse/FHIRIG-233">FHIRIG #233</a>).</li>
<li>Changed Immunization.statusReason binding in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-immunization.html">AU Base Immunisation</a> to Reason Vaccine Not Administered v3 (<a href="https://github.com/hl7au/au-fhir-base/issues/745">au-fhir-base #745</a>).</li>
<li>Changed Immunization.site.coding cardinality in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-immunization.html">AU Base Immunisation</a> to remove cardinality restriction (<a href="https://jira.hl7australia.com/browse/FHIRIG-242">FHIRIG #242</a>).</li>
<li>Changed Immunization.route.coding cardinality in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-immunization.html">AU Base Immunisation</a> to remove cardinality restriction (<a href="https://jira.hl7australia.com/browse/FHIRIG-242">FHIRIG #242</a>).</li>
<li>Changed Observation.category slicing in <a href="https://hl7.org.au/fhir/4.1.0/StructureDefinition-au-pathologyresult.html">AU Base Pathology Result</a> to move the preferred binding to a slice for Specific discipline of pathology (<a href="https://github.com/hl7au/au-fhir-base/issues/744">au-fhir-base #744</a>).</li>
<li>Changed <a href="https://hl7.org.au/fhir/4.1.0/CodeSystem-au-location-physical-type.html">Location Type (Physical) AU</a> to deprecate concept 'vi'.</li>
</ul>


### Release 4.0.0
- Publication date: 2022-05-30
- Publication status: Trial Use
- Based on FHIR version: 4.0.1

To help implementers, only the more significant changes are listed here.

**Changes in this version**
<ul>
<li>Changed the canonical URL to http://terminology.hl7.org.au and applied new OIDs to HL7 AU CodeSystems and ValueSets.</li>
<li>Technical correction to extensions to remove slicing (refactoring).</li>
<li>Changed identifier slices to Identifier profiles in resource profiles.</li>
<li>New extensions: 
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Address Identifier</li>
<li>AHPRA Profession Details</li>
<li>AHPRA Registration Details</li>
<li>Contact Purpose</li>
<li>Date of Arrival in Australia</li>
<li>Ethnicity</li>
<li>IHI Verified Date</li>
<li>Vaccine Vial Serial Number</li>
<li>Medication Strength</li>
<li>Australian Time Zone</li>
</ul>
</li> 
<li>New profiles:
<ul>
  <li>New resource profiles:
  <ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
  <li>AU Diagnostic Imaging Report</li>
  <li>AU Diagnostic Imaging Result</li>
  <li>AU Diagnostic Request</li>
  <li>AU Pathology Report</li>
  <li>AU Pathology Result</li>
  <li>AU Base Procedure</li>
  <li>AU Biological Sex Assigned at Birth</li>
  <li>AU Blood Pressure</li>
  <li>AU Body Mass Index</li>
  <li>AU Body Temperature</li>
  <li>AU Heart Rate</li>
  <li>AU Oxygen Saturation</li>
  <li>AU Respiration Rate</li>
  <li>AU Vital Signs Panel</li>
  <li>AU Smoking Status</li>
  <li>AU Estimated Date of Delivery</li>
  <li>AU Gestational Age</li>
  <li>AU Gravidity</li>
  <li>AU Last Menstrual Period</li>
  <li>AU Parity</li>
  </ul>
  </li>
  <li>Identifier type profiles: 
  <ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
  <li>AU Accession Number</li>
  <li>AU Australian Business Number</li>
  <li>AU Australian Company Number</li>
  <li>AU Australian Registered Body Number</li>
  <li>AU AHPRA Registration Number</li>
  <li>AU Care Agency Employee Identifier</li>
  <li>AU Commonwealth Seniors Health Card Number</li>
  <li>AU CSP Registration Number</li>
  <li>AU Delivery Point Identifier</li>
  <li>AU DVA Number</li>
  <li>AU Employee Number</li>
  <li>AU ETP Prescription Identifier</li>
  <li>AU G-NAF Identifier</li>
  <li>AU Health Care Card Number</li>
  <li>AU HPI-I</li>
  <li>AU HPI-O</li>
  <li>AU IHI</li>
  <li>AU Insurance Member Number</li>
  <li>AU Local Dispense Identifier</li>
  <li>AU Local Order Identifier</li>
  <li>AU Local Prescription Identifier</li>
  <li>AU Local Report Identifier</li>
  <li>AU Location Specific Practice Number</li>
  <li>AU Medical Record Number</li>
  <li>AU Medicare Card Number</li>
  <li>AU Medicare Provider Number</li>
  <li>AU NATA Accreditation Number</li>
  <li>AU NATA Site Number</li>
  <li>AU National Provider Identifier At Organisation</li>
  <li>AU PAI-D Identifier</li>
  <li>AU PAI-O Identifier</li>
  <li>AU PBS Prescriber Number</li>
  <li>AU Pensioner Concession Card Number</li>
  <li>AU Pharmacy Approval Number</li>
  </ul>
  </li>
  </ul>
</li>
<li>New code systems:
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Contact Purpose</li>
<li>ActCode AU</li>
<li>DegreeLicenseCertificate AU</li>
<li>Location Type (Physical) AU</li>
<li>Location Type AU</li>
</ul>
</li>
<li>New value sets:
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Contact Purpose</li>
<li>ActEncounterCode - AU Extended</li>
<li>hl7VS-degreeLicenseCertificate - AU Extended</li>
<li>DVA Entitlement</li>
<li>Accession Number Type</li>
<li>Order Identifier Type</li>
<li>Location Type (Physical) - AU Extended</li>
<li>ServiceDeliveryLocationRoleType - AU Extended</li>
</ul>
</li>
<li>Removed profiles:
<ul>
<li>AU Base Device</li>
<li>AU Base Immunisation Recommendation</li>
<li>AU PBS Sponsor</li>
<li>AU Base Observation Age</li>
</ul>
</li>
<li>Removed value sets:
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Healthcare Service Types SNOMED)</li>
<li>Healthcare Service Roles (SNOMED)</li>
<li>AMT Trade Product</li>
<li>AMT Trade Product Pack</li>
<li>AMT Containered Trade Product Pack</li>
<li>AMT Medicinal Product Unit of Use</li>
<li>AMT Trade Product Unit of Use</li>
<li>AMT Medicinal Product Pack</li>
</ul>
</li>
<li>Changed definition of IHI (AU IHI) to add extension IHI Verified Date.</li>
<li>Changed definition of DVA number (AU DVA Number) to convert invariants to a required binding on Identifier.type of DVA Entitlement (refactoring).</li>
<li>Changed IdentifierTypeAU, added codes "CAEI", "CSPRN", "DVAU", "LRI", "LSPN", "NATAA", "NATAS", "RACSI", "PAN", "GNAF", and "DPID".</li>
<li>Changed RelatedPerson.communication.language binding in AU Base Related Person to Common Languages in Australia (extensible).</li>
<li>Changed Encounter.class binding in AU Base Encounter to ActEncounterCode - AU Extended (extensible).</li>
<li>Changed Location.type binding in AU Base Location to ServiceDeliveryLocationRoleType - AU Extended (extensible).</li>
<li>Changed Location.physicalType in AU Base Location to Location Type (Physical) - AU Extended (preferred).</li>
<li>Changed Location.identifier type in AU Base Location to add AU Location Specific Practice Number.</li>
<li>Changed HealthcareService.identifier type in AU Base Healthcare Service to add AU Residential Aged Care Service Identifier.</li>
<li>Changed HealthcareService.type binding in AU Base Healthcare Service to Service Type (preferred).</li>
<li>Changed HealthcareService.specialty binding in AU Base Healthcare Service to Clinical Specialty (preferred).</li>
<li>Changed HealthcareService.availableTime.availableStartTime and HealthcareService.availableTime.availableEndTime in AU Base Healthcare Service to add the extension Australian Time Zone.</li>
<li>Changed PractitionerRole.availableTime.availableStartTime and PractitionerRole.availableTime.availableEndTime in AU Base Practitioner Role to add the extension Australian Time Zone.</li>
<li>Changed PractitionerRole.code binding in AU Base Practitioner Role to Practitioner Role (preferred).</li>
<li>Changed PractitionerRole.specialty binding in AU Base Practitioner Role to Clinical Specialty (preferred).</li>
<li>Changed Organization.identifier type in AU Base Organization to add AU Pharmacy Approval Number.</li>
<li>Changed Organization.type binding in AU Base Organization to Healthcare Organisation Role Type (preferred).</li>
<li>Changed Organization.contact.purpose binding in AU Base Organization to Contact Purpose (extensible).</li>
<li>Changed Practitioner.identifier type in AU Base Practitioner to add AU Ahpra Registration Number.</li>
<li>Changed Practitioner.qualification.extension in AU Base Practitioner to add extensions Ahpra Profession Details and Ahpra Registration Details.</li>
<li>Changed Practitioner.qualification.identifier type in AU Base Practitioner to add AU Ahpra Registration Number.</li>
<li>Changed Practitioner.qualification.code binding in AU Base Practitioner to hl7VS-degreeLicenseCertificate - AU Extended (preferred).</li>
<li>Changed Patient.extension in AU Base Patient to add extensions Date of Arrival in Australia and interpreterRequired.</li>
<li>Changed Patient.contact.relationship binding in AU Base Patient to Contact Relationship Type (extensible).</li>
<li>Changed Address.extension in Australian Address to add the extension Address Identifier.</li>
<li>Changed Substance.substanceReference to remove type restriction to AU Base Substance.</li>
<li>Changed AllergyIntolerance.code binding in AU Base Allergy Intolerance to version 2 of Indicator of Hypersensitivity or Intolerance to Substance (preferred).</li>
<li>Changed AllergyIntolerance.reaction.exposureRoute binding in AU Base Allergy Intolerance to Route of Administration (preferred).</li>
<li>Changed Condition.bodySite binding strength in AU Base Condition to preferred.</li>
<li>Changed Observation.code in AU Body Height to add a slice for the SNOMED CT concept.</li>
<li>Changed Observation.effective[x] in AU Body Height to restrict the type to dateTime.</li>
<li>Changed Observation.valueQuantity.code binding in AU Body Height to Metric Body Length Units.</li>
<li>Changed Observation.code in AU Body Weight to add a slice for the SNOMED CT concept.</li>
<li>Changed Observation.effective[x] in AU Body Weight to restrict the type to dateTime.</li>
<li>Changed Observation.valueQuantity.code binding in AU Body Weight to Metric Body Weight Units.</li>
<li>Changed Observation.code in AU Head Circumference to add a slice for the SNOMED CT concept.</li>
<li>Changed Observation.effective[x] in AU Head Circumference to restrict the type to dateTime.</li>
<li>Changed Observation.valueQuantity.code binding in AU Head Circumference to Metric Body Length Units.</li>
<li>Changed Observation.bodySite binding in AU Head Circumference to Body Site (preferred).</li>
<li>Retitled AU Base Diagnostic Observation to AU Base Diagnostic Result.</li>
<li>Changed Observation.category cardinality in AU Base Diagnostic Result to 1..*.</li>
<li>Changed Observation.subject cardinality in AU Base Diagnostic Result to 1..1.</li>
<li>Changed Observation.specimen type in AU Base Diagnostic Result to remove AU Base Specimen.</li>
<li>Changed Observation.effective[x] cardinality in AU Base Diagnostic Result to 1..1.</li>
<li>Changed Observation.hasMember in AU Base Diagnostic Result to allow only AU Diagnostic Result, AU Diagnostic Imaging Result, or AU Pathology Result.</li>
<li>Changed Observation.code constraint in AU Assertion of No Relevant Finding from fixed value to required pattern.</li>
<li>Changed Observation.dataAbsentReason cardinality in AU Assertion of No Relevant Finding to remove cardinality constraint.</li>
<li>Changed ServiceRequest.identifier type in AU Base Diagnostic Request from Placer Identifier to AU Local Order Identifier.</li>
<li>Changed ServiceRequest.code binding in AU Base Diagnostic Request to Evaluation Procedure (example).</li>
<li>Changed ServiceRequest.performerType binding in AU Base Diagnostic Request to replace multiple terminology binding slices with a binding to Practitioner Role (preferred).</li>
<li>Changed ServiceRequest.reasonCode binding in AU Base Diagnostic Request to Reason for Request (preferred).</li>
<li>Changed ServiceRequest.bodySite binding in AU Base Diagnostic Request to Body Site (preferred).</li> 
<li>Changed DiagnosticReport.identifier type in AU Base Diagnostic Report from Filler Identifier to AU Local Report, AU Local Order Identifier, and AU Accession Number Identifier.</li>
<li>Changed DiagnosticReport.basedOn type in AU Base Diagnostic Report to add AU Diagnostic Request.</li>
<li>Changed DiagnosticReport.code binding in AU Base Diagnostic Report to Evaluation Procedure (example).</li>
<li>Changed DiagnosticReport.result type in AU Base Diagnostic Report to add AU Diagnostic Result, AU Diagnostic Imaging Result, AU Pathology Result.</li>
<li>Changed Specimen.type, Specimen.collection.method, Specimen.collection.bodySite, and Specimen.container.type terminology constraint to replace the slice with a preferred binding.</li>
<li>Changed BodyStructure.morphology binding strength in AU Base BodyStructure to preferred.</li>
<li>Changed BodyStructure.locationQualifier	 binding in AU Base BodyStructure to Body Site Relative Site Qualifier (preferred).</li>
<li>Changed Immunization.site binding in AU Base Immunisation, moved the binding from Immunization.site.coding to Immunization.site and changed the strength to preferred.</li>
<li>Changed Immunization.route binding in AU Base Immunisation, moved the binding from Immunization.route.coding to Immunization.route and changed the strength to preferred.</li>
<li>Changed Immunization.performer slicing in AU Base Immunisation to remove the slice Immunisation Witnessed By and changed the discriminator to pattern:function.</li>
<li>Changed Immunization.vaccinationProtocol.targetDisease in AU Base Immunisation to remove the slice No Information for Target Disease.</li>
<li>Changed Medication.extension in AU Base Medication to remove extensions Medication Brand Name and Medication Generic Name.</li>
<li>Changed Medication.ingredient.itemReference type in AU Base Medication to remove AU Base Medication and AU Base Substance.</li>
<li>Changed MedicationRequest.extension in AU Base Medication Request to remove extensions Medication Brand Name and Medication Generic Name.</li>
<li>Changed MedicationRequest.medicationReference type in AU Base Medication Request to remove AU Base Medication.</li>
<li>Changed MedicationRequest.reasonCode binding in AU Base Medication Request to Reason for Request (preferred).</li>
<li>Changed MedicationDispense.extension in AU Base Medication Dispense to remove extensions Medication Brand Name and Medication Generic Name.</li>
<li>Changed MedicationDispense.medicationReference type in AU Base Medication Dispense to remove AU Base Medication.</li>
<li>Technical correction to MedicationDispense.dosageInstruction.method in AU Base Medication Dispense to remove partial slice definition.</li>
<li>Changed MedicationDispense.substitution.reason cardinality in AU Base Medication Dispense to 0..1.</li>
<li>Changed MedicationStatement.extension in AU Base Medication Statement to remove extensions Medication Brand Name and Medication Generic Name.</li>
<li>Changed MedicationStatement.medicationReference type in AU Base Medication Statement to remove AU Base Medication.</li>
<li>Changed MedicationStatement.status binding in AU Base Medication Statement to remove Medication Reason Not Taken (preferred).</li>
<li>Changed MedicationAdministration.medicationReference type in AU Base Medication Administration to remove AU Base Medication.</li>
<li>Changed MedicationAdministration.dosage.site binding in AU Base Medication Administration to Body Site (preferred).</li>
<li>Changed MedicationAdministration.dosage.route binding in AU Base Medication Administration to Route of Administration (preferred).</li>
<li>Changed MedicationAdministration.dosage.method binding strength in AU Base Medication Administration to preferred.</li>
<li>Changes specific to moving from STU3 to R4
<ul>
<li>Removed extensions: 
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Performer Party</li>
<li>Administration Witness</li>
<li>Associated Practitioner Role</li>
<li>Section Author</li>
<li>Related Person Attester Party</li>
<li>Composition Author Role</li>
<li>Condition Recorder</li>
<li>Additional Category</li>
<li>Metadata Source</li>
<li>Encounter Origin Organisation</li>
<li>Encounter Destination Organisation</li>
<li>Healthcare Service Eligibility Detail</li>
<li>Healthcare Service Communication</li>
</ul>
</li>
<li>Changed AU Base Diagnostic Procedure Request to AU Base Diagnostic Request.</li>
<li>Changed AU Base Body Site to AU Base Body Structure.</li>
<li>Changed Encounter.hospitalization.extension in AU Base Encounter to remove Encounter Origin Organisation and Encounter Destination Organisation.</li>
<li>Changed HealthcareService.extension in AU Base Healthcare Service to remove Healthcare Service Eligibility Detail and Healthcare Service Communication.</li>
<li>Changed Composition.extension in AU Base Composition to remove Composition Author Role.</li>
<li>Changed Composition.attester.extension in AU Base Composition to remove Related Person Attester Party.</li>
<li>Changed Composition.section.extension in AU Base Composition to remove Section Author.</li>
<li>Changed AllergyIntolerance.extension in AU Base Allergy Intolerance to remove Author as a RelatedPerson.</li>
<li>Changed Condition.extension in AU Base Condition to remove Condition Recorder.</li>
<li>Changed Observation.extension in AU Base Diagnostic Result to remove Performer Party.</li>
<li>Changed DiagnosticReport.extension in AU Base Diagnostic Report to review Performer Party and Additional Category.</li>
<li>Changed Immunization.vaccinationProtocol.doseStatus in AU Base Immunisation to remove the slice Dose Status Not Available.</li>
<li>Changed MedicationAdministration.performer.extension in AU Base Medication Administration to remove the extension Administration Witness.</li>
<li>Changed MedicationList.extension in AU Base Medication List to remove the extension Authoring Practitioner Role.</li>
</ul>
</li>
</ul>


### Release 1.1.1
- Publication date: 2020-01-21
- Publication status: Trial Use
- Based on FHIR version: 3.0.2

Rebuild of this guide to publish based on FHIR 3.0.2. To help implementers, only the more significant changes are listed here.

**Changes in this version**
<ul>
<li>Added Maturity level (FMM) to profile and extension pages.</li>
<li>New extensions
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>Encounter Description</li>
<li>Authoring Practitioner Role</li>
<li>Encounter Origin Organisation</li>
<li>Encounter Destination Organisation</li>
<li>Associated Practitioner Role</li>
<li>Associated Healthcare Service</li>
<li>Performer Party</li>
<li>Administration Witness</li>
<li>Change Description</li>
<li>Author as a RelatedPerson</li>
<li>Condition Recorder</li>
<li>Additional Category</li>
</ul>
</li>
<li>New profiles:
<ul style="-moz-column-count: 3; -moz-column-gap: 20px;  -webkit-column-count: 3;  -webkit-column-gap: 20px;  column-count: 3;  column-gap: 20px;">
<li>AU Base Encounter</li>
<li>AU Base Immunisation Recommendation</li>
<li>AU Medicine List</li>
<li>AU Base Specimen</li>
<li>AU Assertion of No Relevant Finding</li>
<li>AU Base Diagnostic Procedure Request</li>
<li>AU Base Diagnostic Report</li>
<li>AU Base Diagnostic Observation</li>
<li>AU Base Substance</li>
</ul>
</li>
<li>New code systems: 
<ul>
<li>HL7 V2 Table 0443 - Provider Role (AU Extended).</li>
</ul>
</li>
<li>New value sets:
<ul>
<li>Healthcare Service Types (SNOMED)</li>
<li>v2 Provider Role - AU Extended</li>
</ul>
</li>
<li>Changed HealthcareService.type binding in AU Base Healthcare Service to Healthcare Service Types (SNOMED) (preferred).</li>
<li>Technical correction to fix slicing of elements of type coding or codeable concept by fixing system value.</li>
<li>Changed Immunization.practitioner in AU Base Immunisation to add slices for Immunisation Administered By, Immunisation Approved By, Immunisation Witnessed By.</li>
<li>Changed Immunization.explanation.reason and reasonNotGiven in AU Base Immunisation from slicing to preferred binding (refactoring).</li>
<li>Changed Medication.extension in AU Base Medication to remove extension AU PBS Sponsor.</li>
<li>Changed Medication.form binding in AU Base Medication to Medication Form.</li>
<li>Changed Medication.ingredient.itemReference type in AU Base Medication to allow only AU Base Medication or AU Base Substance.</li>
<li>Changed MedicationRequest.medicationReference type in AU Base MedicationRequest to allow only AU Base Medication.</li>
<li>Changed MedicationDispense.substitution.reason binding in AU Base Medication Dispense to Medicine Substitution Reason.</li>
<li>Changed MedicationStatement.reasonNotTaken binding in AU Base Medication Statement to Medication Reason Not Taken.</li>
<li>Changed MedicationStatement.reasonCode binding in AU Base Medication Statement to Medication Reason Taken.</li>
<li>Changed Observation.code constraint in AU Base Observation Age from required pattern to fixed value.</li>
<li>Changed Condition.code and Condition.evidence.code in AU Base Condition from slicing to preferred binding (refactoring).</li>
<li>Changed Condition.bodySite binding in AU Base Condition to Body Site.</li>
<li>Changed AllergyIntolerance.extension in AU Base Allergy Intolerance to replace Recorder as a RelatedPerson with Author as a RelatedPerson.</li>
<li>Changed AllergyIntolerance.reaction.substance and AllergyIntolerance.reaction.manifestation in AU Base Allergy Intolerance from slicing to preferred binding (refactoring).</li>
<li>Changed Dosage.method binding strength in AU Base Dosage to preferred.</li>
<li>Changed Dosage.additionalInstruction, Dosage.asNeeded[x], Dosage.site, and Dosage.route in AU Base Dosage from slicing to preferred binding (refactoring).</li>
</ul>

### Release 1.0.2
- Publication date: 2019-05-06
- Publication status: Trial Use
- Based on FHIR version: 3.0.1

First official published version of this implementation guide.
