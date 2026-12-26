# Athenous for LinkedIn Ads

LinkedIn ads: account review, lead quality, targeting review, ad copy and budget pacing. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of LinkedIn. LinkedIn does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my LinkedIn campaigns."
- "Are these leads worth what they cost?"
- "Is my audience too wide?"
- "Write three LinkedIn ads for finance directors."
- "Will we spend the monthly budget?"

## Skills

| Skill | What you get |
| --- | --- |
| `linkedin-ads-account-review` | Problems ranked by spend, and three next steps |
| `linkedin-ads-lead-quality` | Cost per qualified lead by campaign, and what to change |
| `linkedin-ads-targeting-review` | A cleaner audience with exclusions |
| `linkedin-ads-ad-copy` | Ads written for one role, in several angles |
| `linkedin-ads-budget-pacing` | Expected spend at month end and the fix |

## What you need

LinkedIn Campaign Manager exports (CSV or pasted tables). Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-linkedin-ads
/plugin install athenous-linkedin-ads@athenous-linkedin-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** job title and company breakdowns, lead form answers, Insight Tag status. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-linkedin-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
