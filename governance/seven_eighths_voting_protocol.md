# Seven-eighths voting protocol — current source-derived draft

## Explicitly authorized minimum

The user's final instruction is: “Instead of 85 lets do 7/8 whatever that is” (supplied transcript, line 2879). Seven-eighths equals 87.5%. Under the Council's proposed eight equally weighted seats, seven affirmative votes satisfy the numerical threshold; six do not.

## Proposed mechanics retained for review

The final assistant-written amendment 002 (lines 2889–2915) proposes one vote per authorized member, a fixed authorized-membership denominator, upward rounding after membership changes, no lower emergency threshold, mandatory objection review, and human authorization for constitutional amendments, membership changes, and consequential external actions. These mechanics are preserved as proposals. The source does not show broad human ratification of them.

The proposed calculation is `required_votes = (authorized_member_count * 7 + 7) // 8`. This exact integer form equals the ceiling of `authorized_member_count * 7 / 8` for a positive whole-number membership count. It is a mathematical explanation of the source rule; no software enforcement is delivered or claimed by this file.

| authorized_member_count | required_votes | Effective minimum |
| ---: | ---: | ---: |
| 8 | 7 | 87.5% |
| 9 | 8 | 88.89% |
| 10 | 9 | 90% |
| 16 | 14 | 87.5% |

## Eight-member outcomes

| affirmative_votes | Numerical result |
| ---: | --- |
| 8 | Threshold satisfied; unanimous affirmative result. |
| 7 | Threshold satisfied. |
| 0–6 | Threshold not satisfied. |

Threshold satisfaction is only the numerical voting result. Under the proposed framework, outstanding material objections and required human authorization must be resolved before implementation. An abstention, absence, invalid ballot, or opposition is non-affirmative under the proposed denominator rule. No agent receives an additional vote by holding an interim role.

Routine actions already permitted by the human remain distinct from new formal governance motions in the source (lines 1807 and 1998). This distinction is an implementation proposal to define before deployment, not an instruction to manufacture Council ballots for ordinary conversation.

## Historical record

The historical nine-article voting constitution allowed five votes for ordinary matters and six for major matters. Amendment 001 replaced the minimum with 85%. Amendment 002 and the user's final directive establish the current numerical value of 7/8 (87.5%). Historical files preserve the earlier wording unchanged; current voting files apply the final threshold throughout.
