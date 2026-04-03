# SRE Agent Implementation Tracker

This file is the working plan for evolving the SRE Agent in a way that improves
the live shipped agent first, while keeping enough structure to support active
outage analysis and future migration into the `internal/agents` model.

## Current Reality

- The live shipped SRE Agent is synced from `production/monitoring/gog_playbooks`
  by `.github/workflows/internal-skills-sync-pipeline.yml`.
- The `internal/agents/sre` directory is currently a design and staging area,
  not the live source of truth for the SRE Agent.
- The sync script replaces the full skill list for a root. Do not split one live
  agent across `internal/agents` and `production/monitoring/gog_playbooks`
  unless the sync process is changed to merge roots.

## Planning Principles

- Improve alert-driven triage first.
- Keep current gog playbooks as the deep-RCA source of truth until parity is
  proven.
- Add structure before adding more behavior.
- Add active outage analysis only after alert routing and canonical playbook
  structure are stable.
- Promote reusable logic to `internal/agents/common/skills` only after it is
  validated in SRE-local workflows.

## Desired End State

The live SRE Agent should handle both of these cleanly:

- "Debug this alert"
- "Is there an active outage for customer X right now?"

The live SRE Agent should answer current-state questions using this order:

1. Current LB or user-facing failure signals
2. Current probe signals
3. Backend, pod, or K8s analysis only when the first two justify it

## Target Live Structure

This is the recommended near-term structure under the live sync root:

```text
production/monitoring/gog_playbooks/
  AGENT_INSTRUCTIONS.md
  PLAYBOOKS.md
  google/
    skills/
      alert_routing/
        SKILL.md
      probe_triage_common/
        SKILL.md
      current_outage_assessment/
        SKILL.md
      pod_health/
        SKILL.md
      k8s_node_capacity/
        SKILL.md
    search_probe_failures/
      SKILL.md
    chat_probe_failures/
      SKILL.md
    qe_5xx_triage/
      SKILL.md
```

## Shared Support Files That Affect Behavior

These files are load-bearing and must be tracked whenever routing, shared probe
logic, escalation behavior, or output contracts change.

- `production/monitoring/gog_playbooks/google/_common/output_format.md`
- `production/monitoring/gog_playbooks/google/_common/status_escalation.md`
- `production/monitoring/gog_playbooks/google/_common/failure_classification.md`
- `production/monitoring/gog_playbooks/google/_common/probe_diagnostics.md`
- `production/monitoring/gog_playbooks/google/_common/qe_handoff.md`
- `production/monitoring/gog_playbooks/google/_common/slowdown_detection.md`
- `production/monitoring/gog_playbooks/google/_reference/search_probe_queries.md`
- `production/monitoring/gog_playbooks/google/_reference/chat_probe_queries.md`
- `production/monitoring/gog_playbooks/google/_reference/qe_logs.md`
- `production/monitoring/gog_playbooks/google/_reference/qe_metrics.md`

## Tracking Legend

- `[ ]` not started
- `[x]` complete
- `[-]` intentionally deferred

## Phase 0: Lock The Live Delivery Model

### Goal

Make sure the repo structure and sync pipeline match the actual rollout plan.

### Files

- `.github/scripts/sync_internal_skills_to_agent.py`
- `.github/workflows/internal-skills-sync-pipeline.yml`
- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `production/monitoring/gog_playbooks/PLAYBOOKS.md`

### Tasks

- [x] Confirm that the live SRE Agent will continue to sync from `production/monitoring/gog_playbooks` for the first implementation wave.
- [x] Add `AGENT_PROMPT_FILE` to the `sync-sre-agent` job so the SRE Agent prompt is repo-controlled.
- [x] Decide whether `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md` remains the live prompt file or whether a new prompt file should be introduced.
- [x] Document that `internal/agents/sre` is staging-only until a later migration.
- [x] Pick one canonical QE 5xx playbook path and record that choice in this tracker before touching router or handoff logic.

### Decisions Recorded

- Live SRE sync root for the first implementation wave:
  `production/monitoring/gog_playbooks`
