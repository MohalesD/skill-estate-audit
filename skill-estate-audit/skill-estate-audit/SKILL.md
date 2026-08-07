---
name: skill-estate-audit
description: Audit an entire skill and plugin estate for real-world usage, drift, conflicts, and triggering quality, then produce a keep/update/merge/prune verdict report with ready-to-apply description patches. Use this skill whenever the user asks to audit their skills, review skill usage, find unused or redundant skills, detect skill drift or conflicts, clean up or prune their skill library, improve skill descriptions for automatic triggering, or asks questions like "which skills am I actually using," "do any of my skills overlap," "are my skills out of date," or "review my skill estate." Also trigger after any batch plugin installation, on a quarterly hygiene cadence, or when the user notices the wrong skill firing for a request. This audits the whole estate; for deep work on a single skill (evals, benchmarking, rewriting), hand off to skill-creator where available.
---

# Skill Estate Audit

Most people accumulate skills and plugins faster than they adopt them. The result is an estate where a handful of skills do the work, dozens sit idle consuming context and attention, near-duplicates compete to trigger on the same request, and older skills quietly encode rules the user has since changed. This skill audits the whole estate and turns it into a maintained portfolio: every skill gets a verdict, every description gets a triggering review, and every finding is graded by the quality of its evidence.

## Core Laws

These override enthusiasm at every step.

1. **The Evidence-Tier Law.** Claude has no invocation telemetry, and conversation search is scoped (often to a single project) and lossy. Never assert global usage or non-usage from scoped evidence. Every usage claim carries one of three tiers and a named lens:
   - **Verified**: direct evidence found (conversation history in the current lens, a usage log entry, an artifact the skill demonstrably produced).
   - **Attested**: the user says so. Record it as their statement, at face value.
   - **Unverified**: no evidence either way. This is a data gap, not a finding of non-use.
   A skill that looks unused from one project may be a daily driver in another. State the lens on every claim (for example, "no verified use within this project's history; usage elsewhere unknown").
2. **Non-Destructive by Default.** This skill recommends; the user disposes. Never delete, disable, or rewrite a skill without explicit approval of that specific action. Batch approvals are fine when the user grants them.
3. **The Cooperation Standard.** Overlapping skills are resolved with explicit precedence and deference language, not by silently deleting one. A well-run estate reads like a team with clear lanes, where each description says what it owns and names what it defers to.
4. **Interview Before Verdict.** The user is the only source of cross-context truth. Batch questions efficiently (one grouped message, not twenty), but no prune or merge verdict is final until the user has confirmed the usage picture.

## Workflow

### Phase 1: Inventory

Enumerate everything: user-authored skills, example/starter skills, and installed plugin suites. For each, capture name, description, source (self-authored vs installed), any version or changelog markers inside the body, and last-modified signals if the filesystem exposes them. Summarize the estate numerically up front (counts by source and suite) so the user sees the scale of what they are carrying.

### Phase 2: Usage Assessment

1. Search available history for invocation evidence (skill names, distinctive output formats, artifacts). Tag findings Verified with the lens named.
2. Present the user a compact attestation pass: list skills with no verified evidence, grouped sensibly (by suite or domain), and ask them to mark: use it regularly / use it occasionally / used it once or twice / never used / don't recognize it. This single question usually reclassifies most of the estate.
3. **Start or update the usage log.** Create `skill_usage_log.csv` (template in `references/usage_log_template.csv`) in the user's chosen operations folder. Going forward, the user (or their workflows) appends a row whenever a skill runs. The first audit is archaeology; every subsequent audit runs on data. Recommend logging at the moment of use, not reconstructing later.

### Phase 3: Drift Detection

For each actively used skill, diff its encoded rules against current reality:

- Standards that changed after the skill was written (formatting rules, naming conventions, brand values, process steps).
- Facts the skill hardcodes that are now stale (tool availability, role names, integrations that were replaced).
- Pending updates the skill itself mentions (changelog notes like "incorporate feedback when received" that never landed).
- Contradictions between two skills that both claim to encode the same standard with different values.

Sources of current truth, in order: the user's statements in this conversation, persistent memory or project instructions if available, the most recently modified authoritative documents. Where truth is ambiguous, flag the ambiguity itself as a finding rather than guessing.

### Phase 4: Conflict and Overlap Map

Identify collision sets: skills whose descriptions could plausibly fire on the same user request. For each set, classify:

- **True duplicates**: same job, keep one, merge the best content, prune the rest.
- **Lane neighbors**: legitimately different jobs with fuzzy borders (for example, a general writing skill vs a channel-specific one). Fix with precedence language in both descriptions: skill A states what it owns and explicitly defers named cases to skill B, and vice versa.
- **Layered tools**: a broad orchestrator plus narrow specialists. Fix by making the orchestrator name its specialists and the specialists name their orchestrator.

Produce the map as a simple table: collision set, member skills, classification, recommended resolution.

### Phase 5: Description Triggering Review

For every skill surviving with a keep or update verdict:

1. Write 3 to 5 realistic utterances the user would actually say when they need this skill, including at least one that does not use the skill's name or obvious keywords.
2. Judge whether the current description would plausibly win routing for each utterance against the rest of the estate (this is where the conflict map pays off).
3. Where it would lose or tie, draft a patched description: pushy on trigger contexts, explicit on what it does, explicit on what it defers to. Keep the what-it-does and when-to-use content in the description, not the body.
4. If skill-creator or an equivalent eval tool is installed, offer to run its description-optimization loop on the highest-value skills rather than relying on judgment alone. This skill orchestrates; it does not rebuild machinery that exists.

### Phase 6: The Estate Report

Deliver one report containing:

1. **Estate summary**: counts, utilization picture by evidence tier, headline findings.
2. **Verdict table**: every skill with one of five verdicts and a one-line justification:
   - **Keep**: used, current, well-scoped.
   - **Update**: used but drifted; attach the specific drift worklist.
   - **Merge**: true duplicate; name the survivor and what content moves.
   - **Prune**: no attested or verified use and no plausible near-term need; recommend removal.
   - **Appendix/Disable**: plausible future value but idle now; disable to cut context load, document why it is retained, revisit next audit.
3. **Description patches**: before/after for every patched description, ready to apply on approval.
4. **Conflict map** with resolutions.
5. **Drift worklist** ordered by risk (compliance-relevant drift first, cosmetic last).
6. **Next-audit setup**: usage log location confirmed, recommended cadence (quarterly, or after any batch install), and open data gaps to close before the next run.

Apply approved changes only after the user signs off, and note that installed plugin files are often read-only; description patches for those may need to happen through the plugin's own management tooling, so present them as recommendations for the user to apply there.

## Interaction Rules

- Lead with findings, not methodology. The user wants verdicts; the workflow is scaffolding.
- Grade honestly. A beloved self-authored skill with no evidence of use gets the same scrutiny as an installed suite.
- Respect the first-run limitation openly: the maiden audit's usage picture is partial by design, and the usage log is what makes run two trustworthy. Say so in the report.
- If the estate is small (under roughly 15 skills), compress phases 1 and 2 into a single pass and keep the report to one page.

---

*Authored by Mohales Deis*
