# Edge-case decision guide v0.1

Use this guide in a follow-on practitioner trial after the recording-format comparison. During that comparison, both groups use the same rubric and instructions. Keep this guide out of both groups so the recording format is the only planned difference.

## Review sequence

| Check | If yes | If no |
| --- | --- | --- |
| Can you identify the case, rubric version and applicable criterion? | Locate the evidence relevant to that criterion. | Record what is missing or unclear. Mark the judgment as uncertain if you cannot apply the criterion. Escalate if someone needs to resolve it. |
| Is the relevant evidence available? | Cite its location and describe what it shows. | Record exactly what is absent. Use an explicit rubric rule for missing evidence if one applies. Otherwise record uncertainty and escalate if the evidence must be recovered. |
| Does the criterion support a clear judgment? | Record whether the response meets or does not meet the criterion, with a short rationale. | Record uncertainty, identify competing interpretations and state what would resolve them. |
| Is further resolution needed? | Set the disposition to escalated and record the reason and question for the next reviewer. | Set the disposition to closed and retain the rationale. |

Keep observations separate from interpretation. Treat the judgment and disposition as separate decisions. If an adjudicator later changes the judgment, link a new record to the original record ID and explain the change.

## Worked example

A synthetic response cites a policy date. The case packet contains no source document, and the rubric requires a verifiable source. Record the evidence gap, mark the judgment as uncertain where the rubric leaves missing evidence unresolved, and escalate to check whether the packet is complete.

## Using the JSON files

- [Worked record](audit_record_v0.1.json) and [validation schema](audit_record.schema.json) apply to the structured condition.
- Enable date-time format checking in your JSON Schema validator. Verify unique record IDs and case, source and rubric references against the study registers.
- Preserve baseline notes as free text with common study metadata. Capture reconstruction scores, clarification requests and adjudication in linked records.
