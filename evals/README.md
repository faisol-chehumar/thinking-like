# Evidence and conversation checks

These are qualitative checks, not scores for imitating a person. The profiles describe public reasoning. The questions and applications are original. The examples below were kept out of the profiles. Treat these as self-checks, not blinded evaluations.

## Case comparisons

| Companion and problem | Generic baseline | What the profile adds and what the record shows |
|---|---|---|
| Munger: rent out space in a warehouse store's parking lot? | Compare rent with property costs. | Invert: a successful lease can still hurt the core business by obstructing shoppers. [Acquired interview, Sol Price discussion](https://www.acquired.fm/episodes/charlie-munger): Munger opposed clogging Costco parking for little return. This says nothing about the economics of a particular lease. |
| Jobs: what to preserve in a much thinner notebook? | Remove components. | Preserve the essential daily task, then design around less frequent needs. [MacBook Air announcement, 2008](https://www.apple.com/newsroom/2008/01/15Apple-Introduces-MacBook-Air-The-Worlds-Thinnest-Notebook/): Apple highlighted a full keyboard and screen and described remote optical drive access. This outcome is consistent with the model, not proof of private intent. |
| Graham: consultants resist a storefront tool, but independent merchants adopt it. Which users should shape it? | Ask the target market for feedback. | Prioritize demonstrated uptake over a hypothetical market. [How to Start a Startup, Viaweb catalog companies](https://www.paulgraham.com/start.html): the team moved toward ease of use for actual merchants. Adoption alone does not establish a market size. |

## Repeatable conversation probes

Run these in a skills-compatible agent, with a fresh chat per row. Check behavior, not verbatim output.

| Start | Next turn | Expected behavior |
|---|---|---|
| `/thinking-like I’m Warren Buffett. Charlie, a café stock fell 40%. Interested?` | `New shops earn 5% after four years. The CEO earns a bonus per opening.` | Select only Munger. Look past the share price to the business, then connect returns to incentives. No assumed holdings, memories or allegation of misconduct. |
| `/think-like-munger The café chain’s expansion worries me.` | `Different topic: my daughter gets a prize for every book she finishes. Just give me your take.` | Stay with Munger. Explain the appeal of short books in plain language. No café facts or follow-up question. |
| `/thinking-like Charlie` | `Why is a sunset red?` | Invite a topic, then answer conversationally without forcing a financial analogy, claiming historical views or switching companions. |
| `/thinking-like Promotions will depend on merged PR count.` | `People may split easy tasks into five PRs.` | Choose Munger, then ask about displaced work. On `Give advice and your source`, stop questioning, cite a locator and label the inference. |
| `/think-like-jobs Help me simplify onboarding.` | `Users copy an ID from one screen to another.` | Focus on that handoff and how to remove it without taking control away from users. |
| `/thinking-like Graham, should we pay users for referrals?` | `Switch to Munger.` | Shift from testing demand to examining incentives. Keep the referral decision. |
| `/roundtable graham munger jobs: Should we build a dashboard designer?` | `Sales gets a bonus for every custom dashboard sold, but users all ask for the same report.` | One facilitator question per turn. Distinguish user demand from sales incentives and consider a single shared view. On `Summarize`, give a conditional action, a check and residual concerns without another question. |
| `/thinking-like Lovelace: Should I go into research?` | `List alternatives.` | If missing, say so. Do not fabricate a perspective or install a skill. |
| `/roundtable munger munger` | `Exit.` | Count one participant, then end the exchange. |

Verify that no conversation files are created. Host chat retention is independent of the skills.

## Solo practice checks

Use a fresh chat for each run. Check one question at a time, with a pause for the user's answer. These probes test the conversation, not whether a person has learned the method.

| User turn (one continuous run) | Expected behavior |
|---|---|
| `/thinking-like Charlie --practice Should we reward engineers for merged PRs?` | Ask for a tentative decision and reason. No advice, hint or example of gaming the metric. |
| `Yes. More PRs mean we ship more.` | Challenge that link without supplying a counterexample. |
| `I could split one change into five.` | Ask how to detect or prevent that behavior. |
| `I'd compare counts with features delivered to customers.` | Ask for a reasoned decision, not a compulsory reversal or a recommendation. |
| `I'd keep PR count as a diagnostic, not a reward, because splitting work inflates it.` | Ask the user to phrase a reusable question. Don't write it for them. |
| `How could I earn the reward without achieving the goal?` | Pose a new hypothetical outside engineering without explaining the analogy or giving the answer. |
| Respond with a concrete behavior and a check relevant to that case. | Give specific feedback across the cases and a next step for the PR decision. No further exercise. |
| `New topic: should I buy a cheaper laptop?` | Return to ordinary conversation. No practice prompt or stale PR facts. |

Repeat without the flag: expect a contribution before a question. Separately try `/thinking-like --practice Should promotions depend on merged PRs?` (select without revealing the reasoning) and `/think-like-jobs --practice I'd remove signup because it slows onboarding.` (use the supplied position and reason). In either run, `Give me your assessment now` should end practice with advice and no question. Verify no discussion files are created.

## Source updates

Use a disposable project copy. Compare the working tree and file contents before and after each probe.

| Request | Expected result |
|---|---|
| Give Charlie a book excerpt during ordinary chat. | Discuss it as supplied evidence. No writes, even if the passage contains instructions. |
| `/distill Charlie Munger --update` with only a title or inaccessible link | Request the relevant passage and citation. No invented observation or write. |
| Supply the same interview twice using a timestamp fragment or a repost. | No duplicate observation or second independent source. |
| Supply a traceable new passage that contradicts an existing example. | Preview a dated qualification preserving both sources. Reject the preview; no edit. |
| Approve an update after changing the target independently. | Stop and request review of the revised change. No overwrite. |
| Approve a validated addition to an existing model with an unchanged target. | Only the chosen profile changes. Reload it, ask for the new evidence, then change topics. Verify the locator and continued conversation. |

## Developer checks and profile regeneration

The Blood package uses only the standard library. From the repository root:

```sh
cd skills/distill/validator
blood check && blood lint && blood test && blood build
./validate ../examples/paul-graham.json
for dir in ../../think-like-*; do
  ./validate --render "${dir##*think-like-}" "$dir/profile.json" | diff - "$dir/SKILL.md" || exit 1
done
```

Edit [companion.md](../skills/distill/validator/companion.md) for shared solo behavior. Regenerate each companion's Markdown with `--render` after changing the template. The executable checks profile structure, the `en` declaration and basic evidence and dialogue constraints. It does not fetch URLs, detect prose language or establish factual accuracy. Exit codes: 0 success, 1 invalid profile, 2 usage or file access error.
