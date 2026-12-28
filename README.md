# Thinking Like

English-only agent skills for thinking through a decision with a different set of questions. Bring a proposal, a design document or a problem. Choose a person, ask for a recommendation, or invite a small panel.

```text
/thinking-like We want to reward engineers for the number of PRs they merge.
```

**Munger · Follow the reward** — How could someone maximize their PR count without delivering more value?

> They could split an easy task into five PRs.

**Follow-up** — Which important task would they neglect first to make time for that?

This is an illustration, not a quote. Each companion applies methods inferred from public material. Ask for a source to see the relevant observation and how it differs from the current application.

## Install

From a checkout, open the project in an agent that discovers `.agents/skills/`. The project links are already set up. To use the skills elsewhere, run the following in your target project and select your agent and skills:

```sh
npx skills add faisol-chehumar/thinking-like
```

Choose all nine for the complete collection. For a single companion, install only its `think-like-*` directory. For automatic selection, install `thinking-like` alongside companions; `roundtable` needs at least two companions. Keep installed skill directories together. Refresh the agent after installation. Slash command syntax depends on the host.

Everyday discussion requires only a skills-compatible agent with file access. No server, API keys for this project, compiler or database. The skills do not store conversations or remember decisions between chats. Your agent's own retention settings still apply.

## Use it

| Request | What happens |
|---|---|
| `/thinking-like` | Describe a decision and get a match or a short choice. |
| `/thinking-like feynman Read @design.md and challenge my assumptions.` | Apply one perspective to a document. |
| `/think-like-jobs What can we cut from this launch?` | Start directly, without the selector. |
| `/roundtable musk munger feynman jobs: Should we rewrite billing?` | Compare approaches, surface the main disagreement and answer one facilitator question at a time. |
| `/roundtable Should we sell this as a service or build software?` | Let the facilitator choose complementary participants. |
| `/distill Ada Lovelace --focus analogies` | Research and generate another standalone skill if enough evidence is available. |

Steer the discussion in plain English: **Be more critical. Show me the source. Give a concrete example. Switch to Munger. Stop asking and give your assessment. Summarize what changed. Exit.**

## Companion library

Each folder contains just `SKILL.md` and `profile.json`. The latter holds the evidence, scope, limits, reasoning steps, questions and stopping conditions. Each can travel independently.

| Command | Good for |
|---|---|
| [think-like-munger](skills/think-like-munger/profile.json) | Charlie Munger: test incentives and work backward from failure. |
| [think-like-musk](skills/think-like-musk/profile.json) | Elon Musk: question requirements before automating, estimate fundamental constraints. |
| [think-like-feynman](skills/think-like-feynman/profile.json) | Richard Feynman: trace one event and test reassuring claims. |
| [think-like-jobs](skills/think-like-jobs/profile.json) | Steve Jobs: focus a roadmap and remove friction from a complete task. |
| [think-like-graham](skills/think-like-graham/profile.json) | Paul Graham: test urgent demand and investigate overlooked problems. |
| [think-like-naval](skills/think-like-naval/profile.json) | Naval Ravikant: examine career fit and what compounds beyond hours worked. |

## Create a companion

[Distill](skills/distill/SKILL.md) needs access to English sources, permission to write in the project, and [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25). The command checks evidence, tests against a reserved case, and uses Blood to validate and render a portable `.agents/skills/think-like-<slug>/` folder. It does not install a runtime for the user. No translation or localization is supported.

## Developer checks

The Blood package uses only the standard library. From the repository root:

```sh
cd skills/distill/validator
blood check && blood lint && blood test && blood build
./validate ../examples/paul-graham.json
for dir in ../../think-like-*; do
  ./validate --render "${dir##*think-like-}" "$dir/profile.json" | diff - "$dir/SKILL.md" || exit 1
done
```

Edit [companion.md](skills/distill/validator/companion.md) for shared solo behavior. Regenerate each companion's Markdown with `--render` after changing the template. The executable checks profile structure, the `en` declaration and basic evidence and dialogue constraints. It does not fetch URLs, detect prose language or establish factual accuracy. Exit codes: 0 success, 1 invalid profile, 2 usage or file access error. See [case comparisons and conversation probes](evals/README.md) for qualitative checks.

## Credit

[Huashu's Nuwa](https://github.com/alchaincyf/nuwa-skill) inspired the baseline comparison, evidence gathering and reserved-case evaluation. This is an independent English implementation. The named individuals do not endorse these skills.
