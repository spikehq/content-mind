---
name: spike-blog-writing
description: Writing guidelines for Spike blog posts. Use whenever you write or rewrite blog copy for Spike (blog.spike.sh, spike.sh/blog), including section rewrites, intros, TL;DRs, FAQs and CTAs. Covers tone, sentence rules, banned words and phrases, and hedging language.
---

# Spike blog writing guidelines

Apply these rules every time you write or rewrite blog copy for Spike. Before the first draft, read `voice.md` (next to this file) in full: it holds the tone, word swaps and before/after edits that make copy sound like Spike. Check the draft against its checklist (section 10) before you show it.

These rules are a direction, not a law. You can break one when it makes sense, for example when a rule would make a sentence awkward or hurt clarity. When you break a rule on purpose, say which one and why when you show the draft.

## Voice

- Write plain-language points that feel human, not templated.
- Use a UK-style softer tone with hedging language. Suggest, don't instruct.
- Favour everyday verbs ("use", "test", "measure") over abstract nouns ("utilization", "implementation").
- Keep on-call sounding manageable, not scary (see word choices below).

## Sentence rules

- Use as few dependent clauses as you can. Break a long thought into two sentences.
- Use no more than one comma in a sentence. The exception is a list of items inside a sentence.
- Vary sentence length. Mix short (not very short) statements with longer ones. Avoid strings of short, choppy sentences that read like bullet points. Keep every sentence neither too short nor too long.
- Avoid excessive present-continuous tense (-ing words).
- Avoid em dashes completely.
- Avoid instructional language.
  - Bad: "Start with a 2-day rotation."
  - Good: "A 2-day rotation is a good place to start."

## Formatting

- Skip bracketed citations and rigid numbering.
- When you list items, use simple dashes or bullets.

## Banned words and phrases

- Never use: ensure, enhance, leverage, utilize, or any variation of them (ensures, ensuring, enhanced, leveraging, utilizes and so on).
- Never use: "tends".
- Never use: "for example" and "imagine".
- Never use: "most teams", "many teams", "some teams". This also means "most teams prefer" and "many teams prefer" are out, even though they sound like hedges.
- Use "incident triggers" instead of "incident happens" or "incident occurs".

## Word choices around on-call

Do not use negative, scary words such as "draining" or "relentless". They make on-call sound frightening, and we don't want that. Use subtler words such as "overwhelming" instead.

## Hedging language

Use phrases like these to soften instructions and claims:

- probably
- often helps
- consider
- you'll find suggestions on
- it can be helpful
- good luck
- go ahead and try it out
- usually works best
- it can be useful to

Vary them. Do not repeat the same hedging expression more than once in one article.

## Spike house rules (from the SEO workspace)

- Use "alert" and "alerting", not "page" or "paging".
- Write "Spike", not "Spike.sh", in prose.
- The content writer is Khushi (spell it exactly).

## Comparison and vs posts (from Sreekar's reviews)

- Write for startups and enterprise alike. Compare access control (SSO, roles, teams, audit logs, history), security, and support with the rival, not only features and price.
- Use published customer story quotes verbatim, with name, role, and company, linked to the story. Put each one after the claim it proves. Don't list customer names to show scale.
- Open with a "Quick answer" H2 in prose: one paragraph on what each tool is, one on when to pick each and why. Then a divider, a short stakes line with the disclosure, and the comparison table. No TL;DR and no bulleted picks.
- Give both tools equal weight: the same format and about the same number of lines.
- Don't repeat a word in sentences that sit next to each other (such as "comparison").
- Order sections the way a reader sizes up: small-team pricing first, then what larger teams need. Don't jump from enterprise back to small-team numbers.
- Use a quote only when it adds something the copy doesn't already say.
- Keep the tone toward the rival and the reader respectful. Don't comment on the reader's budget. When cost matters, state it as a fact and follow it with a neutral check, like "Its add-ons and platform plans are priced separately, so the full cost is worth checking early."
- Keep numbers out of the intro picks paragraph. Counts belong in the table.
- Bold about 7 whole key sentences: Spike strengths and rival drawbacks only. No bold on rival strengths, in tables, or in FAQ answers. In the Quick answer, bold the Spike definition line.
- Back every big claim with how it works before moving on. Define vague words ("basics") and drop vague phrases ("sits on top").
- Only claim a Spike strength the rival lacks. Check the rival's docs first.
- Admit gaps gently ("Spike takes a lighter approach"). When the rival is stronger, show what that strength costs too.
- Don't repeat Spike's own plan limits in body copy when the table already shows them.
- An FAQ answer starts with the answer to its question, not with a list of plans or features.
- Leave out weak social proof such as a low review count. The closing suggests considering Spike and doesn't tell the reader what to do.
- Check the changelog for recent updates to each feature you cover.
- Review posts (from the 2850 review): the disclosure is a short paragraph, not one line. Say you work at Spike and have a stake, then say you tested the tool and kept the review fair. A bare "I tested X." line reads as unclear.
- Name table columns for what the cells hold. If cells mix quality words and plan conditions ("Strong", "Add-on needed"), call the column "Our take", not "Verdict".
- Link every Reddit or forum quote to its thread.
- Don't claim the rival has something "only" it offers unless you can prove it. "A large set of integrations" beats "integrations only PagerDuty has".
- When conceding a Spike gap, say what Spike does have in its place ("no post-incident review feature yet, but each incident keeps resolution notes").
- In lists of alternatives, put Spike first. Call-to-action headings read "Try Spike", not just "Spike".
- On PagerDuty pages, don't bring OpsGenie into a quote or comparison unless the point needs it.
- Avoid a question followed by a flat answer ("So why is X expensive? The list price is only part of it."). State the point directly.


