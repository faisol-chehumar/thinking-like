<h1 align="center">Thinking Like</h1>

<p align="center"><strong>Challenge a decision before you commit to it.</strong></p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#choose-a-companion">Choose a companion</a> ·
  <a href="#compare-perspectives">Compare perspectives</a> ·
  <a href="#create-a-companion">Create a companion</a>
</p>

Thinking Like turns your AI agent into a thinking partner. Bring a decision you’re facing, and it will ask one question at a time to help you spot assumptions, weigh tradeoffs, and decide what to try next.

> **A note from the creator**
>
> Thinking Like is my first public AI skill project. I’m sharing it because I want anyone with a decision to make to have a place to think it through. You don’t need to know any of the thinkers here. Just bring a question that matters to you.
>
> My hope is that you leave each conversation with a question you’ll remember to ask yourself next time.

## How it works

A *skill* is a set of instructions your AI agent can follow. This collection includes six *companions*, each based on how a different person approached problems in their public work. The skills borrow their methods without trying to imitate their voices.

Start with `/thinking-like` and describe your situation in plain English. Your agent will suggest a companion, ask about the details that matter, and help you find a practical next step. You can also [choose a companion](#choose-a-companion) or [compare perspectives](#compare-perspectives).

## See it in action

```text
/thinking-like I want to learn more this year. Should I set a goal of reading 50 books?
```

> **Munger · Follow the reward** — If you were behind on your goal in December, which books would you pick?
>
> **You** — Probably the shortest ones on my shelf.
>
> **Munger** — Which book would you put off because it might take too long?
>
> **You** — The photography book I bought. I’d need to go outside and practice the exercises.

**A possible next step:** Pick one exercise from the photography book this weekend. Take a photo before and after trying the technique, then compare them. That gives you evidence of what you learned, even if you haven’t finished a single book.

**The question to take with you:** If I chase this number, what might I stop doing that actually matters?

This example illustrates the method. It isn’t a quotation. Ask **“Show me the source”** to see the public evidence behind a method and how the agent applied it to your situation.

## Quick start

Use an AI agent that supports skills and can read local files. Discussions work in English and require no additional server, database, compiler, or API key.

**1. Install the skills.** Open a terminal in your project folder and run this command with [Node.js](https://nodejs.org/) installed:

```sh
npx skills add faisol-chehumar/thinking-like
```

Select your agent and all nine skills for the full collection (six companions, a selector, a roundtable, and a companion creator). Then refresh your agent. If you already cloned this repo, open it in an agent that discovers `.agents/skills/` instead. The links are already in place.

**2. Bring a decision to your agent’s chat.** Include what you’re considering and why. Slash command syntax varies by agent.

```text
/thinking-like I’ve been offered a promotion, but I love my current work. Should I take it?
```

**3. Answer with a concrete detail.** For example: “I’d spend three days a week managing a team instead of designing products.” Now you can explore whether you’d enjoy the daily work behind the new title.

> [!TIP]
> You control the pace. Say **“Give me your assessment now”** to stop the questions, **“Switch to Feynman”** to keep the facts but try another approach, or **“Summarize what changed”** to get a recap you can save.

<details>
<summary>Prefer a smaller install?</summary>

- **One companion:** Install just its `think-like-*` skill and invoke it directly.
- **Automatic selection:** Install [thinking-like](skills/thinking-like/SKILL.md) alongside one or more companions.
- **Group discussion:** Install [roundtable](skills/roundtable/SKILL.md) alongside at least two companions.

Keep the installed skill directories together so they can find each other. Each companion needs only its own `SKILL.md` and `profile.json`.

</details>

## Choose a companion

Start with `/thinking-like` if you’re unsure. It picks a match or offers a short list. To choose for yourself, try a prompt below. Each name links to the profile’s methods, sources, and limits.

| When you want to… | Companion | Try this in chat |
|---|---|---|
| Spot unintended incentives | [Charlie Munger](skills/think-like-munger/profile.json) | `/think-like-munger What might go wrong if we reward support agents for closing tickets quickly?` |
| Check how something works | [Richard Feynman](skills/think-like-feynman/profile.json) | `/think-like-feynman Our cache is supposed to stay fresh. Walk me through one missed update.` |
| Cut scope without hurting users | [Steve Jobs](skills/think-like-jobs/profile.json) | `/think-like-jobs We have six onboarding steps. What can we cut before launch?` |
| Test whether customers need a product | [Paul Graham](skills/think-like-graham/profile.json) | `/think-like-graham We have 500 signups but no paying users. Who should we talk to first?` |
| Question a costly requirement | [Elon Musk](skills/think-like-musk/profile.json) | `/think-like-musk Should we automate all twelve steps of our release process?` |
| Weigh a career tradeoff | [Naval Ravikant](skills/think-like-naval/profile.json) | `/think-like-naval A promotion means less coding and more meetings. How do I judge the tradeoff?` |

**Already have a proposal?** Reference it in your prompt, or paste the relevant passage if your agent can’t access the file.

```text
/thinking-like feynman Read @design.md and challenge our reliability assumptions.
```

## Compare perspectives

Use `/roundtable` when two approaches look reasonable and you need to know **what evidence would change the decision**. Name two to four companions, or just describe the problem and let the facilitator choose.

```text
/roundtable graham jobs: Three customers want custom dashboards. Should we add a dashboard builder?
```

- **Graham · Demand:** Are customers already spending time building their own reports?
- **Jobs · Focus:** Could one well-designed view meet all three customers’ needs?

The facilitator asks one question at a time, starting with something like **“Can you show me the last report each customer built?”** If all three reports look alike, you could test a single shared view before building a customizable tool.

Ask for a summary to get a recommendation, what’s still in dispute, and what evidence would change the decision.

## Privacy and limits

- Discussions stay in the current chat. The skills don’t save conversations or remember decisions between chats. Your agent’s own retention settings still apply.
- The profiles interpret public evidence. You can inspect the [case comparisons and conversation checks](evals/README.md) to see where each method helps and what it can’t establish.
- The skills and source material are English-only. Translation and localization aren’t supported.

## Create a companion

Want to explore a method outside the six included profiles? Use [Distill](skills/distill/SKILL.md) to research a person and build a portable skill.

```text
/distill Ada Lovelace --focus analogies
```

Distill needs access to English sources, permission to write in the project, and [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25). It checks the evidence, tests the profile against a separate case, and validates it before writing `SKILL.md` and `profile.json` to `.agents/skills/think-like-<slug>/`. If the evidence is insufficient, it asks for more material instead of publishing a profile.

<details>
<summary><strong>Developer checks and profile regeneration</strong></summary>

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

</details>

## Credit

[Huashu's Nuwa](https://github.com/alchaincyf/nuwa-skill) inspired the baseline comparison, evidence gathering and reserved-case evaluation. This is an independent English implementation. The named individuals do not endorse these skills.
