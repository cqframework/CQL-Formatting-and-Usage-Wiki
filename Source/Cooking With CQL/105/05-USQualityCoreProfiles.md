# Question

I noticed that we retrieve USQualityCore.Procedure: "Heart Transplant" and later reference `HeartTransplant.performed.toInterval()`. Is there a reason this is constrained to the US Quality Core Procedure profile rather than the base FHIR Procedure? In other words, could the same logic be expressed using a FHIR.Procedure retrieve and Procedure.performed in R4?

```cql
define "Has Heart Transplant":
  exists ( [USQualityCore.Procedure: "Heart Transplant"] HeartTransplant
      with "Heart Failure Outpatient Encounter with History of Moderate or Severe LVSD" ModerateOrSevereLVSDHFOutpatientEncounter
        such that HeartTransplant.performed.toInterval ( ) starts before end of ModerateOrSevereLVSDHFOutpatientEncounter.period
      where HeartTransplant.status = 'completed' 
```

# Answer

For this expression, yes. A [FHIR.Procedure: "Heart Transplant"] retrieve, with the same status check and performed.toInterval(), would compile and give the same results on the same data. code, status and performed are all base R4 elements, and nothing here uses a US Core extension, slice or constraint. So the case for the profile isn't that the logic needs it. It's about what the retrieve tells implementers and how the measure fits with everything else.

Why retrieve by the US Quality Core profiles anyway?

* **The retrieve is the data contract.** The type in a retrieve becomes the measure's data requirements: the profile, the code filter, and the elements used. "This measure needs Procedures conforming to US Quality Core, coded from Heart Transplant" is something an implementer can map and test against; `[FHIR.Procedure]` says only "some Procedure", with no must-support, binding, or cardinality behind it.
* **It ties the measure to USCDI+ Quality.** The US Quality Core profiles are the agreed set of quality data elements that systems are expected to produce. Expressing the logic in terms of them shows that the measure only uses data inside that set, which is the basis for the feasibility of the measure.
* **Types carry profile semantics.** Where a profile adds something, it is typed in the model: extensions and slices are accessible through fluent functions, and narrowed choice types and bindings are known to the translator. Logic written against the profile can use these directly and is checked at compile time; logic written against base FHIR has to reach into `extension` by URL, and mistakes only surface at run time. For example, `USQualityCoreCommon.recorded()` is declared against `USQualityCore.Procedure`, because the extension it reads is defined in the US Quality Core Procedure profile, so it cannot be called on a `FHIR.Procedure`.
* **Logic does not have to test constraints the profile expresses.** For example, the US Quality Core ProcedureNotDone profile fixes `status` to `not-done`, so a `[USQualityCore.ProcedureNotDone]` retrieve does not need to test the status.
* **It is consistent with the shared libraries.** CQMConcepts, CQMElements, and CQMInferences are typed against US Quality Core, as in `"Hospitalization Encounters"(List<USQualityCore.Encounter>)` and `hospitalization(USQualityCore.Encounter)`. A profile type is a subtype of its FHIR base type, so profiled data can be passed to FHIR-typed functions, but base FHIR data cannot be passed to profile-typed functions. Measures that use profile retrieves can call both kinds of function; measures that use base FHIR retrieves can only call the FHIR-typed ones.

As a result:

* Retrieves in measure logic SHOULD use the US Quality Core profile, because the retrieve is where the data contract is stated. Where US Quality Core does not profile the data, retrieve the US Core profile (e.g. `[USCore.SmokingStatusProfile]`).
* Reusable functions SHOULD be written against the most general type they need, usually the FHIR base type, as FHIRCommon does with `FHIR.Observation` and similar parameters. This keeps the functions portable, and still callable with profiled data. Use a profile type in a function signature only when the function relies on something the profile adds.

Note that:

* **A profile retrieve returns conforming data.** It is an expectation of CQL that a retrieve of a profile type returns only instances that conform to that profile. How an evaluation environment meets that expectation is an implementation detail, but from a conformance perspective, this is what allows logic to be written against the profile type, relying on the elements, constraints, and extensions the profile defines.
* **Base FHIR is more portable.** Logic that only uses base elements runs unchanged on non-US data, or under other implementation guides. Where that portability matters for a particular artifact, base FHIR is a defensible choice.

> NOTE: This question has been added to the CMS Quality Measure Developer's IG as the authoring pattern [Model qualifiers](https://build.fhir.org/ig/cqframework/cms-qmd/pattern_fhir.html#model-qualifiers).