## Alternatives posts (from Sreekar's 2896 reviews, 2026-11-15)

- Before the first draft of any post, read voice.md in full (in Sreekar's SEO workspace, also read `sreekar preferences.md` for that post type), and run a first-time-reader pass on the opening (quick answer, TL;DR, intro) on top of the two self-check passes.
- Quick answer: lead with the recommendation ("Spike is the best PagerDuty alternative for most startups"), then the alternatives as natural "if you..." sentences. Never a list of "X suits..., Y suits...".
- TL;DR on an alternatives post is the summary table only. No bullet pointers, never bullets with bold side headers.
- Intro: two or three short paragraphs. No sentence that restates the one before. Plain words over clever phrases.
- Criteria are reasons, not rules. Never "the price should be..." or "a plan should...". Say why it helps the reader. Five criteria is the right number.
- Name add-ons plainly: "sold as an add-on at extra cost".
- Table cells read as plain sentences.
- Customer quotes only in Spike's own section, after the claim they prove. Don't say which rival a customer came from unless the post is about that rival.
- Spike's "where it falls short": real gaps stated gently, never a review quote that works against Spike.
- Startup posts never mention Spike's Enterprise-plan features (SSO and audit logs are Enterprise only).
- Alert control wording: "both team-level and individual-level alert control".
- Never credit a rival with something every tool has. Rival cons must be specific enough to land.
- Don't add a rival's lower price next to Spike's price claim. Say Spike is the most affordable in the table and let it be.
- Cut table footnotes and FAQ answers the reader doesn't need for the switch decision.
- Meta descriptions: always offer 5 options, short sentences, with a pick.
- Show a rival's add-on prices split ("$19 + $10 for on-call"), not summed, so the extra cost is visible.
- Reasons to leave an incumbent: lead with lasting pain (cost, feature bloat), not one-time setup effort.
- A "Spike vs. each alternative" section covers the alternatives only, never the incumbent the post is about. Link our own head-to-head posts (Spike vs incident.io, JSM vs Spike) inside the matching subsection.
- Tables must fit the blog's content column: at most 6 columns, short cells (one to three words), and no column where every row is the same. Check the live render in Chrome after publishing.
- A single long word ("Investigations") in a 6-column table can't wrap and adds a sideways scrollbar. Before publishing, keep words in narrow columns short or use a plainer label ("AI add-on"), and compare table scrollWidth to its container in Chrome.
- Describe incident.io as a Slack-native incident management tool with follow-ups and debriefs; don't lean on "postmortems" across the post.

## Enterprise posts (from Sreekar's PD enterprise alternatives review, 2026-11-16)

- Assume the reader buys each vendor's Enterprise plan. Never argue that a feature "needs Enterprise" or "sits on the top tier": for an enterprise buyer that's a "so what?". Compare what each Enterprise plan includes, what is still charged on top of it (credits, required services, AI add-ons, consulting), who does the move, alert control and support.
- Leave entry-plan prices out of enterprise posts unless they prove an enterprise-level point.
- Reasons to leave an incumbent must be pains an enterprise feels every year (unpredictable bill, help that costs extra), not one-time setup or paying for unused features.
- Migration: say Spike's team does the move, and that the API, Terraform and MCP server let a team run it themselves.
- Proof: quotes from large teams with enterprise stakes (Neat 400+, Sportskeeda 1000+, Thndr 200+). No growth/scale quotes, no small-team stories that read small.
- Quick answer on a long list post: pick + definition + one line. Per-tool fits go in the TL;DR table, not a run of if-sentences.
- Intro paragraphs must hand off to each other; a reader should feel the second follow from the first.
- Name support precisely ("dedicated support", "a private Slack channel"), never a soft word like "help".
- Disclosure template (Sreekar's own words, 2026-11-16): "Just a heads-up: Spike is our tool. However, I made sure we present a fair comparison. So, you'll find not only pros, but also cons for each tool, with Spike included."

## Two self-check passes before any draft goes out (Sreekar, 2026-11-13)

Sreekar: "one more check after writing the draft worked out really well. the post has fewer edits... we should continue doing this for the future posts." So every draft gets two full passes before he sees it, without him asking.

- Pass 1, right after writing: the voice.md checklist, the cluster's NARRATIVE locked lines (if it has one), and every price and plan claim against its source.
- Images: every screenshot in the docs style (macOS wallpaper, rounded card, tight zoom, orange #ff5a36 ring + label pill). Recipe (in Sreekar's SEO workspace): PagerDuty content/pagerduty-review-refresh/images/build.py. Never raw crops.
- Pass 2, a fresh read of the whole draft: re-read the rival's pricing table row by row for every plan-gate claim, recheck Spike pricing on both billing options, and look for overclaims, snark, lines that make Spike sound basic, vague words, repeated facts, and headings or column names that don't match their content.
- Tell him what each pass changed when you share the draft.

## Checklist before you show a draft

1. No em dashes anywhere.
2. No sentence has more than one comma (unless it is a list).
3. No banned words or phrases (ensure, enhance, leverage, utilize and variations; tends; for example; imagine; most/many/some teams).
4. No imperatives that read as instructions. Rephrase as a suggestion.
5. Few -ing words and few dependent clauses.
6. Sentence lengths vary, with no run of very short sentences.
7. Each hedging phrase appears at most once in the piece.
8. Lists use plain dashes or bullets. No bracketed citations.
9. No scary on-call words.