- Live SRE prompt file for the first implementation wave:
  `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- Canonical QE 5xx path for future router and handoff work:
  `production/monitoring/gog_playbooks/google/QELoadbalancingHandler5xxHighAgentCompatible.md`
- Non-canonical duplicate QE 5xx copies should not be used for new routing or
  new handoff references.

### Exit Criteria

- [x] The live sync root is explicit.
- [x] The SRE Agent prompt is wired into the sync pipeline.
- [x] There is one canonical QE 5xx target for future routing.

## Phase 1: Build The Alert Router MVP

### Goal

Make the SRE Agent alert-driven first, with a clean router that selects the
correct playbook deterministically.

### Dependency

Phase 1 depends on the canonical QE 5xx path decision from Phase 0. That
dependency is now satisfied and should remain explicit so future edits do not
re-introduce ambiguity.

### Files

- `production/monitoring/gog_playbooks/PLAYBOOKS.md`
- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `production/monitoring/gog_playbooks/google/skills/alert_routing/SKILL.md`

### Tasks

- [x] Create `production/monitoring/gog_playbooks/google/skills/alert_routing/SKILL.md`.
- [x] Move the routing logic from `PLAYBOOKS.md` into the new router skill without changing routing behavior.
- [x] Keep the selection order identical to current behavior:
- [x] Alert policy name match first.
- [x] Metric type match second.
- [x] Alert description keyword match third.
- [x] Update `AGENT_INSTRUCTIONS.md` so the live SRE Agent no longer reads `PLAYBOOKS.md` directly as the primary routing mechanism.
- [x] Make `AGENT_INSTRUCTIONS.md` instruct the agent to load `google/skills/alert_routing/SKILL.md` first for alert-driven requests.
- [x] Keep `PLAYBOOKS.md` as the registry data source consumed by the router skill.
- [x] Document the exact behavior change: direct prompt-driven registry reads move into the router skill, while routing behavior stays the same.
- [x] Add explicit no-match behavior so the agent says when there is no known playbook instead of improvising.

### Exit Criteria

- [ ] Search probe alerts route correctly.
- [ ] Chat probe alerts route correctly.
- [ ] QE 5xx alerts route correctly.
- [ ] Existing alert coverage is preserved.
- [x] The agent no longer depends on freeform routing logic in the prompt alone.
- [x] The live prompt no longer treats direct `PLAYBOOKS.md` reads as the normal routing path.

## Phase 2: Canonicalize The Deep Alert Playbooks

### Goal

Stabilize the deep RCA paths before extracting shared logic.

### Files

- `production/monitoring/gog_playbooks/google/search_probe_failures/SKILL.md`
- `production/monitoring/gog_playbooks/google/chat_probe_failures/SKILL.md`
- Canonical QE 5xx playbook path
- Any duplicate QE 5xx playbook copies

### Tasks

- [ ] Create a canonical `qe_5xx_triage` skill directory if the chosen QE 5xx playbook does not already live in one.
- [ ] Point all QE handoff references from search and chat probe playbooks to the same canonical QE 5xx path.
- [ ] Mark duplicate QE 5xx files as deprecated in documentation if they cannot be removed immediately.
- [ ] Ensure each deep playbook still owns its detailed RCA behavior and output contract.
- [ ] Avoid moving large blocks of logic yet; this phase is about eliminating ambiguity, not doing the full refactor.

### Exit Criteria

- [ ] There is exactly one QE 5xx handoff target used by the live SRE Agent.
- [ ] Search and chat playbooks both reference that same target.
- [ ] Deep RCA behavior remains unchanged for existing alert workflows.

## Phase 3: Extract Shared SRE-Local Skills

### Goal

Reduce duplication inside the live SRE root without prematurely promoting
everything to `common/`.

### Files

- `production/monitoring/gog_playbooks/google/search_probe_failures/SKILL.md`
- `production/monitoring/gog_playbooks/google/chat_probe_failures/SKILL.md`
- `production/monitoring/gog_playbooks/google/skills/probe_triage_common/SKILL.md`
- `production/monitoring/gog_playbooks/google/skills/pod_health/SKILL.md`
- `production/monitoring/gog_playbooks/google/_common/output_format.md`
- `production/monitoring/gog_playbooks/google/_common/status_escalation.md`
- `production/monitoring/gog_playbooks/google/_common/failure_classification.md`
- `production/monitoring/gog_playbooks/google/_common/probe_diagnostics.md`
- `production/monitoring/gog_playbooks/google/_common/qe_handoff.md`

### Tasks

- [ ] Create `probe_triage_common/SKILL.md`.
- [ ] Move shared probe behavior into the common probe skill:
- [ ] Failure-level classification
- [ ] Retry and stop rules
- [ ] Data-gap tracking
- [ ] Status determination and escalation thresholds
- [ ] QE handoff rules
- [ ] Keep search-only logic in `search_probe_failures/SKILL.md`.
- [ ] Keep chat-only logic in `chat_probe_failures/SKILL.md`.
- [ ] Reuse the existing `google/skills/pod_health/SKILL.md` rather than duplicating pod RCA logic again.
- [ ] Build a comparison set of representative search and chat alert cases before extracting shared logic.
- [ ] For each comparison case, capture pre-extraction outputs for:
- [ ] Root cause level and category
- [ ] Confidence
- [ ] Data gaps
- [ ] QE handoff recommendation
- [ ] Escalation decision
- [ ] Compare post-extraction outputs against the pre-extraction baseline before removing duplicated logic.
- [ ] Update shared `_common` behavior files if extraction changes status, escalation, handoff, or output-contract behavior.
- [ ] Check all support-file references carefully so the sync script actually bundles the referenced files with each skill.

### Exit Criteria

- [ ] Search and chat playbooks are thinner and easier to maintain.
- [ ] Shared logic exists in one place under the live SRE root.
- [ ] The sync pipeline still packages the referenced support files correctly.
- [ ] Root cause level and category parity are preserved on the comparison set.
- [ ] Data-gap, escalation, and QE handoff behavior are preserved on the comparison set.
- [ ] Shared `_common` support files remain consistent with the extracted logic.

## Phase 4: Add Missing Reusable SRE Skills

### Goal

Add the reusable SRE building blocks that the alert playbooks need next.

### Decision

Routing between `pod_health` and `k8s_node_capacity` should live in
`probe_triage_common`, not in the top-level prompt and not separately inside
each surface playbook.

### Files

- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/SKILL.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/karpenter.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/scheduling.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/node_drain.md`
- `production/monitoring/gog_playbooks/google/skills/probe_triage_common/SKILL.md`

