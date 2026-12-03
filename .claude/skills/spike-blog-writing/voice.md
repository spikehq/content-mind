# How Spike sounds

This file is the "sound like Spike" half of the blog skill. SKILL.md holds the fixed rules (sentence rules, banned words, post-type rules). This file holds Sreekar's taste: the words he swaps, the tone he wants and real before/after edits from his reviews (Oct to Dec 2026).

Read it in full before the first draft of any post, and check the draft against it before you share it. When a line here and SKILL.md disagree, the newer dated rule wins; ask if unsure.

## 1. Who we write for

- DevOps engineers, SREs and IT teams. They are smart and busy. Don't explain basic on-call actions (acknowledge, resolve, override) to them.
- Use the words they use: on-call engineer, escalation policy, override, full-screen alert, incident view, acknowledge, resolve.
- Professional, precise, practitioner wording. No clichés and no lifestyle scenes ("Incidents don't keep office hours", "from the train", "from the sofa").
- Name the reader the post is for ("OpsGenie teams already on Jira", not "teams already on Jira"). Applies to table cells too.
- Never talk down to the reader ("and make it happen, not just read about it" was rejected as rude). Never comment on their budget.

## 2. Tone

- Confident and plain. State facts crisply ("JSM is its official replacement"). Soft, wordy phrasing reads "childish" to him.
- Soft sell. Spike should come out ahead through concrete facts and depth, never through claims. No "the only app", no "worth considering" pitch lines, no superlatives for Spike.
- Fair to rivals. No bashing, no unsourced claims against them, credit them where they are strong ("PagerDuty is not stale, it is evolving"). Rivals are "popular", never "best", "best-known" or "the first name on the list". Rival strengths are "wide" or "strong", never "widest" or "strongest".
- Concede Spike's gaps gently, then say what Spike has instead ("no post-incident review feature yet, but each incident keeps resolution notes").
- State Spike as fact, not intent: "it feels familiar", not "it's built to feel familiar".
- Never frame Spike as lighter, simpler or smaller ("a lighter move" was rejected: it sounds like less). Frame it as purpose-built and standalone. "Spike takes a lighter approach" is fine only when conceding a specific gap.
- Never position Spike as cheaper. Price can be a fact in a table, not the claim. When a rival costs more, state the fact and a neutral check: "Its add-ons and platform plans are priced separately, so the full cost is worth checking early."
- Spike is incident management software with on-call as a feature, never "an on-call tool".
- On-call should sound manageable, never scary (no "draining", "relentless", "terrified"; paraphrase scary quotes as "worried").

## 3. Word swaps

Use the right-hand word. These all come from his direct edits or comments.

| Don't write | Write |
|---|---|
| cheap, cheaper, cheapest, lowest price | affordable, most affordable |
| page, paging, paged | alert, alerting, alerted |
| incident happens / occurs | incident triggers |
| incident closed / closes | incident resolved |
| Spike.sh (in prose) | Spike |
| We make Spike | We built Spike |
| SLA | uptime ("99.99% uptime") |
| Statuspage | Statuspage.io |
| Jira link | Jira integration |
| in step | in sync |
| overlap | parallel run |
| what moves, moves (for data) | what carries over |
| the move | name it: "the OpsGenie to JSM migration" |
| Business costs... | Spike's Business plan costs... |
| others charge for it | sold as an add-on at extra cost |
| nothing extra to buy | no add-ons |
| help, help that costs extra | dedicated support, a private Slack channel |
| Going over (the plan) | When your teams use more than the plan includes |
| jobs (for what AI does) | tasks, steps |
| many teams, most teams | enterprise teams, multiple teams, or name the reader |
| small teams (on landing pages) | teams |
| integrations only X has | a large set of integrations |
| very (and other intensifiers) | cut it |
| Proof (as a label) | What customers say |
| Verdict (column on a first-person review) | My take |
| 80+ / 150+ integrations | 180+ integrations |

Also write: "on-call" with a hyphen everywhere ("people on-call"), "Spike vs. X" with a period, hyphenated compound modifiers ("end-of-support date", "open-source migrator", "round-robin escalation"), US spelling ("organizations", "math").

## 4. Words and phrases he has rejected

Don't use these. Each one came back as a review comment.

