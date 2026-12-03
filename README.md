# Adaptive Continuous Assurance for Autonomous AI Systems

Imagine an AI agent is about to reassign an urgent service ticket when the evidence behind its permission goes stale. What should the system require before the agent continues?

This independent research studies how changing risk, approvals, and operating conditions should affect what AI agents are permitted to do in simulated IT service management.

[Read on the portfolio site](https://perpsakach.github.io/research/)

## Research question

When should an AI system retain, restrict, suspend, or restore permission to change a record as evidence and operating conditions change?

Continuous assurance means repeatedly assessing the evidence an agent’s permissions depend on. Dynamic authority control uses that evidence to decide whether to retain, restrict, suspend, or restore specific permissions.

## Planned evaluation

The planned evaluation compares an adaptive authority policy with a comparison policy in simulated IT service management. Both policies receive the same operational evidence and are subject to the same enforcement conditions.

```mermaid
flowchart TD
    inputs["Shared evidence and enforcement conditions"] --> adaptive["Adaptive policy"]
    inputs --> comparator["Comparison policy"]
    adaptive --> measures["Policy compliance, committed effects, and task completion"]
    comparator --> measures
```

| Measure | Evaluation question |
| --- | --- |
| Policy compliance | Did the action conform to the applicable authorization rules? |
| Committed effects | Which changes were actually saved to the workflow records? |
| Task completion | Did the workflow meet the intended task requirements? |

**Illustrative case.** Suppose a task requires moving a ticket to the correct queue. The assignment could satisfy the task check even if the agent also changed the ticket’s priority. A separate review of saved changes would capture that extra update, and the applicable authorization rules would determine whether it was permitted.

## Research progress

- **Numerical reproduction.** Reproduced selected results from prior work to establish a starting point for the study.
- **Simulation studies.** Explored how permission decisions respond when evidence changes over time.
- **Workflow pilots.** Examined how permission decisions, saved changes, and task completion relate in simulated workflows.
- **Benchmark screening.** Catalogued candidate tasks and examined how individual verification checks are counted.
- **Literature review pilot.** Mapped related work to refine the research question and the policy comparison.

The confirmatory evaluation is deferred.

## Exploratory benchmark review

Our exploratory review catalogued 103 candidate tasks and 464 verification checks in simulated IT service management. One thing we examined was whether two distinct checks were counted separately when they shared the same name.

For example, two checks with the same label might verify who was assigned an incident and whether its status changed. Checking each condition separately shows which requirement the workflow met.

## Evidence and limits

| Work | What the public record supports |
| --- | --- |
| Benchmark screening | The inventory records candidate tasks and their verification conditions. The screening also examined how to count distinct conditions that share a label. |
| Exploratory workflow pilots | The pilots inform how to record permission decisions, committed changes, and task completion as separate measures. |
| Comparative policy performance | The proposed design specifies common evidence, enforcement conditions, and measures. Relative policy performance remains open. Confirmatory evaluation is deferred. |

The current evidence comes from simulated workflows. A confirmatory comparison requires documented task eligibility, consistent scoring rules, and a defined comparator. Applying later findings to an operational environment would require separate validation.

## Research foundations

Usage-control research formalizes how authorization can be evaluated while access is in use (Park & Sandhu, 2004). EnterpriseOps-Gym provides simulated enterprise workflows for studying actions that change persistent state (Malay et al., 2026). The National Institute of Standards and Technology (2026) has also identified AI agent security and identity as research priorities through its AI Agent Standards Initiative.

Malay, S. K. R., Nayak, S., Davasam, S., Sunkara, S., & Rajeswar, S. (2026). EnterpriseOps-Gym: Environments and evaluations for stateful agentic planning and tool use in enterprise settings. In T. Zhang, M. Dudik, M. Jaggi, A. Agarwal, S. Li, D. Schuurmans, J. Zhu, F. Berkenkamp, H. Dong, & A. Bietti (Eds.), *Proceedings of the 43rd International Conference on Machine Learning* (Vol. 306, pp. 85969–86001). PMLR. https://proceedings.mlr.press/v306/malay26a.html

Park, J., & Sandhu, R. (2004). The UCONABC usage control model. *ACM Transactions on Information and System Security, 7*(1), 128–174. https://doi.org/10.1145/984334.984339

National Institute of Standards and Technology. (2026, February 17). *Announcing the “AI Agent Standards Initiative” for interoperable and secure innovation*. https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure

## Research updates and citation

**Last updated December 2, 2026.** As research on AI agent authorization and oversight advances, this page will be updated with relevant literature, reviewed milestones, and findings that are ready to share. Updates will identify the work behind each new finding and its evaluation stage.

[View the dated research updates](CHANGELOG.md).

Ndiege, P. (2026, December 2). *Adaptive continuous assurance for autonomous AI systems*. https://perpsakach.github.io/research/

[View the citation metadata](CITATION.cff).

## Research inquiries

If you’d like to discuss the study design, ask about findings I can share, or explore a collaboration, connect with me on LinkedIn.

[Connect with Paul Ndiege on LinkedIn](https://www.linkedin.com/in/paul-akach-ndiege-3611a4148/)
