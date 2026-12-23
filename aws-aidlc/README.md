# aws-aidlc

The AI-Driven Development Life Cycle (AI-DLC) as AWS publishes it, rendered as a Krama pack: a conductor, 11 domain agents, 2 reviewers and a composer take one intent through the stages its workflow profile selects, and a person approves every stage.

Version `0.1.0`, early alpha. See [What has been run](#what-has-been-run) for what was tried and what was only validated.

> **This is an independent interpretation.** It is not affiliated with, endorsed by or supported by Amazon Web Services. "AWS" and "AI-DLC" are used only to say which published method the pack follows. For the method itself, and for AWS's own implementation, go to the [sources](#sources-and-licence).

## Sources and licence

| Source | What was taken from it |
|---|---|
| [AI-Driven Development Life Cycle: Reimagining Software Engineering](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/), AWS DevOps Blog, 31 July 2025 | The core loop: AI plans and asks, a person validates, AI executes, a person validates the result. The terms intent, Unit and Bolt. Mob Elaboration and Mob Construction |
| [AI-DLC Method Definition](https://prod.d13rzhkk8cj2z0.amplifyapp.com/) (the paper linked from that post) | The principles: human oversight at every step, AI proposes the plan for the kind of work, artifacts persisted and traceable, few roles, design techniques built in |
| [Open-Sourcing Adaptive Workflows for AI-DLC](https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/), AWS DevOps Blog, 29 November 2025 | Adaptive breadth and depth, an approval at every decision gate, a record of every human decision |
| [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) at commit `3f69474e7804d452822b91cda64906b302352f44` (version 2.12.0), licence [MIT-0](https://github.com/awslabs/aidlc-workflows/blob/main/LICENSE) | The structure this pack follows: the phases and the 30 stages after initialization, which agent leads, supports and reviews each stage, the names of the artifacts, the 11 workflow profiles with their stages, keywords and settings, the review classes, and how Construction walks the Units |

The two blog posts and the paper are AWS's copyright; nothing is copied from them, they are cited. The repository's MIT-0 licence allows reuse without attribution. From it, this pack reuses **names and facts**: agent names, stage names and numbers, artifact file names, profile names and keywords, and the stage-by-profile table. **Every prompt and role description in this pack is written in our own words**, for Krama. No prompt text is copied from the repository, though the roles, the review questions and the working rules follow its ideas closely.

This pack is a separate work from the [`ai-dlc`](../ai-dlc) pack in this repository. `ai-dlc` is a lighter rendering with fewer approval points and no workflow profiles. `aws-aidlc` follows AWS's definition more closely, including an approval at every stage, and costs more of a person's attention for it.

## The team

AWS's implementation defines 14 agents and a conductor. This pack has the same 15.

All agents run on `a2a-claude`, currently on `claude-haiku-5-5` (the repository's setting for cheap testing; AWS recommends a strong reasoning model, see [Limits](#limits)). None reaches an MCP server. Every agent's prompt is in `krama-pack.yaml`; the pack has no other files.

| Agent | In AWS's definition | What it does here |
|---|---|---|
| `conductor` | The conductor: the `/aidlc` entry point together with the workflow engine | The orchestrator. Picks the workflow profile, runs the stages in order, briefs the lead of each stage, brings in support agents and reviewers, and asks a person at every gate. Writes no artifact except the state file |
| `composer` | `aidlc-composer-agent` | Proposes a run-or-skip list of stages for an intent that fits no profile. Called only when `scope` is `compose`, or when a person asks to reshape the remaining stages |
| `product` | `aidlc-product-agent` | Leads intent-capture, market-research, scope-definition, requirements-analysis, user-stories |
| `design` | `aidlc-design-agent` | Leads rough-mockups, refined-mockups |
| `delivery` | `aidlc-delivery-agent` | Leads team-formation, approval-handoff, delivery-planning |
| `architect` | `aidlc-architect-agent` | Leads feasibility, domain-design, units-generation, contract-design, functional-design, nfr-requirements, nfr-design |
| `aws-platform` | `aidlc-aws-platform-agent` | Leads infrastructure-design, environment-provisioning |
| `compliance` | `aidlc-compliance-agent` | Leads nothing. Supports feasibility, nfr-requirements, infrastructure-design, environment-provisioning |
| `devsecops` | `aidlc-devsecops-agent` | Leads nothing. Supports practices-discovery, nfr-requirements, infrastructure-design, build-and-test, environment-provisioning |
| `developer` | `aidlc-developer-agent` | Leads reverse-engineering, code-generation |
| `quality` | `aidlc-quality-agent` | Leads build-and-test, performance-validation |
| `pipeline-deploy` | `aidlc-pipeline-deploy-agent` | Leads practices-discovery, ci-pipeline, deployment-pipeline, deployment-execution |
| `operations` | `aidlc-operations-agent` | Leads observability-setup, incident-response, feedback-optimization |
| `product-lead` | `aidlc-product-lead-agent` | Reviewer of intent-capture, rough-mockups, refined-mockups, requirements-analysis, user-stories |
| `architecture-reviewer` | `aidlc-architecture-reviewer-agent` | Reviewer of domain-design, units-generation, contract-design, functional-design, nfr-requirements, nfr-design, infrastructure-design, code-generation |

Only the conductor calls agents; agents never call each other. Every agent but the conductor has Claude's own sub-agent tool (`Task`) turned off, as in AWS's Claude Code setup. The composer cannot write files. The reviewers cannot edit files; they write one review file.

Five agents run commands: `developer`, `quality`, `architecture-reviewer`, `devsecops` and `pipeline-deploy`. They are set to ask before each one (`interactions.mode: ask`). Without it they cannot run a build or a test at all. The request goes to the conductor, which allows a command that is the check the stage asked for and stays in the workspace, and passes anything else (a download, an install, the network, a delete, a real system) to you as a decision. The conductor lists at the gate what it allowed.

The people in AWS's method (the product owner, developers, QA and other stakeholders who form the "mob") are whoever answers the run's decisions in Krama.

## The stages

Initialization (AWS's stages 0.1 to 0.3) is done by the conductor at the start, without an approval. The other 30 stages:

| Phase | Stages |
|---|---|
| Ideation | 1.1 intent-capture, 1.2 market-research, 1.3 feasibility, 1.4 scope-definition, 1.5 team-formation, 1.6 rough-mockups, 1.7 approval-handoff |
| Inception | 2.1 reverse-engineering, 2.2 practices-discovery, 2.3 requirements-analysis, 2.4 user-stories, 2.5 refined-mockups, 2.6 domain-design, 2.7 units-generation, 2.8 contract-design, 2.9 delivery-planning |
| Construction | For each Unit: 3.1 functional-design, 3.2 nfr-requirements, 3.3 nfr-design, 3.4 infrastructure-design, 3.5 code-generation. Then once: 3.6 build-and-test, 3.7 ci-pipeline |
| Operation | 4.1 deployment-pipeline, 4.2 environment-provisioning, 4.3 deployment-execution, 4.4 observability-setup, 4.5 incident-response, 4.6 performance-validation, 4.7 feedback-optimization |

The stage table in the conductor's prompt gives, for each stage, its lead, its support agents, its reviewer, the condition under which it runs and the artifacts it writes.

### Workflow profiles

A profile (AWS calls it a scope) says which stages run and how much ceremony they carry. The 11 profiles and their stages are AWS's.

| Profile | Chosen by | Stages | Depth |
|---|---|---|---|
| `enterprise` | name | all 30 | Comprehensive |
| `feature` | name | all 30 | Standard |
| `mvp` | mvp, minimum | 20: part of Ideation, all of Inception and Construction | Standard |
| `poc` | proof, prototype, poc, spike | 5 | Minimal |
| `bugfix` | fix, bug, broken, bugfix | 6 | Minimal |
| `refactor` | refactor, clean, simplify | 7 | Minimal |
| `infra` | infrastructure, deploy, infra | 12 | Standard |
| `security-patch` | security, CVE, vulnerability, patch | 7 | Minimal |
| `classic` | the default | 15: all of Inception, Construction up to build-and-test | Standard |
| `workshop` | workshop, lab, training | 23 | Standard |
| `express` | express, lightweight | 7 | Minimal |

Each profile also sets: the walking skeleton, the review cap, plan approval before code, a summary to confirm before artifacts are written, and whether support agents (collaborators) take part. Collaborators are on only for `enterprise`.

## How a run goes

1. **Start.** The conductor reads the request and the inputs, looks at the workspace (greenfield or brownfield), picks the profile and works out the stage list. It asks you to **confirm the workflow**: the profile, the stages that will run, the stages left out and why. Then it writes `aidlc/aidlc-state.md` and sets the plan: one Krama phase for each lifecycle phase that has a stage to run.
2. **Each stage.** The lead agent is briefed. If it has questions only a person can answer, or the profile asks for a summary first, you get one decision with the questions, the agent's options and its recommendation. The agent then writes the artifacts. With collaborators on, the support agents each write a contribution and the lead integrates them. If the stage has a reviewer, the reviewer writes a review with a READY or NOT-READY verdict. Then **you approve the stage or request changes**.
3. **Construction.** One Unit at a time, in dependency order. A Unit's design stages run without a gate of their own. Before code is written you approve the plan (when plan approval is on). The developer writes code and tests and runs the verification command; the reviewer checks; you approve the Unit at its checkpoint. With the walking skeleton on, the first Unit is the thinnest end-to-end slice and must be approved before any other starts. After the last Unit, build-and-test runs once across everything.
4. **Phase boundaries.** Before leaving Ideation, Inception or Construction the conductor checks that the artifacts exist and that the links between them hold. If something is broken you choose: go back or proceed.
5. **Operation.** The agents write pipelines, environment definitions, runbooks and checks. See [Gaps](#gaps-what-krama-cannot-express-today) for what they do not do.
6. **Finish.** A summary: the stages run and skipped, the Units built and how each was verified, who approved what, the findings left open.

Artifacts are written under `aidlc/` in the run's workspace: `aidlc/<phase>/<stage>/`, `aidlc/construction/<unit>/<stage>/` for the per-Unit stages, `aidlc/codekb/` for reverse engineering, and reviews in a `reviews/` folder beside what they review. Code goes where the project keeps code.

## Where a person is asked

Every one of these is a decision in the Krama inbox.

| When | Kind | Options |
|---|---|---|
| The workflow, at the start | approval | Approve, request changes, stop |
| An agent's questions, or its summary before it writes | input | An answer in your words |
| The end of every stage | approval | Approve, request changes |
| The plan for a Unit's code, when plan approval is on | approval | Approve, request changes |
| Each Unit's checkpoint | review | Approve, request changes. Not asked for ordinary Units when `checkpoints` is `auto` |
| The walking skeleton | review | Always asked |
| A phase boundary whose checks fail | review | Go back or proceed |
| A failure in Construction | input | Retry, skip the Unit or stop |
| A command an agent wants to run that is not a plain build, test or read-only check in the workspace | consent or approval | Allow or refuse |
| A step that would change a real environment | approval | Names the exact command and target |

Reviews by the reviewer agents inform these decisions and never replace them. An advisory review (Ideation and Inception) is one pass whose findings you see at the gate. An adversarial review (the Construction design stages and code generation) sends the work back to its author for at most two fix-and-check rounds, and what is still open is listed at the gate.

## What it asks for at install

- **MCP servers and network hosts.** None.
- **Secrets and variables.** None.
- **Processes.** None beyond the agents.
- **Backend.** `a2a-claude`, installed, signed in and allowed by your Krama policy. A run starts all 15 agents.
- **Agents that ask.** `developer`, `quality`, `architecture-reviewer`, `devsecops` and `pipeline-deploy` ask before they run a command.

## Inputs and outputs

**Input.** The request text is the intent. Optional parameters:

| Parameter | Values | Default |
|---|---|---|
| `scope` | `auto`, `compose`, or a profile name | `auto`: keywords in the request, else `classic` |
| `collaborators` | `scope`, `on`, `off` | `scope` |
| `review` | `scope`, `adversarial`, `advisory`, `none` | `scope` |
| `summary` | `scope`, `on`, `off` | `scope` |
| `checkpoints` | `review`, `auto` | `review` |

```
krama run pack_aws-aidlc --input "Fix: the export button gives an empty file for accounts with no orders" --watch
krama run pack_aws-aidlc --input "A customer portal where tenants report maintenance problems" --param scope=mvp --budget 20 --watch
```

**Output.** The artifacts of each stage under `aidlc/`, the code and tests, `aidlc/aidlc-state.md` with the stage checklist and every decision a person made, and the conductor's final summary.

## Gaps: what Krama cannot express today

These parts of AWS's definition are not in the pack. None is imitated.

| In AWS's implementation | Here |
|---|---|
| A deterministic engine decides the next stage, owns the state file and refuses a transition that skips a gate | The conductor is a model following a prompt. Krama records the run, its phases and its decisions, but nothing in Krama enforces the order of stages inside a phase or that a gate was asked. A pack cannot declare stages and gates as data |
| The audit trail (145 event types) and review evidence bound to file contents | Krama's own run history and decisions, plus the "Decisions" list the conductor keeps in `aidlc/aidlc-state.md`. A review is not invalidated automatically when its artifact changes |
| Sensors: deterministic checks on artifacts (required sections, traceability, upstream coverage, linter, type check, claim sources) | Not present. The conductor checks traceability by reading at phase boundaries, and the reviewers check it by reading. No script runs |
| The learnings ritual, per-stage diaries, team memory (`org.md`, `team.md`, `project.md`) and learned rules carried to later work | Not present. Practices discovery writes its findings as artifacts of this run only. Nothing is remembered between runs |
| Per-agent knowledge files, and team knowledge added by the organisation | Not present. An agent knows what its prompt says |
| Inline stages, where the conductor speaks as the lead agent in the person's own conversation | Every stage is a call to a separate agent. The person talks to the team through inbox decisions, not a conversation. This is why there are more decisions than in a chat session |
| Interaction modes (guided, self-guided file editing, chat) and question files with answer tags | One mode: questions arrive as a decision and are answered in text. The agent records them in `<stage>-questions.md` |
| Parallel work: swarm execution of Units in separate worktrees, design waves, mob contributions written at the same time | Serial. One agent works at a time, one Unit at a time |
| Team mode: several people each claiming a Unit in their own checkout | Not present. One run, one workspace |
| Spaces and several intents in one project, jumping to a stage, running a single stage, parking and resuming | One run is one intent, from the start. Krama's pause, resume and stop apply to the run |
| Guard policy (strict, relaxed, off) and the human-presence guard | Not present. The prompt says a person approves every stage |
| Plugins, custom scopes saved for reuse, workshop facilitation tools | Not present. `compose` proposes a stage list for one run and saves nothing |
| MCP servers shipped for every agent (`context7`, AWS API, AWS pricing, AWS IaC, AWS serverless) and AWS credentials | None declared. No agent can reach AWS |
| Operation stages that provision environments and deploy | The agents write definitions, runbooks and exact commands, and run only what runs in the workspace. A step on a real system is listed for a person |
| Model tiers: reviewers on a mid model at medium effort, other agents inheriting the session's model | Every agent names one model in the pack file |
| "Continue automatically" offered during Construction | The `checkpoints: auto` input, chosen when the run starts |

## Limits

- **Many decisions.** A person approves every stage. A `classic` run of a small feature is 15 or more decisions; `enterprise` is far more. Use a small profile for small work.
- **Cost.** A full lifecycle is a long run. The conductor looks at the budget after each stage and asks near the limit. Set `--budget`.
- **Model.** The agents are on `claude-haiku-5-5` like the other packs here, for cheap testing. AWS recommends a strong reasoning model for this method. For real work change the `model` lines in your own copy, the conductor's first.
- **The conductor can err.** It is a model following a long prompt. It can misread the stage table or skip a step. The state file and the Krama run history show what really happened.
- **AWS only.** `aws-platform` designs for AWS. The pack has no agent for another cloud.
- **No prompt was copied**, so behaviour differs from AWS's implementation in detail even where the structure is the same.

## What has been run

Checked on 23 December 2026, on Windows 11 with Node 24, `kramahq` 0.1.0 from npm and `a2a-claude` 1.2.0, every agent on `claude-haiku-5-5` with a Claude Code login.

**Validated.** `krama pack validate aws-aidlc` passes. Krama's own test of the packs in this repository (`shipped-pack-runs.test.ts`, run with fake agents) passes with this pack present: every agent it names exists, and the conductor's prompt names only tools that exist.

**Run with real agents**, on a toy task (a one-file temperature converter with tests), with a person answering each decision:

| Run | Profile | What happened | Reported cost |
|---|---|---|---|
| 1 | `poc` | Workflow confirmed. intent-capture: the agent's assumptions came as questions, the reviewer said NOT-READY, a change request was applied and reviewed again, then approved. requirements-analysis: two questions, reviewed READY, approved. code-generation: code and 76 tests written and reviewed, but no agent could run a command, and the conductor said so at the gate instead of reporting a pass. Stopped there. Run by hand afterwards, 75 of the 76 tests passed | 0.23 US dollars |
| 2 | `express` | After the agents that run commands were set to ask. Workflow confirmed; the conductor left out the three Operation stages because there was nothing to deploy or monitor. requirements-analysis, code-generation and build-and-test each ran and were approved; the developer and the quality agent ran `node --test` (12 of 12 passed, confirmed by hand afterwards). The conductor asked before a download and did not make it when told no. Completed after the final approval, in 7 minutes | 0.11 US dollars |

**Not run.** The profiles other than `poc` and `express`. Every Ideation stage but intent-capture; every Inception stage but requirements-analysis; the per-Unit design stages; any work with more than one Unit, so the Unit loop, plan approval, the walking skeleton and `checkpoints: auto`; the phase-boundary check failing; adversarial reviews and their fix-and-check rounds; collaborators and the mob, hub-and-spoke and pipeline shapes; the composer; every Operation stage; brownfield work and reverse-engineering; a run on a model other than Haiku; any backend other than `a2a-claude`.

**Seen in the runs.** In run 1 the conductor put a stage's artifacts in a folder named after the project instead of the stage; the prompt now says which folder, and run 2 used the right ones. In run 1 the conductor told the person at the start that intent-capture had no reviewer, then had it reviewed as the stage table says. The agents sometimes wrote a draft before asking their questions, rather than asking first.
