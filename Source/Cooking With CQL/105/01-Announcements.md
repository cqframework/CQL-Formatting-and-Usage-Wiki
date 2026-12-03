## Ballot Openings

January 2027 Ballots are open now through January 12th.

Relevant ballots include:

* [FHIRPath](https://hl7.org/fhirpath/3.1.0-202701-ballot/en/) R3 Normative Ballot
* [CDS Hooks Library](https://cds-hooks.hl7.org/hooks/2.0.0-202701-ballot/en/) R2 Mixed Normative/Trial-Use Ballot (patient-view and order-sign are normative)
* [Content Repository Management Infrastructure](https://hl7.org/fhir/uv/crmi/3.0.0-202701-ballot/en/) STU 3 Ballot
* [Quality Measures](https://hl7.org/fhir/uv/cqm/3.0.0-202701-ballot/en/) STU 3 Ballot
* [Clinical Practice Guidelines](https://hl7.org/fhir/uv/cpg/3.0.0-202701-ballot/en/) STU 3 Ballot

## Using CQL STU 3 Publication Draft

[Using CQL STU 3 CI Build](https://build.fhir.org/ig/HL7/cql-ig)

Significant Changes Include:

* Support for Cohort Definitions (using Group and Group/$evaluate)
* Guidance for evaluating data requirements against an API, including optimization strategies
* Documenting CQL conventions and best-practices
* Universally applicable patterns and practices promoted from US Realm IGs
* FHIRHelpers 4.0.2 - Better alignment with FHIRPath for handling primitive values
* FHIRCommon refactored into areas: PatientCommon, EncounterCommon, ObservationCommon, etc...
* Improved FHIRModelInfo documentation
* Library Reference Index

> NOTE: The FHIRCommon library in STU 3 has been refactored, so updating to STU 3 will require updating includes to access fluent functions that moved to different areas. This update will not be used in the current measure AU cycle, that will remain on Using CQL STU 2.

## Connectathon 44

[HL7 FHIR Connectathon 44](https://confluence.hl7.org/spaces/FHIR/pages/498537691/2027+-+01+Connectathon+44)

January 12-14, 2027
Virtual, in ET

Early bird deadline December 11th

Relevant Tracks:

* [CDS Hooks](https://confluence.hl7.org/spaces/FHIR/pages/504662051/2027+-+01+CDS+Hooks)
* [Clinical Reasoning](https://confluence.hl7.org/spaces/FHIR/pages/504662379/2027+-+01+Clinical+Reasoning)
* [CMS iQIES IPS-PAI](https://confluence.hl7.org/spaces/FHIR/pages/506659770/2027+-+01+CMS+iQIES+IPF-PAI)
* [US Quality Core](https://confluence.hl7.org/spaces/FHIR/pages/498545196/2027+-+01+US+Quality+Core+USCDI+Quality+on+FHIR)

Clinical Reasoning specifically is running:

* Measure Testing of select 2027 AU Measures (TBD)
* OpenQuality Authoring Scenario
* Invited Pull and Bulk Invited Pull Reporting Scenarios
* NSHN/CDC HOB Measure Testing
* AI-Assisted Content Evaluation
* CQL Engine Parity Testing

Track Kickoff Call Details are on the Track Pages

## CMS QMD Updates

The following topics were all recently added or updated in the CMS Quality Measure Development guide:

* [Model Qualifiers Topic](https://build.fhir.org/ig/cqframework/cms-qmd/pattern_fhir.html#model-qualifiers)
* [Accessing Medications with Terminology](https://build.fhir.org/ig/cqframework/cms-qmd/pattern_medications.html#accessing-medications-with-terminology)
* [Shared Library Reference](https://build.fhir.org/ig/cqframework/cms-qmd/reference.html)
* [AllergyIntolerance lastOccurrence](https://build.fhir.org/ig/cqframework/cms-qmd/knownissues.html#allergy-lastoccurrence-incorrectly-mapped)
* [Hospital Days](https://build.fhir.org/ig/cqframework/cms-qmd/branches/main/en/pattern_encounters.html#hospital-days)

> NOTE: The first two topics here will be covered in today's session