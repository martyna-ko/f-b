# Case study — summary

The full case study (process, decisions, lessons, agent roadmap) is a living document: **[Find Balans — AI-native design system and website (case study)](https://claude.ai/artifact/KmCa3kkeSL6dShGZ2gwHMo)**.

## In one paragraph

In a few working days, Martyna Kotynia (UX lead, product owner and the only approver) built an AI-native design system and a bilingual website for her movement studio, with Claude as an AI engineering partner. Everything — rules, tokens, content, components — is readable by people and by AI agents, and the important rules are enforced by tools, not just written down. Claude drafted, checked and opened pull requests; every merge was a human decision.

## Results

| Outcome                                              | Number                                                            |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| Pull requests reviewed and merged by a human         | 11                                                                |
| Design token tiers (W3C DTCG)                        | primitive, semantic, component                                    |
| React components documented in Storybook             | 9                                                                 |
| Pages, each in English and Polish                    | 8 + 404                                                           |
| Automated tests on every pull request                | 51                                                                |
| Accessibility violations (axe, WCAG 2.2 AA, 18 URLs) | 0                                                                 |
| Lighthouse mobile, Home                              | Performance 95 · Accessibility 100 · Best practices 100 · SEO 100 |

## Where to look in the repo

| Topic                      | Location                                       |
| -------------------------- | ---------------------------------------------- |
| Rules for AI agents        | [`AGENTS.md`](../../AGENTS.md)                 |
| Architecture decisions     | [`docs/adr/`](../adr/)                         |
| Site map and user journeys | [`docs/ia/`](../ia/)                           |
| Design tokens              | [`tokens/`](../../tokens/)                     |
| Content and its schema     | [`content/`](../../content/)                   |
| AI image prompts and rules | [`docs/images/README.md`](../images/README.md) |
| QA results                 | [`docs/qa/`](../qa/)                           |
