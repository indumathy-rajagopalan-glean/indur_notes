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

- [ ] Confirm that the live SRE Agent will continue to sync from `production/monitoring/gog_playbooks` for the first implementation wave.
- [ ] Add `AGENT_PROMPT_FILE` to the `sync-sre-agent` job so the SRE Agent prompt is repo-controlled.
- [ ] Decide whether `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md` remains the live prompt file or whether a new prompt file should be introduced.
- [ ] Document that `internal/agents/sre` is staging-only until a later migration.
- [ ] Pick one canonical QE 5xx playbook path and record that choice in this tracker before touching router or handoff logic.

### Exit Criteria

- [ ] The live sync root is explicit.
- [ ] The SRE Agent prompt is wired into the sync pipeline.
- [ ] There is one canonical QE 5xx target for future routing.

## Phase 1: Build The Alert Router MVP

### Goal

Make the SRE Agent alert-driven first, with a clean router that selects the
correct playbook deterministically.

### Files

- `production/monitoring/gog_playbooks/PLAYBOOKS.md`
- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `production/monitoring/gog_playbooks/google/skills/alert_routing/SKILL.md`

### Tasks

- [ ] Create `production/monitoring/gog_playbooks/google/skills/alert_routing/SKILL.md`.
- [ ] Move the routing logic from `PLAYBOOKS.md` into the new router skill without changing routing behavior.
- [ ] Keep the selection order identical to current behavior:
- [ ] Alert policy name match first.
- [ ] Metric type match second.
- [ ] Alert description keyword match third.
- [ ] Update `AGENT_INSTRUCTIONS.md` so the first job of the live SRE Agent is to load the router skill and select a playbook.
- [ ] Keep CloudSQL routing behavior intact even though CloudSQL expansion is out of scope for this project.
- [ ] Add explicit no-match behavior so the agent says when there is no known playbook instead of improvising.

### Exit Criteria

- [ ] Search probe alerts route correctly.
- [ ] Chat probe alerts route correctly.
- [ ] QE 5xx alerts route correctly.
- [ ] Existing alert coverage is preserved.
- [ ] The agent no longer depends on freeform routing logic in the prompt alone.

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
- [ ] Check all support-file references carefully so the sync script actually bundles the referenced files with each skill.

### Exit Criteria

- [ ] Search and chat playbooks are thinner and easier to maintain.
- [ ] Shared logic exists in one place under the live SRE root.
- [ ] The sync pipeline still packages the referenced support files correctly.

## Phase 4: Add Missing Reusable SRE Skills

### Goal

Add the reusable SRE building blocks that the alert playbooks need next.

### Files

- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/SKILL.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/karpenter.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/scheduling.md`
- `production/monitoring/gog_playbooks/google/skills/k8s_node_capacity/node_drain.md`

### Tasks

- [ ] Create `k8s_node_capacity/SKILL.md`.
- [ ] Add scheduling failure guidance there.
- [ ] Add node drain and preemption guidance there.
- [ ] Add `karpenter.md` under `k8s_node_capacity` instead of creating a standalone top-level Karpenter skill.
- [ ] Keep `pod_health` and `node_capacity` separate by diagnostic question:
- [ ] Pod timeline and crash analysis in `pod_health`
- [ ] Scheduling, autoscaler, Karpenter, and drain analysis in `k8s_node_capacity`
- [ ] Do not promote these to `internal/agents/common/skills` yet.

### Exit Criteria

- [ ] The live SRE root has distinct reusable skills for pod-level and node-capacity questions.
- [ ] Karpenter is available under node-capacity analysis without over-fragmenting the skill tree.

## Phase 5: Add Active Outage Assessment

### Goal

Introduce state-driven analysis only after alert-driven routing and canonical
playbook structure are stable.

### Files

- `production/monitoring/gog_playbooks/google/skills/current_outage_assessment/SKILL.md`
- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `internal/agents/sre/skills/current_outage_assessment/SKILL.md`
- `internal/agents/sre/skills/current_outage_assessment/signal_inventory.md`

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

### Exit Criteria

- [ ] The live SRE Agent can answer "is there an active outage for customer X right now?"
- [ ] The answer is based on current evidence, not old alerts.
- [ ] The answer does not overclaim scope.

## Phase 6: Broaden General Question Answering

### Goal

Support direct operational questions beyond pure outage detection.

### Files

- `production/monitoring/gog_playbooks/AGENT_INSTRUCTIONS.md`
- `production/monitoring/gog_playbooks/google/skills/current_outage_assessment/SKILL.md`
- Any output contract files needed for state-driven responses

### Tasks

- [ ] Add prompts and examples for:
- [ ] "Is there an active outage with customer X?"
- [ ] "Did this already recover?"
- [ ] "Which surface is failing?"
- [ ] "Do we have current user impact?"
- [ ] Add routing from current-state assessment to deeper RCA when the user wants explanation, not just status.
- [ ] Add concise output structure for state-driven answers so they remain short and objective.
- [ ] Keep current-state evidence separate from historical escalation context.
- [ ] Only add historical context after the current state is known.

### Exit Criteria

- [ ] The agent can answer direct operational questions without requiring an alert URL.
- [ ] The answers stay concise and evidence-based.

## Phase 7: Promote Proven Generic Skills To `common/`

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

## Phase 8: Optional Migration To `internal/agents/sre`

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

- [-] Full CloudSQL playbook redesign
- [-] Immediate migration of the live SRE Agent to `internal/agents/sre`
- [-] Standalone top-level Karpenter skill
- [-] Large-scale rewrite of existing deep RCA playbooks before the router and structure are stable
