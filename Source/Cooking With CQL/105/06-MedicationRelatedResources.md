# Question

When converting a measure from QICore to USQualityCore, the following expression no longer compiles, because it is making use of the now missing `getMedicationCode()` fluent function:

```cql
define fluent function averageDailyDose(MedicationRequest MedicationRequest):
  MedicationRequest Order
    let MedicationStrength: Order.getMedicationCode ( ).medicationStrengthPerUnit ( ),
    DaysSupplied: Order.medicationRequestPeriodInDays ( )
    return if DaysSupplied is not null
      and ( MedicationStrength.unit = 'mg'
          or ( MedicationStrength.unit = 'mg/mL'
              and Order.dispenseRequest.quantity.unit = 'mL'
          )
      ) then ( ( Order.dispenseRequest.quantity * MedicationStrength ) / System.Quantity { value: DaysSupplied, unit: 'd' } )
      else null
```

Specifically, this line:

```cql
    ...
    let MedicationStrength: Order.getMedicationCode ( ).medicationStrengthPerUnit ( ),
    ...
```

What approach should be used to replace the `getMedicationCode()` fluent function?

# Answer

Looking at the `CQMCommon.getMedicationCode()` from the QICore version of [CQMCommon (4.1.000)](https://github.com/cqframework/dqm-content-qicore-2025/blob/5f840c8792ab3d0c026fc17d07847d782d34e482/input/cql/CQMCommon.cql#L465):

```cql
/*
@description: Returns the medication code for the given MedicationRequest
*/
define fluent function getMedicationCode(request MedicationRequest):
  if request.medication is Concept then
  	  request.medication as Concept
  	else
  	  (singleton from ([Medication] M where request.medication.references(M))).code
```

this function returns the `medication` element of the given `MedicationRequest` if it is a `Concept`, otherwise, it retrieves the referenced `Medication` resource, and returns the `code` from that resource (also a `Concept`).

This function exists because of the dual-nature of the `medication` element in the [QICore.MedicationRequest](https://hl7.org/fhir/us/qicore/STU6/StructureDefinition-qicore-medicationrequest.html) profile, which can be represented either as a `FHIR.CodeableConcept`, or as a reference to a QICore.Medication. This representation allows source systems flexibility in the way that they represent the type of a medication-related resource (MedicationAdministration and MedicationDispense also follow this pattern). However, for systems that use this approach, there is no way to retrieve these medication-related resources with a terminology-based filter.

To ensure that data requirements for medication-related resources can be clearly communicated as part of the published measure specifications, measure logic should be written using the `CodeableConcept` representation, and with very few exceptions, all the current measures do this. For example:

```cql
define "Dipyridamole Orders":
  [USQualityCore.MedicationRequest: "Dipyridamole Medications"] Dipyridamole
    where Dipyridamole.isActive()
      and Dipyridamole.isOrder()
```

Even in the specific case asked in this question, the reference to Medication is only returning the `code` element, so no other information from the referenced `Medication` resource is required. This means the `getMedicationCode()` can simply be dropped in favor of using the `medication` element directly:

```cql
define fluent function averageDailyDose(MedicationRequest MedicationRequest):
  MedicationRequest Order
    let MedicationStrength: Order.medication.medicationStrengthPerUnit ( ),
    ...
```

Because this assumption is made throughout the measure specifications, it is an expectation placed on submitting systems that they will represent the type of a Medication-related resource using the code directly. Systems that make use of Medication references will need to transform to the code in order to successfully evaluate measures using the USQualityCore medication-related profiles.

> NOTE: This question has been added to the CMS Quality Measure Developer's IG as the authoring pattern [Accessing medications with terminology](https://build.fhir.org/ig/cqframework/cms-qmd/pattern_medications.html#accessing-medications-with-terminology).