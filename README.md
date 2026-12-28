<h1 align="center"><img src="docs/images/cafe.svg" alt="Thinking Like — いっしょに考えよう (Let’s think together)" width="960"></h1>

<p align="center"><strong>Who would you sit down with for coffee?</strong></p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#choose-a-companion">Meet the companions</a> ·
  <a href="#practice-a-decision">Practice</a> ·
  <a href="#compare-perspectives">Roundtable</a> ·
  <a href="#update-a-companion">Bring a source</a> ·
  <a href="#create-a-companion">Create a companion</a>
</p>

Thinking Like lets you talk through a decision with your AI agent using someone else’s way of thinking. Start with one of three examples: **Charlie Munger** on incentives, **Steve Jobs** on product design, or **Paul Graham** on finding early users.

Bring a half-formed idea, push back on the answer, or [invite two companions to compare notes](#compare-perspectives). Have someone else in mind? [Create your own companion](#create-a-companion) from their public work.

## See it in action

```text
/thinking-like I’m Warren Buffett. Charlie, a café chain we like is down 40%. Interested?
```

![A Shiba points at a falling stock chart. A calico asks what a new shop earns. They decide to check the last three.](docs/images/how-it-works.svg)

> **Charlie** — Interested enough to look. But yesterday’s price could have been ridiculous. What does a new shop earn on the money it takes to open one?
>
> **You** — Each one cost a million to open. The original shops earn $200,000 a year. The last three earn $50,000 each.
>
> **Charlie** — Now we’ve got two businesses hiding under one sign. The old shops earn 20% on that money. The new ones earn 5%. How long have those three been open?
>
> **You** — Four years. The CEO gets a bonus for every opening.
>
> **Charlie** — Well, opening another shop makes perfect sense for the CEO. I’d want to see what we’d be buying if they never opened another one.

## How it works

A *skill* is a set of instructions your agent can follow. Each companion has a profile built from public work. In the café example, Charlie starts with what the business earns, then notices who gets paid to expand. If you change the subject to your own bonus at work, you’re still talking with Charlie.

The conversation above is fictional. The companions draw on documented ways of thinking; they don’t know anyone’s private views. Ask **“Where did that come from?”** to see the source and how the agent applied it.

## Quick start

Use **Claude Code, Codex, Antigravity, Freehand, Grok Build**, or another [compatible agent](#agent-compatibility) with local file access.

**1. Install in your project.** With [Node.js](https://nodejs.org/) installed, open a terminal in your project folder and run:

```sh
npx skills add faisol-chehumar/thinking-like --project --agent universal claude-code --skill '*'
```

Review the installation, then reopen your agent in that folder. Use `/thinking-like` to choose a companion, `/roundtable` to compare perspectives, or `/distill` to create your own. You don’t need Claude Code installed.

**Already cloned this repo?** Try opening it directly in your agent. If the skills don’t appear, use the installation command above in a separate project.

**2. Start a conversation.** Name someone or let the agent suggest a companion. In Codex, start with `$thinking-like` instead of `/thinking-like`.

```text
/thinking-like We have 500 signups, but only five people keep using our app. What should we do?
```

**3. Tell them what matters to you.** For example: “All five use it to send their clients a weekly report.” Now you can explore what keeps those five coming back.

> [!TIP]
> You control the pace. Say **“Give me your assessment now”** to stop the questions, **“Switch to Jobs”** to keep the facts but try another approach, or **“Summarize what changed”** to get a recap you can save.

<details>
<summary>Prefer a smaller install?</summary>

Run `npx skills add faisol-chehumar/thinking-like` to choose agents and skills interactively. For Freehand, use the project-level Universal target.

- **One companion:** Install just its `think-like-*` skill and invoke it directly.
- **Automatic selection:** Install [thinking-like](skills/thinking-like/SKILL.md) alongside one or more companions.
- **Group discussion:** Install [roundtable](skills/roundtable/SKILL.md) alongside at least two companions.

</details>

## Agent compatibility

The examples below use slash commands. Use the same skill names with your agent’s own controls.

| Agent | How to start |
|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | Type `/thinking-like` in the project. |
| [Codex](https://developers.openai.com/codex/skills/) | Type `$thinking-like`, `$roundtable`, or `$think-like-jobs`. Use `/skills` to browse. |
| [Antigravity and Antigravity CLI](https://antigravity.google/docs/skills) | Type `/thinking-like` in the prompt box or interactive terminal. |
| Freehand | In a project you trust, run `freehand skills` in your terminal to verify discovery. Then use `/thinking-like` in chat. Freehand skips project skills in untrusted folders. |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) | Use `/thinking-like` in the Agents Window. The [Terminal UI](https://docs.grok.com/build/features/skills-plugins-marketplaces) can read the Claude Code links from the quick start. |
| Cursor, Gemini CLI, GitHub Copilot, OpenCode, and Windsurf | Select `thinking-like` in your agent’s skill menu if available. |

**No skill menu?** If your agent can read project files, paste this into chat after installation:

```text
Read .agents/skills/thinking-like/SKILL.md and follow it for this decision: Should we simplify onboarding before adding more features?
```

## Choose a companion

Try `/thinking-like Charlie` to start with just a name, or ask `/thinking-like Who is available?` to see all installed companions, including any you’ve created. These are starting points, not topic limits. Each name links to the methods, sources, and limits behind the conversation.

| When you want to… | Companion | Try this in chat |
|---|---|---|
| Spot unintended incentives | [Charlie Munger](skills/think-like-munger/profile.json) | `/think-like-munger What might go wrong if we reward support agents for closing tickets quickly?` |
| Cut scope without hurting users | [Steve Jobs](skills/think-like-jobs/profile.json) | `/think-like-jobs We have six onboarding steps. What can we cut before launch?` |
| Test whether customers need a product | [Paul Graham](skills/think-like-graham/profile.json) | `/think-like-graham We have 500 signups but no paying users. Who should we talk to first?` |

**Already have a proposal?** Reference it in your prompt, or paste the relevant passage if your agent can’t access the file.

```text
/thinking-like jobs Read @design.md and challenge our onboarding flow.
```

## Practice a decision

Add `--practice` to take the first turn at reasoning through a decision. Use it with `/thinking-like` or directly with any solo companion.

```text
/thinking-like Charlie --practice Should we reward engineers for the number of PRs they merge?
```

> **Charlie** — What would you do if you had to decide today, and why?
>
> **You** — I'd reward it. More merged PRs should mean we ship more.
>
> **Charlie** — How could I double my count this month without shipping anything extra?

You work out how to check your assumption, then defend or revise your decision. You put the lesson into a question you'd ask yourself next time. The companion gives you a different situation to try it on, then offers feedback and a next step for your original decision.

Practice lasts one decision. Say “stop practice” to return to a normal conversation or “give me your assessment now” to skip straight to advice. Nothing is saved by the skill.

**Try it without help later.** Before opening a chat about a new decision, write down what you'd do, why and what evidence would change your mind. Did you think to ask your question without a reminder?

## Compare perspectives

Use `/roundtable` when two approaches look reasonable and you need to know **what evidence would change the decision**. Name two to four installed companions, or just describe the problem and let the facilitator choose.

```text
/roundtable graham jobs: Three customers want custom dashboards. Should we add a dashboard builder?
```

![Graham asks who makes reports by hand. Jobs asks whether one view could work for all three customers.](docs/images/roundtable.svg)

The facilitator asks one question at a time. In this example, the most useful question might be **“Can you show me the last report each customer built?”**

If all three reports look alike, try a single shared view first. If each customer spends hours combining different data, test a customizable prototype with them.

Ask for a summary to get a recommendation, what’s still in dispute, and what evidence would change the decision.

## Update a companion

Found an interview that changes how you read Charlie? Share a link or a passage in chat. Your companion can discuss it right away. **That alone won’t change the profile.**

To propose a lasting update, use [Distill](skills/distill/update.md) with the source. Saving a profile requires Blood 0.0.25; chatting doesn’t.

```text
/distill Charlie Munger --update @interview.txt
```

You can also give it an article URL or paste a book excerpt with the edition, chapter, page and publisher link. If the agent can’t read the source, it’ll ask for the relevant passage.

Distill shows the evidence, proposed edits and a sample reply before asking you to approve. One interview can refine an existing idea. A new method needs two distinct works, including a primary source. Only the approved local profile changes. Keep your copy under version control if you plan to reinstall.

## Privacy and limits

- Discussions stay in the current chat. Profile updates save reasoning and citations, not your conversation. Your agent’s own retention settings still apply.
- The profiles interpret public evidence. You can inspect the [case comparisons and conversation checks](evals/README.md) to see where each method helps and what it can’t establish.

## Create a companion

Want to talk with someone else? Use [Distill](skills/distill/SKILL.md) to research a person and build a portable skill.

```text
/distill Ada Lovelace --focus analogies
```

Give Distill a name and an optional focus. It looks for examples of how that person approached problems and turns them into questions you can use in your own decisions. If it needs more evidence, it will ask you for sources.

## A note from the creator

Thinking Like is my first public AI skill project. I wanted a place to talk through a decision without having to know where to start. My hope is that you leave with a question you’ll remember to ask yourself next time.

## Credit

[Huashu’s Nuwa](https://github.com/alchaincyf/nuwa-skill) inspired this project. Thinking Like is independent and is not endorsed by the people featured here.
