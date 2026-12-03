# Diagnosing a MADiE Test Case Failure

A test that passed in VS Code failed in MADiE because the two tools run CQL on different engines, and they handle a missing list differently. MADiE's engine interpreted the `flatten` operator documentation in the CQL specification slightly differently for an edge case, so we reported it with a conformance test, and changed the shared library so it gives the same answer in both engines until the specification ambiguity is resolved and the engine issue can be addressed.

## What happened

The CQMElementsTests test cases all passed in VS Code. After loading the same CQL and test cases into MADiE, one test failed: **TestHospitalizationLocations** returned *null* (not true) for test case 03, *Surgery-Inpatient*.

The test checks the locations of a hospitalization. Case 03's hospitalization joins an outpatient surgery to the inpatient stay that follows it, and the expected answer is one location, `ward-03`.

## Step 1: Find which part of the test is null

A *null* result is different from *false*. False means the logic ran and the answer was wrong; null means some piece of the logic couldn't produce a value at all. So the first question was which piece was empty.

The test reads each hospitalization location, looks up the Location it points to, and compares the list of keys with `{ 'ward-03' }`. Working through it, the comparison was getting `{ null }`: a location lookup was returning nothing, even though the test data has the Location and the encounter points to it.

## Step 2: Compare the failing case with the passing ones

Case 01 runs the same test with the same kind of lookup and passes in MADiE, so the logic itself wasn't wrong everywhere. The question became: what is different about case 03's data?

The difference was that **the surgery encounter in case 03 has no locations at all**. In case 01, every encounter in the hospitalization has at least one location. The library function `hospitalizationLocations()` gathers the location list from each encounter in the hospitalization and joins those lists into one with `flatten`. In case 03, one of those lists doesn't exist.

That also explained why case 03's other location tests still passed: they count or compare dates, and those operations quietly skip a missing value.

## Step 3: Confirm how each engine handles the difference

VS Code and MADiE evaluate CQL with different engines: VS Code uses the Java engine, and MADiE uses a JavaScript engine (fqm-execution). Most of the time they agree, but in this particular egde case, the engines made different choices about how to handle null elements in a list of lists.

To be sure, we ran the smallest possible example of the suspect operation in the same engine version MADiE uses, and compared it with what VS Code produced:

| Expression | VS Code (Java) | MADiE (JavaScript) |
| --- | --- | --- |
| `flatten { {}, {1} }` (an empty list) | `{ 1 }` | `{ 1 }` |
| `flatten { null, {1} }` (a missing list) | `{ 1 }` | `{ null, {1} }`, not flattened |

In CQL, an element missing from the FHIR data is `null`. When `flatten` encounters a null among the lists, MADiE's engine returns the input unchanged instead of treating it like an empty list. So the "locations" the test read in case 03 weren't locations at all, and every lookup came back `null`.

A test that isolates one operation like this settles the question: it no longer depends on the measure, the data or the test.

## Step 4: Fix the logic, add a test, and look for the same pattern

1. **Fix it in the shared library, so it works in both engines.** The function now skips encounters that have no locations before joining the lists:

```cql
flatten ((encounter.includedEncounters()) IE
  where IE.location is not null
  return all IE.location)
```

VS Code's answer doesn't change, and MADiE's engine no longer sees a null element in the list. A comment beside the change explains why it's there.
2. **Test the gap that let it through.** We added a check that case 03's normalized encounter has exactly `ward-03`, because a second function (`Normalize Encounters`) built its locations the same way and no test covered it.
3. **Look for the same pattern elsewhere.** The same kind of join appeared in CQMCommon and in ClaimElements. ClaimElements was the most exposed: any claim missing its items, diagnoses or procedures would have hit it. We applied the same fix there.
4. **Rerun everything in VS Code**, then load the new library versions into MADiE and rerun the test cases there.
5. **Report the engine problem.** The specification says `flatten` turns a list of lists into a single list, so MADiE's result doesn't conform. We submitted conformance tests for it to the CQL test suite: [cqframework/cql-tests#205](https://github.com/cqframework/cql-tests/pull/205). We also reported it to the engine's maintainers, linking the tests: [cqframework/cql-execution#424](https://github.com/cqframework/cql-execution/issues/424). In addition, the specification does not explicitly document this case, so we also submitted a JIRA tracker to clarify the specification. Once the specification issue is settled and the tests are accepted, every CQL engine is checked against the same behavior.

## Takeaways for measure developers

- **Passing in VS Code doesn't guarantee passing in MADiE.** The engines differ in small ways, so run your test cases in both.
- **Treat null and false differently.** False usually means the logic or the expected result is wrong; null usually means some piece of data was missing along the way.
- **When one case fails and similar cases pass, compare their data.** The difference is usually something absent: an element left out, an empty list, a reference with nothing behind it.
- **Include test cases with incomplete data on purpose**: encounters without locations, claims without diagnoses. Real data is often like this, and it is where the engines are most likely to disagree.

## A caveat about working around engine differences

When two engines give different answers for the same CQL and data, one of them isn't following the CQL specification. That is a defect in the engine, not in your measure, and the lasting fix belongs in the engine.

A workaround in the logic, such as filtering out missing values (`where X is not null`) before joining lists, can unblock testing while the engine is fixed. Keep it small, and comment it so others know why it's there. But a workaround alone hides the problem from everyone else who writes the same logic.

So always report the discrepancy as well. Bring the smallest example that shows it to the CQL stream on [chat.fhir.org](https://chat.fhir.org/#narrow/stream/179220-cql), or to the people who maintain the CQL conformance tests, who turn it into a test that every engine is checked against. Then report it to the maintainers of the engine that gets it wrong, linking the test. For this issue, that was [cqframework/cql-tests#205](https://github.com/cqframework/cql-tests/pull/205) and [cqframework/cql-execution#424](https://github.com/cqframework/cql-execution/issues/424).
