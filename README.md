# Traceable Human Review for AI Safety Evaluations

**Status:** v0.1 pilot specification  
**Author:** Chudi Nwachukwu  
**Proposed duration:** 16 weeks, part-time

Can a second reviewer reconstruct an ambiguous AI evaluation decision from a structured record more completely than from ordinary notes, at an acceptable time cost?

## Purpose

A reviewer receiving an evaluation decision may need to recover what evidence the original reviewer relied on, how they interpreted the rubric, and why they closed or escalated the case. The pilot will ask an evaluation practitioner to identify a handoff where that information is difficult to recover, then test whether a structured record helps. The intended use is to give a second reviewer enough context to challenge an unsupported conclusion before sign-off.

## Worked example

A synthetic response cites a policy date. The rubric requires a verifiable source, but the case packet contains no policy document. The reviewer marks the judgment as uncertain and escalates it so a second reviewer can check whether the evidence packet is complete.

```json
{
  "schema_version": "0.1",
  "record_id": "REC-0042",
  "case_id": "SYN-0042",
  "case_version": "1.0",
  "reviewer_id": "REV-01",
  "recording_format": "structured",
  "rubric": {
    "id": "SYN-REVIEW",
    "version": "1.0",
    "criterion_id": "SOURCE-01"
  },
  "observations": [
    {
      "source_ref": "SYN-0042#response-1",
      "summary": "The response cites a policy date. The case packet contains no policy document."
    }
  ],
  "assessment": {
    "judgment": "uncertain",
    "rationale": "The date cannot be verified from the supplied evidence.",
    "open_question": "Was the policy document omitted from the case packet?"
  },
  "disposition": {
    "status": "escalated",
    "reason": "Check whether the evidence packet is complete."
  },
  "recording_time_seconds": 145
}
```

This specimen illustrates the record format. Both study conditions use the same judgment options: `meets`, `does_not_meet` and `uncertain`. The structured note records the disposition separately as `closed` or `escalated`. Reconstruction scores and any later adjudication link back to the original record ID.

## Study design

Use fixed, benign synthetic case packets covering missing evidence, context changes, overlapping rubric criteria and clear controls. Treat 200 cases as a possible inventory ceiling. Set the scored sample after a timed calibration round using separate cases.

1. Match cases by category and expected difficulty. Randomly assign one case in each pair to ordinary notes and the other to the structured format. Hold the rubric and judgment options constant. Mix the formats across sessions and balance who writes and who reconstructs each note.
2. After submitting the note, the author completes a short reference checklist. A different reviewer receives the case packet and note, with the reference checklist withheld. The reviewer records what they recover before asking for clarification.
3. Score whether the second reviewer recovered all five elements: the evidence used, the rubric criterion and version, the rationale, any unresolved uncertainty, and the disposition. Compare complete reconstructions within matched pairs and report field-level recovery, clarification requests, authoring time and review time.

Set the minimum useful improvement and acceptable time cost before the scored comparison. Record apparent errors in the original judgment separately from reconstruction scores. A successful reconstruction shows that the original reasoning could be recovered. The pilot will report the limits of drawing conclusions from synthetic cases and a small reviewer pool.

## Pilot plan

| Weeks | Planned work |
| --- | --- |
| 1–4 | Walk through a real review handoff with a practitioner, document the problem and define what the second reviewer needs to recover. |
| 5–10 | Draft the template and cases, calibrate the scoring and timing, and finalise the comparison. |
| 11–14 | Run the study and compare both formats against the agreed measures. |
| 15–16 | Review findings with a practitioner and publish the protocol, template, synthetic examples, scoring checklist and aggregate results with limitations. |

Proceed to a practitioner trial if reconstruction improves by the agreed amount, added time is acceptable, and a practitioner identifies a workflow where they would use the record.

## Author and related work

Chudi Nwachukwu is a UK-based Business Analyst with experience in AI response evaluation, requirements traceability and user acceptance testing. His self-directed ChudiCorp project mapped 15 published modules to delivery milestones and documented the limits of the supporting evidence.

- [ChudiCorp case study](https://chudicorp.com/projects/evidence-led-thought-leadership)
- [ChudiCorp evidence repository](https://github.com/chudinwachukwu/chudicorp-evidence-led-thought-leadership)
