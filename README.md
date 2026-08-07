# skill-estate-audit

Audit your entire Claude skill and plugin estate: usage, drift, conflicts, and description triggering quality. Get a keep/update/merge/prune verdict for every skill, ready-to-apply description patches, and a usage log that makes every future audit run on data instead of guesswork.

Built for Claude Code and Claude Chat. Works in Cowork.

## Why this exists

Most people accumulate skills faster than they adopt them. A handful do the work, dozens sit idle eating context, near-duplicates fight to trigger on the same request, and older skills quietly encode rules you've since changed. This skill turns that pile into a maintained portfolio.

What makes it different from "just ask Claude to review my skills":

- **Evidence tiers.** Claude has no invocation telemetry. Every usage claim is graded Verified, Attested, or Unverified with the evidence lens named, so you never prune a daily driver because one project's history didn't mention it.
- **A usage log.** The first audit is archaeology; the skill sets up a CSV log so every subsequent audit runs on real data.
- **Non-destructive.** It recommends; you dispose. Nothing is deleted or rewritten without your explicit sign-off.
- **Scales to sprawl.** Depth adapts from a starter estate (under 15 skills) to a 200-skill marketplace binge, triaging through a single attestation pass instead of auditing everything at full depth.

## Install

### Claude Code

```
git clone https://github.com/MohalesD/skill-estate-audit
cp -r skill-estate-audit/skill-estate-audit your-project/.claude/skills/
```

Start a new session and say "audit my skills."

### Claude Chat / Claude.ai

1. Download this repo (Code > Download ZIP) or grab the release zip.
2. Make sure the zip contains the `skill-estate-audit/` folder at its root (SKILL.md directly inside it).
3. Upload via Settings > Capabilities > Skills.
4. In any chat, say "review my skill estate."

## Usage

Trigger phrases: "audit my skills," "which skills am I actually using," "do any of my skills overlap," "clean up my skill library," "review my skill estate." Also worth running after any batch plugin install.

The audit runs six phases: inventory, usage assessment (with a one-question attestation pass), drift detection, conflict mapping, description triggering review, and a final estate report with verdicts and patches.

## Structure

```
skill-estate-audit/
├── SKILL.md
└── references/
    └── usage_log_template.csv
```

## Version

Current: 2.1.0. See the changelog at the bottom of SKILL.md.

## Author

Mohales Deis · [LinkedIn](https://www.linkedin.com/in/mohalesdeis)

Feedback and issues welcome.