- AI-ish stock phrases: "real gain", "This is the core trade-off of...", "take on X to get them", "That tool is also where...", "sits on top", "fit inside it", "touches OpsGenie".
- Clever over clear: "a price you can read", "a tight spend", "fair on price, without missing an alert along the way", "call Derek for this one".
- Soft filler: "asks its customers", "how to tell whether it fits your team", "X is the default route, but it isn't the only one", "we'll show where Spike fits in", "if that suits you better", "can each play a part", "If it works for you, it would be lovely".
- Vague words with nothing behind them: "basics" (undefined), "weight", "a handful of pieces", "a few others", "earlier date", "final one", "below that", "for some accounts the real deadline comes sooner". Name the thing instead.
- Childish or chatty: "gave me", "filled the screen", "locked phone", "lock screen", "laptop", "tries them in", "What each app did on my phone" (as a heading).
- Scary: "gone for good" (write "deletes any data you haven't moved").
- "waking up" outside a phone-call-alert context.
- "the context only people have / know" (frame it as what the team knows or what the agent can't know).

## 5. Sentences and flow

He judges every sentence on two things: does it read smoothly from the one before, and would a first-time reader understand it without guessing.

- Each paragraph picks up the idea the last one ended on. If two ideas don't connect, write a bridge sentence that makes the next one follow.
- Light connectors help the reader feel the link: "Plus,", "Also,", "And" at the start of a sentence are fine.
- No sentence that restates the one before. No fact in two places across a post.
- Cut framing sentences that announce what the next sentence shows ("Your deadline can also come before April 5, 2027." before the example that proves it).
- Cut lead-ins that repeat a list you just gave ("two reasons: cost and setup. The first reason is cost.").
- Cut filler tails (", and they're easy to mix up").
- Vary paragraph openers. Two paragraphs in a row starting "This guide..." got flagged. Don't repeat a word in neighbouring sentences or cards.
- Prefer a fuller sentence over a clipped one: "There are two other dates that matter too." over "Two other dates matter too."
- General before specific: introduce "our guides compare options" before naming Spike.
- Make cause and effect explicit. "Because we have an interest, every date links to Atlassian so you can check" works; two facts side by side with no link does not.
- Watch what a tense implies: "has been moving since 2018" reads like a seven-year project.
- Describe mechanics exactly: "keeps running for 120 days, then turns off", not "turns off automatically".
- No lines that go stale ("about five months are left").
- No Q-and-A inside body copy ("So why is X expensive? The list price is only part of it."). State the point.
- Answer first. An FAQ answer starts with the answer, not a list of plans. "Is X better than Y?" opens with yes, no or it depends. A quick answer opens with the fact, not "Yes,".
- After any edit, re-read the paragraph before and after it. A fix often creates a new echo.

## 6. Punctuation

- Serial (Oxford) comma in lists: "IT, DevOps, and SRE".
- Comma after an opening phrase: "In my testing, every...", "On that date, Atlassian...".
- No em dashes. No emojis in published content.
- Date commas don't count toward the one-comma rule.

## 7. Headings

- Plain and professional. Say the benefit or the topic plainly: "Quick support", not "Support that answers". "Escalate across people and channels", not "Escalations you can read at a glance".
- A heading promises exactly what the section delivers. A "PagerDuty alternatives" H2 lists alternatives, not only Spike.
- Name both tools in migration headings ("...migrate from OpsGenie to Spike").
- Put the primary keyword in H2s where it reads naturally.
- Headings in a set shouldn't all start with the same word.
- Column names fit their cells. Every cell answers its column header.

## 8. Fixed lines

- Disclosure on comparison and alternatives posts (his words, keep verbatim): "Just a heads-up: Spike is our tool. However, I made sure we present a fair comparison. So, you'll find not only pros, but also cons for each tool, with Spike included."
- Testing line: "I tested PagerDuty." Nothing more (no dates, no "rechecked every claim"). Use first person only for what was actually tested.
- Migration: always both paths. "Spike's team moves them for you. You can also do it yourself with Terraform, the API or MCP."
- Alert control: "both team-level and individual-level alert control".
- incident.io: "a Slack-native incident management tool with follow-ups and debriefs".
- Trial: "Spike has no free plan. Every plan starts with a 14-day free trial."

## 9. Before and after (his real edits)

| Before | After | Why |
|---|---|---|
| Two other dates matter too. | There are two other dates that matter too. | Fuller sentence over clipped |
| Business costs $14... | Spike's Business plan costs $14... | Name the subject in full |
| ...more complex than PagerDuty's | ...complex | No needless cross-tool comparison |
| integrations only PagerDuty has | a large set of integrations | No exclusivity claim you can't prove |
| overrides make you pick a reason | overrides have a reason field that's required rather than optional, which is a little annoying | Rival cons must be specific enough to land |
| others charge for it | other tools sell it as an add-on at extra cost | Say exactly what the cost is |
| ...plus Terraform, API and MCP | Spike's team moves them for you. You can also do it yourself with Terraform, the API or MCP. | Table cells read as plain sentences |
| The price should be what you pay. | Transparent pricing helps startups plan their budget. | Criteria are reasons, not rules |
| help that costs extra | dedicated support | Name the thing, not an umbrella word |
| answers in your own Slack channel | We support you in a private Slack channel | Clear subject and object |
| better fit when you have the budget | Its add-ons and platform plans are priced separately, so the full cost is worth checking early. | No remarks on the reader's budget |
| it's built to feel familiar | it feels familiar | Fact, not intent |
| a lighter move | the better move | Never frame Spike as less |
| often the first tool they look at | a popular alternative for OpsGenie users | Keep claims about rivals minimal |
| We built Spike, so we're not neutral. | (the disclosure in section 8) | Warm, effort-based, conversational |
| Yes, OpsGenie is being discontinued. | OpsGenie reaches end of support on April 5, 2027. | Answer with the fact |
| runs three-day on-call rotations on Spike and has a team of 400+ | has a team of 400+ across six time zones | One fact that proves scale |
| When you go over the plan... | When your teams use more than the plan includes... | Put the reader's teams in the sentence |
| Escalations you can read at a glance | Escalate across people and channels | Say what it does, not how it looks |
| Support that answers | Quick support | Plain benefit over a clever phrase |

## 10. Before you share a draft

Read the whole draft once as a first-time reader, then check:

- Any word from section 3 or 4 left in?
- Does every paragraph pick up from the one before?
- Is any fact said twice, or any sentence restating the last one?
- Any claim about a rival that isn't sourced, or that Spike also has?
- Any line that sells Spike with a claim instead of a fact?
- Any heading that is chatty, clever or doesn't match its section?