### Tasks

- [ ] Create `k8s_node_capacity/SKILL.md`.
- [ ] Add scheduling failure guidance there.
- [ ] Add node drain and preemption guidance there.
- [ ] Add `karpenter.md` under `k8s_node_capacity` instead of creating a standalone top-level Karpenter skill.
- [ ] Define explicit probe-side routing rules in `probe_triage_common` for when to invoke:
- [ ] `pod_health` for restarts, OOMs, crashes, missing probe logs, and pod-level instability
- [ ] `k8s_node_capacity` for `FailedScheduling`, node drain, preemption, autoscaler, or Karpenter signals
- [ ] Keep `pod_health` and `node_capacity` separate by diagnostic question:
- [ ] Pod timeline and crash analysis in `pod_health`
- [ ] Scheduling, autoscaler, Karpenter, and drain analysis in `k8s_node_capacity`
- [ ] Do not promote these to `internal/agents/common/skills` yet.

### Exit Criteria

- [ ] The live SRE root has distinct reusable skills for pod-level and node-capacity questions.
- [ ] Karpenter is available under node-capacity analysis without over-fragmenting the skill tree.
- [ ] Probe playbooks have one documented place where pod-vs-node-capacity handoff logic lives.

## Phase 5: Add Active Outage Assessment And General Question Handling

### Goal

Introduce state-driven analysis only after alert-driven routing and canonical
playbook structure are stable.

### Files

- `production/monitoring/gog_playbooks/google/skills/current_outage_assessment/SKILL.md`
- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `internal/agents/sre/skills/current_outage_assessment/SKILL.md`
- `internal/agents/sre/skills/current_outage_assessment/signal_inventory.md`
- `production/monitoring/gog_playbooks/google/_common/output_format.md`
- Any state-driven output contract files needed for concise answers

### Tasks

