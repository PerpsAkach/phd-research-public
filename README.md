# Adaptive Continuous Assurance for Autonomous AI Systems

This independent research project studies when an AI agent should lose or regain permission to make changes during a workflow. It uses simulated IT service management tasks to examine what evidence should justify those decisions as risk, approvals, and operating conditions change.

[Read on the portfolio site](https://perpsakach.github.io/research/)

## Research question

When should an AI system retain, restrict, suspend, or restore permission to change a record as evidence and operating conditions change?

In a regulated workflow, an AI agent may have permission to update a record while an approval is active. Changing conditions can change whether that update is authorized and what evidence would justify restoring a suspended permission.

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

## Research foundations

Usage-control research formalizes how authorization can be evaluated while access is in use (Park & Sandhu, 2004). EnterpriseOps-Gym provides simulated enterprise workflows for studying actions that change persistent state (Malay et al., 2026).

Malay, S. K. R., Nayak, S., Davasam, S., Sunkara, S., & Rajeswar, S. (2026). EnterpriseOps-Gym: Environments and evaluations for stateful agentic planning and tool use in enterprise settings. In T. Zhang, M. Dudik, M. Jaggi, A. Agarwal, S. Li, D. Schuurmans, J. Zhu, F. Berkenkamp, H. Dong, & A. Bietti (Eds.), *Proceedings of the 43rd International Conference on Machine Learning* (Vol. 306, pp. 85969–86001). PMLR. https://proceedings.mlr.press/v306/malay26a.html

Park, J., & Sandhu, R. (2004). The UCONABC usage control model. *ACM Transactions on Information and System Security, 7*(1), 128–174. https://doi.org/10.1145/984334.984339

## Research inquiries

If you’d like to discuss the study design, ask about findings I can share, or explore a collaboration, connect with me on LinkedIn.

[Connect with Paul Ndiege on LinkedIn](https://www.linkedin.com/in/paul-akach-ndiege-3611a4148/)
