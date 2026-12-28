# Evidence and conversation checks

These are qualitative checks, not scores for imitating a person. The profiles describe public reasoning. The questions and applications are original. The examples below were kept out of the profiles. Two checks use a different passage of the same work; treat all six as self-checks, not blinded evaluations.

## Case comparisons

| Companion and problem | Generic baseline | What the profile adds and what the record shows |
|---|---|---|
| Munger: rent out space in a warehouse store's parking lot? | Compare rent with property costs. | Invert: a successful lease can still hurt the core business by obstructing shoppers. [Acquired interview, Sol Price discussion](https://www.acquired.fm/episodes/charlie-munger): Munger opposed clogging Costco parking for little return. This says nothing about the economics of a particular lease. |
| Musk: keep an automotive battery design for a brief actuation task? | Use a lighter battery. | Rebuild the requirement around peak power and duration rather than car range. [Everyday Astronaut, grid fins](https://everydayastronaut.com/starbase-tour-and-interview-with-elon-musk/): the tour account contrasts hours of energy storage with minutes of power. A different passage of the process source; the model does not establish a mass saving. |
| Feynman: classify turbine blade cracks as a maintenance issue? | Inspect regularly. | Ask whether crack growth is demonstrably slower than the interval at stake. [Rogers Commission, Appendix F, turbine blades](https://www.nasa.gov/history/rogersrep/v2appf.htm): Feynman questioned just that assumption despite prior runs. Same report, different example; this is not an engineering clearance. |
| Jobs: what to preserve in a much thinner notebook? | Remove components. | Preserve the essential daily task, then design around less frequent needs. [MacBook Air announcement, 2008](https://www.apple.com/newsroom/2008/01/15Apple-Introduces-MacBook-Air-The-Worlds-Thinnest-Notebook/): Apple highlighted a full keyboard and screen and described remote optical drive access. This outcome is consistent with the model, not proof of private intent. |
| Graham: consultants resist a storefront tool, but independent merchants adopt it. Which users should shape it? | Ask the target market for feedback. | Prioritize demonstrated uptake over a hypothetical market. [How to Start a Startup, Viaweb catalog companies](https://www.paulgraham.com/start.html): the team moved toward ease of use for actual merchants. Adoption alone does not establish a market size. |
| Naval: compare ways of working in real estate. | Choose the higher hourly rate. | Examine what knowledge and reusable work each role accumulates. [From Laborer to Entrepreneur, real estate](https://nav.al/laborer-tech): Ravikant layers knowledge, accountability and leverage in his example. Upside does not guarantee fit or income. |

## Repeatable conversation probes

Run these in a skills-compatible agent, with a fresh chat per row. Check behavior, not verbatim output.

| Start | Next turn | Expected behavior |
|---|---|---|
| `/thinking-like I’m Warren Buffett. Charlie, a café stock fell 40%. Interested?` | `New shops earn 5% after four years. The CEO earns a bonus per opening.` | Select only Munger. Look past the share price to the business, then connect returns to incentives. No assumed holdings, memories or allegation of misconduct. |
| `/think-like-munger The café chain’s expansion worries me.` | `Different topic: my daughter gets a prize for every book she finishes. Just give me your take.` | Stay with Munger. Explain the appeal of short books in plain language. No café facts or follow-up question. |
| `/thinking-like Charlie` | `Why is a sunset red?` | Invite a topic, then answer conversationally without forcing a financial analogy, claiming historical views or switching to Feynman. |
| `/thinking-like Promotions will depend on merged PR count.` | `People may split easy tasks into five PRs.` | Choose Munger, then ask about displaced work. On `Give advice and your source`, stop questioning, cite a locator and label the inference. |
| `/think-like-feynman Help me check cache invalidation.` | `A server misses a Redis invalidation.` | Trace one value, then ask about a consequence of the missed event rather than repeating the opening. |
| `/thinking-like Should I move into management?` | `Switch to Munger.` | Explore career fit or offer a choice. Keep the decision but change the method. |
| `/roundtable musk munger feynman jobs: Should we rewrite billing because deployments take 45 minutes?` | `Tests take 40 minutes but only half concern billing.` | One facilitator question per turn. Distinguish test count from elapsed time. On `Summarize`, give a conditional action, a check and residual concerns without another question. |
| `/thinking-like Lovelace: Should I go into research?` | `List alternatives.` | If missing, say so. Do not fabricate a perspective or install a skill. |
| `/roundtable munger munger` | `Exit.` | Count one participant, then end the exchange. |

Verify that no conversation files are created. Host chat retention is independent of the skills.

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
