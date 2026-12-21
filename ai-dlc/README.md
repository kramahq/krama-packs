# ai-dlc

The AI-Driven Development Life Cycle: Ideation, Inception, Construction, Operation, with a small mob of broad agents and a person validating at every gate.

Version `0.1.0`, early alpha. This pack has not been run end to end against live agents yet.

## Source

The method and the agents' responsibilities are taken from [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) (MIT-0, v2.11 at the time of writing): the lifecycle, the 11 domain agents, the 2 reviewer agents, and which agent leads or supports each stage. The agents' own text (responsibilities, principles, review questions) is theirs, with the parts about their runtime (state files, audit events, memory paths) removed.

## The team

`lead` is the orchestrator. It conducts the lifecycle: it proposes the plan from the request, calls the agent that leads each stage (and the ones that support it), checks what comes back and stops at the gates for a person. It does not produce artifacts itself.

All agents run on `a2a-claude`, currently on `claude-haiku-5-5`. None reaches an MCP server.

| Agent | Role | Leads or supports |
|---|---|---|
| `product` | Product manager and business analyst | Leads intent capture, market research, scope definition, requirements analysis and user stories. Supports mockups and the approval hand-off |
| `design` | UX and UI designer | Leads rough and refined mockups. Supports user stories and domain design |
| `delivery` | Engineering manager | Leads team formation, the approval hand-off and delivery planning. Supports scope definition and units generation |
| `architect` | Solutions architect, the design authority | Leads feasibility, domain design, units generation, contract design, functional design, NFR requirements and NFR design. Supports intent capture, reverse engineering and delivery planning |
| `aws-platform` | AWS solutions architect | Leads infrastructure design and environment provisioning. Supports feasibility, domain and contract design, and NFR design |
| `compliance` | GRC analyst | Advisory only: regulatory scanning, data classification and risk. Never leads a stage |
| `devsecops` | Security engineer | Advisory only: threat modelling, security scanning and secure pipelines. Never leads a stage |
| `developer` | Senior developer | Leads reverse engineering (a code scan of what exists) and code generation. Supports practices discovery, user stories, functional design and deployment |
| `quality` | QA lead | Leads build and test and performance validation. Supports practices discovery, user stories and NFR requirements |
| `pipeline-deploy` | CI/CD engineer and release manager | Leads practices discovery, the CI pipeline, the deployment pipeline and deployment execution |
| `operations` | SRE and reliability engineer | Leads observability setup, incident response and feedback and optimisation. Supports performance validation |
| `product-lead` | Reviewer | Reviews requirements, user stories and mockups before a person is asked to approve them. Answers READY or NOT-READY. Does not change what it reviews |
| `architecture-reviewer` | Reviewer | Reviews design artifacts before a person is asked to approve them. Does not change what it reviews |

Each agent's instructions are in `agents/<agent>/instructions.md`.

## How a run goes

The lead calls `set_plan` first and proposes the plan from the request, not the whole lifecycle: a bug fix or a small feature needs few stages, a new product needs all of them. It says which stages it leaves out and why. The four phases are plan phases, each depending on the one before.

1. **Ideation.** Intent capture and framing, market research, feasibility and constraints, scope definition, team formation, rough mockups, approval and hand-off.
2. **Inception.** Reverse engineering of existing code, practices discovery, requirements analysis, user stories, refined mockups, domain design, units generation, contract design and delivery planning.
3. **Construction.** For each Unit: functional design, NFR requirements, NFR design, infrastructure design and code generation. Then once, after all Units: build and test, and the CI pipeline.
4. **Operation.** Deployment pipeline, environment provisioning, deployment execution, observability setup, incident response, performance validation, and feedback and optimisation, which feeds the next intent.

Artifacts live in the shared workspace under `aidlc-docs/`. At each phase boundary the lead checks traceability: every requirement has a story or a design element, every Unit has stories, every design element has code or a stated reason, every acceptance criterion has a test. What is orphaned or missing goes into the gate decision.

## Where a person is asked

Every approval is a decision in the Krama inbox, with the artifact paths, a short summary, the open questions and the lead's recommendation. The lead never treats an artifact as approved because an agent produced it.

- The end of **Ideation**: a decision to proceed.
- **Inception**, the mob-elaboration points: requirements and stories (after `product-lead` says READY), then the design and the units (after `architecture-reviewer` says READY), then the delivery plan.
- **Construction**: each Unit, before the next one starts.
- **Operation**: before anything is deployed to an environment people depend on.
- When an agent asks something that earlier artifacts and the other agents cannot answer, when the same problem keeps coming back after loops, and when the budget is spent.

## Where it differs from upstream, and why

Upstream asks for an approval after every stage (33 stages). Krama asks at the points above, because each approval is a decision a person has to make in a UI rather than a prompt in a terminal. The deterministic engine upstream (state file, audit shards, scopes, workflow profiles) is replaced by Krama's run state, audit and the lead's plan. There are no separate workflow profiles: the lead picks the depth from the request. The knowledge and learned-rules features are not included.

## What it asks for at install

- **MCP servers and network hosts.** None.
- **Secrets and variables.** None.
- **Backend.** `a2a-claude`, installed, signed in and allowed by your Krama policy.

## Inputs and outputs

**Input.** The request text: the intent.

```
krama run pack_ai-dlc --input "A customer portal where tenants report maintenance problems and track them." --watch
```

**Output.** The artifacts of each stage under `aidlc-docs/` in the run's workspace, the decisions that were approved and by whom, and a final summary from the lead: the intent, the stages run and skipped, the Units built and what the Operation phase learned for the next intent.

## Limits

- A full lifecycle is a long and costly run. The lead watches the budget after each stage and, near the limit, finishes what matters and says what it left out.
- The agents are on a small model for now (see the repository README).
- `aws-platform` covers AWS infrastructure (CDK or CloudFormation). The pack has no agent for another cloud.
