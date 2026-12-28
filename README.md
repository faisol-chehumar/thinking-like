<h1 align="center"><img src="docs/images/cafe.svg" alt="Thinking Like — いっしょに考えよう (Let’s think together)" width="960"></h1>

<p align="center"><strong>Who would you sit down with for coffee?</strong></p>

**Thinking Like helps you talk through a decision in the AI agent you already use.** Bring a question as simple as “Should I build this?” and explore it with a companion inspired by Charlie Munger, Steve Jobs, or Paul Graham.

One companion might ask who’s already doing the work by hand. Another might ask which part you could leave out. You can try both perspectives without explaining your situation twice.

Thinking Like is a set of *skills* (instructions for agents like Claude Code, Codex, and Freehand). There’s no separate app to open.

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">See it in action</a> ·
  <a href="#choose-a-companion">Meet the companions</a> ·
  <a href="#create-a-companion">Create your own</a>
</p>

## What would help you right now?

| If you’re thinking… | Try | What you get |
|---|---|---|
| “I need a second opinion.” | [Conversation](#choose-a-companion) | A companion offers a view, challenges an assumption, and helps you decide what to check next. |
| “I want to get better at making these calls myself.” | [Practice](#practice-a-decision) | You make the first call, explain why, then try your reasoning on a different problem. |
| “I can see both sides.” | [Roundtable](#compare-perspectives) | Two to four companions compare approaches and help you find the evidence that would settle the question. |

## How it works

Start with the question on your mind. Here’s a fictional conversation about a café chain:

```text
/thinking-like Charlie, the stock of a café chain I like is down 40%. Is it a bargain?
```

![A Shiba points at a falling stock chart. A calico asks what a new shop earns. They decide to check the last three.](docs/images/how-it-works.svg)

> **Charlie** — Yesterday’s price could have been ridiculous. What does a new shop earn on the money it takes to open one?
>
> **You** — Each costs a million to open. The original shops earn $200,000 a year. The last three earn $50,000 each.
>
> **Charlie** — Now we’ve got two businesses hiding under one sign. The old shops earn 20% on that money. The new ones earn 5%. How long have those three been open?
>
> **You** — Four years. The CEO gets a bonus for every opening.
>
> **Charlie** — Well, opening another shop makes perfect sense for the CEO. I’d want to see what we’d be buying if they never opened another one.

You came in asking about a falling price. Now you have a question you can investigate: **Would opening another café still make sense without the bonus?**

Each companion draws on patterns in someone’s public writing, interviews, and decisions. The replies are original, not quotes or claims about what the person would say. Ask **“Where did that come from?”** to see the source and how your agent applied it.

## Quick start

You’ll need [Node.js](https://nodejs.org/) for the install command and a [compatible AI agent](#agent-compatibility) that can read local files, such as Claude Code, Codex, or Freehand.

**1. Install the skills.** Open a terminal in the project folder where you want to use them:

```sh
npx skills add faisol-chehumar/thinking-like --project --agent universal claude-code --skill '*'
```

Review the installation, then reopen your agent in that folder. You don’t need Claude Code installed to use another agent.

**2. Ask a question in chat.** Leave out the name if you’d like help choosing a companion. In Codex, use `$thinking-like` instead of `/thinking-like`.

```text
/thinking-like We have 500 signups, but only five people keep using our app. What should we do?
```

**3. Add a detail.** For example: “All five use it to send their clients a weekly report.” Now you can explore what makes that report worth coming back for.

> [!TIP]
> You set the pace. Say **“Give me your assessment now”** to skip the questions, **“Switch to Jobs”** to keep the facts but try a different approach, or **“Summarize what changed”** for a recap you can save.

**Already cloned this repo?** Try opening it directly in your agent. If the skills don’t appear, use the installation command above in a separate project.

<details>
<summary>Prefer a smaller install?</summary>

Run `npx skills add faisol-chehumar/thinking-like` to choose agents and skills interactively. For Freehand, use the project-level Universal target.

- **One companion:** Install just its `think-like-*` skill and use it directly, for example `/think-like-jobs Help me simplify signup.`
- **Automatic selection:** Install [thinking-like](skills/thinking-like/SKILL.md) alongside one or more companions.
- **Group discussion:** Install [roundtable](skills/roundtable/SKILL.md) alongside at least two companions.

</details>

## Choose a companion

You can talk about work, a side project, or an everyday decision. Here’s a starting point for each companion. Click a name to see the methods and sources behind it.

| Companion | Good for | Try this in chat |
|---|---|---|
| [Charlie Munger](skills/think-like-munger/profile.json) | Spotting unintended consequences | `/thinking-like Charlie, should I pay my daughter for every book she finishes?` |
| [Steve Jobs](skills/think-like-jobs/profile.json) | Simplifying something without losing what people love | `/thinking-like Jobs, our signup takes six steps. Which could we cut?` |
| [Paul Graham](skills/think-like-graham/profile.json) | Finding out whether people really want an idea | `/thinking-like Graham, friends love my app idea. How can I test it before I build it?` |

Not sure where to start? Try `/thinking-like Charlie` or ask `/thinking-like Who is available?` to see your full list. You can also bring a proposal:

```text
/thinking-like Jobs, read @design.md and challenge our signup flow.
```

If your agent can’t open the file, paste the relevant passage into chat.

## Practice a decision

In a normal conversation, your companion offers a view first. Add `--practice` when you want to **try the reasoning yourself before hearing advice**. It works with `/thinking-like` or any solo companion.

```text
/thinking-like Charlie --practice Should I pay my daughter for every book she finishes?
```

> **Charlie** — What would you do today, and why?
>
> **You** — I’d try it. I want her to spend more time reading.
>
> **Charlie** — If she wanted to earn the most money in an hour, which books would she pick?
>
> **You** — The shortest ones. She could finish more books and spend less time reading.

From there, you decide how to check your concern and whether to change your plan. Then you put the lesson into your own words. You might ask, **“Could someone earn more of the reward while doing less of what I care about?”**

Next, your companion might ask how you’d reward a support team for closing tickets. You try the new case, then get feedback and a next step for your original decision. The goal is to remember that question the next time you’re setting a target, even when you’re on your own.

Practice lasts one decision. Say **“Stop practice”** to return to conversation or **“Give me your assessment now”** to get advice right away.

## Compare perspectives

Three customers ask for custom dashboards. Should you build a dashboard designer, or would one good report do the job?

```text
/roundtable graham jobs: Three customers want custom dashboards. What should we build?
```

![Graham asks who makes reports by hand. Jobs asks whether one view could work for all three customers.](docs/images/roundtable.svg)

You can name two to four companions or let `/roundtable` choose. One facilitator asks one question at a time. Here, that might be **“Can you show me the last report each customer built?”**

If the reports look alike, try a single shared view first. If each customer spends hours combining different data, test a customizable prototype with them.

Ask for a summary to get a recommendation, what’s still in dispute, and what evidence would change the decision.

## Create a companion

Have someone else in mind? [Distill](skills/distill/SKILL.md) researches a person’s public work and turns their recurring ways of solving problems into a companion you can talk to.

```text
/distill Ada Lovelace --focus analogies
```

Give Distill a name and an optional focus. If it needs more evidence, it’ll ask you for sources. You’ll need Blood 0.0.25 only to create or update a companion. Chat, Practice, and Roundtable work without it.

## Update a companion

Found an interview that changes how you read Charlie? Share it in chat to discuss it. That alone won’t change the companion. To propose a lasting [update](skills/distill/update.md), use:

```text
/distill Charlie Munger --update @interview.txt
```

You can also share an article URL or paste a book excerpt with the edition, chapter, page, and publisher link. If the agent can’t read the source, it’ll ask for the relevant passage.

Distill shows the evidence, proposed edits, and a sample reply before asking for approval. One interview can refine an existing idea. A new method needs two distinct works, including a primary source. Only the approved local profile changes. Keep a copy under version control if you plan to reinstall.

## Agent compatibility

The examples in this guide use slash commands. Use the same skill names with your agent’s own controls.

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

## Privacy and limits

- Conversations run in English. The skills don’t save your discussions, history, or preferences. Your AI agent’s own chat retention settings still apply.
- A companion can miss context or misinterpret a source. Ask for the evidence and check it before acting. Explore the [example decisions and conversation checks](evals/README.md).

## A note from the creator

Thinking Like is my first public AI skill project. I wanted a place to talk through a decision without having to know where to start. My hope is that you leave with a question you’ll remember to ask yourself next time.

## Credit

[Huashu’s Nuwa](https://github.com/alchaincyf/nuwa-skill) inspired this project. Thinking Like is independent and is not endorsed by the people featured here.