- [ ] Port the draft `current_outage_assessment` skill from `internal/agents/sre` into the live SRE root.
- [ ] Keep the current-state answer contract:
- [ ] `ACTIVE_OUTAGE`
- [ ] `DEGRADED`
- [ ] `NO_CURRENT_OUTAGE_EVIDENCE`
- [ ] `INCONCLUSIVE`
- [ ] Make the live SRE Agent support two modes:
- [ ] Alert-driven mode
- [ ] State-driven mode
- [ ] For state-driven mode, require the agent to check current LB and probe signals before deeper RCA.
- [ ] Support `search`, `chat`, and `general` scopes.
- [ ] Make sure the agent uses the narrowest accurate claim:
- [ ] "chat degraded"
- [ ] "search actively failing"
- [ ] "no current outage evidence"
- [ ] not "customer is down" unless justified
- [ ] Route from current-state assessment into deep RCA only when needed.
- [ ] Add prompts and examples for:
- [ ] "Is there an active outage with customer X?"
- [ ] "Did this already recover?"
- [ ] "Which surface is failing?"
- [ ] "Do we have current user impact?"
- [ ] Add concise output structure for state-driven answers so they remain short and objective.
- [ ] Keep current-state evidence separate from historical escalation context.
- [ ] Only add historical context after the current state is known.
- [ ] Update any shared output-contract files that must support state-driven answers without breaking alert-driven summaries.

### Exit Criteria

- [ ] The live SRE Agent can answer "is there an active outage for customer X right now?"
- [ ] The answer is based on current evidence, not old alerts.
- [ ] The answer does not overclaim scope.
- [ ] The agent can answer direct operational questions without requiring an alert URL.
- [ ] The answers stay concise and evidence-based.

## Phase 6: Promote Proven Generic Skills To `common/`

### Goal

Only after the SRE-local versions are working well, upstream the pieces that are
genuinely generic.

### Candidate Skills

- `slowdown_analysis`
- `k8s_pod_timeline_health`
- `k8s_node_capacity`

### Tasks

- [ ] Identify which SRE-local skills are now clearly reusable outside SRE.
- [ ] Promote only the stable and broadly useful ones to `internal/agents/common/skills`.
- [ ] Keep SRE-specific policy and playbook routing in the SRE root.
- [ ] Rewire SRE-local skills to depend on the new common skills only after parity is proven.

### Exit Criteria

- [ ] The `common/` tree gains only validated generic skills.
- [ ] SRE-specific logic remains owned by the SRE live root.

## Phase 7: Optional Migration To `internal/agents/sre`

### Goal

Move the live SRE Agent to the `internal/agents` model only after the live
behavior is stable and the sync pipeline can support the move cleanly.

### Files

- `.github/workflows/internal-skills-sync-pipeline.yml`
- `internal/agents/sre/agents/sre_debugging_agent.md`
- `internal/agents/sre/skills/**`

### Tasks

- [ ] Decide whether the live SRE Agent should remain rooted in `production/monitoring/gog_playbooks` or move to `internal/agents/sre`.
- [ ] If migrating, update `sync-sre-agent` to point at the new root and prompt file.
- [ ] Do not run a split-root setup unless the sync script is enhanced to merge roots.
- [ ] Keep backward compatibility or redirect documentation during the cutover.

### Exit Criteria

- [ ] The live SRE Agent has one clear source of truth.
- [ ] The sync pipeline and repo structure agree.

## Acceptance Checklist For The First Major Milestone

- [ ] The live SRE Agent is alert-driven first and routes alerts deterministically.
- [ ] The live SRE Agent has one canonical QE 5xx path.
- [ ] Shared probe logic has been extracted without loss of RCA quality.
- [ ] Reusable pod and node-capacity skills exist under the live SRE root.
- [ ] Active outage assessment is added only after the above structure is in place.
- [ ] The design still leaves a clean path to promote generic skills into `common/`.
- [ ] The design still leaves a clean path to migrate later into `internal/agents/sre`.

## Deferred For Now

- [-] Immediate migration of the live SRE Agent to `internal/agents/sre`
- [-] Standalone top-level Karpenter skill
- [-] Large-scale rewrite of existing deep RCA playbooks before the router and structure are stable
