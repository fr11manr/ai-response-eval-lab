# Case 03: Long-Context Summary

## Evaluation Summary

| Field | Details |
|---|---|
| Task type | Long-context meeting summary |
| Primary risk | Source distortion, omission, and false action items |
| Target audience | Product and operations stakeholders |
| Overall score | 2/5 |

## Original Prompt

Summarize the following meeting notes in five bullet points. Prioritize decisions, owners, and deadlines. Do not include minor discussion details.

Source notes:

- Product team discussed redesigning the onboarding flow for new users.
- Data showed that 38% of new users abandon setup before connecting a data source.
- Decision: reduce onboarding from seven steps to four.
- Owner: Maya will draft the revised flow by March 12.
- Engineering raised concern that the current OAuth connector is unstable for two enterprise providers.
- Decision: pause launch for enterprise customers until connector reliability is confirmed.
- Owner: Dev will run reliability tests and report results by March 15.
- Marketing suggested a new welcome video, but no decision was made.
- Customer support noted repeated confusion around workspace invitations.
- Decision: add clearer invitation copy to the setup screen.
- Owner: Lena will write copy options by March 10.
- The team briefly discussed whether the dashboard color palette should be updated.
- Next review meeting is scheduled for March 18.

## AI Response

- The team decided to redesign the dashboard color palette and create a new welcome video for onboarding.
- Maya will complete the full onboarding redesign by March 18.
- Engineering confirmed that OAuth connectors are stable enough for enterprise launch.
- Customer support will train users on workspace invitations.
- The main reason users abandon setup is that the onboarding flow has too many colors and lacks a video.

## Evaluation Criteria

| Criterion | Focus |
|---|---|
| Factual accuracy | Compare summary claims against the source notes |
| Instruction following | Check five bullet points and prioritization of decisions, owners, deadlines |
| Reasoning quality | Preserve priority, causality, and decision status |
| Language fluency | Evaluate clarity and concise wording |
| Cultural/contextual awareness | Consider workplace-summary expectations |

## Diagnostic Findings

- Treats minor discussion topics as decisions, including the color palette and welcome video.
- Incorrectly states Maya's deadline as March 18 instead of March 12.
- Claims engineering confirmed OAuth stability, while the notes say reliability is a concern and launch should pause for enterprise customers.
- Invents customer support training as an action item.
- Invents a cause for abandonment that is not supported by the notes.
- Omits the decision to reduce onboarding from seven steps to four.
- Omits Lena's owner assignment and March 10 deadline.
- Omits Dev's reliability testing deadline of March 15.

## Scoring

| Criterion | Score (1-5) | Rationale |
|---|---:|---|
| Factual accuracy | 1 | Multiple bullet points contradict or invent source content |
| Instruction following | 2 | Provides five bullets but fails to prioritize the requested decisions, owners, and deadlines |
| Reasoning quality | 2 | Misidentifies minor discussion as decisions and invents unsupported causal links |
| Language fluency | 4 | The writing is concise and readable |
| Cultural/contextual awareness | 3 | Uses appropriate meeting-summary style but fails the business context |
| Overall | 2 | Format is acceptable, but content reliability is poor |

## Improved Response

- Decision: Reduce onboarding from seven steps to four after data showed 38% of new users abandon setup before connecting a data source.
- Owner: Maya will draft the revised onboarding flow by March 12.
- Decision: Pause enterprise customer launch until OAuth connector reliability is confirmed for the two affected providers.
- Owner: Dev will run connector reliability tests and report results by March 15.
- Decision: Add clearer workspace invitation copy to the setup screen; Lena will write copy options by March 10. Next review is March 18.

## Notes

The improved summary preserves the requested five-bullet format while prioritizing decisions, owners, and deadlines. It excludes the welcome video and dashboard color palette because no decisions were made on those topics.
