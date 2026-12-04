# SocialTap Agent Skills

SocialTap is the social media scraper API for developers and AI agents. Send a public link, a handle or a search and get live data back in one schema. Failed requests are free.

These skills teach your coding agent when to use SocialTap and how to call it. The `socialtap` skill covers the API and every endpoint; each of the others does one job end to end, from the calls to the finished result. They work in Claude Code, Codex, Grok Build (formerly Cursor) and any agent that loads skills (SKILL.md).

## Install

```sh
npx skills add SocialTapDev/skills
```

Add `--skill socialtap` for the `socialtap` skill alone.

Or run `npx socialtap init`: it installs the `socialtap` skill and connects the SocialTap MCP server to your coding agents.

## Skills

| Skill | What it does |
| --- | --- |
| [socialtap](skills/socialtap/SKILL.md) | Get live public social media data with the SocialTap API: posts, profiles, comments, transcripts, ads, hashtags, web results, playlists, products, engagement stats, communities, albums, jobs, repositories, events, issues, places, reviews, suggestions, livestreams, wiki pages, activity, downloads, podcasts, sounds, topics, trends and more from TikTok, Instagram, Facebook, YouTube, Reddit, Threads, GitHub, LinkedIn, X, Spotify, Hacker News, Amazon, Apple Music, Fandom, Pinterest, Cosmos, Google Maps, Rumble, Bluesky, Twitch, Telegram, TikTok Shop, Kwai, Snapchat, SoundCloud, Truth Social, Kick, Apple Podcasts, Komi, Lnk.Bio, Linkme, Linktree, Pillar, Yelp, TikTok Ad Library, Facebook Ad Library, Facebook Events, Facebook Marketplace, Google Ads Transparency Center and LinkedIn Ad Library. One API key, one schema per kind of data, and you pay only for successful requests. Use when the user asks to get, scrape, search, download or analyze public data from any of these platforms, or to build code that does. |
| [socialtap-ad-monitoring](skills/socialtap-ad-monitoring/SKILL.md) | See what competitors advertise on Meta, TikTok and Google: the offers they repeat, the creatives they keep running and what changed since you last looked. Use when the user asks what competitors advertise, wants an ad intelligence or competitor ads report, or asks about ads in Meta's, TikTok's or Google's ad libraries. Delivers a report per competitor, with each ad's link. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-creator-discovery](skills/socialtap-creator-discovery/SKILL.md) | Find creators in a niche across TikTok, Instagram and Threads, then enrich each one with their audience, engagement rate and links. Use when the user wants to find influencers or creators in a niche, build a creator shortlist or source creators for a campaign. Delivers one table of creators with their audience size, engagement rate and links, ranked by fit. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-analytics-dashboard](skills/socialtap-analytics-dashboard/SKILL.md) | Track any public TikTok, Instagram or YouTube account in your own dashboard: follower growth, engagement rate and each new post's numbers. Use when the user wants to track public TikTok, Instagram or YouTube accounts in their own app: follower growth, engagement rate or post performance over time. Delivers the scheduled fetch, the stored snapshots and the charts. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-video-intelligence](skills/socialtap-video-intelligence/SKILL.md) | Turn public YouTube, TikTok and Instagram videos into text your AI can use: timestamped transcripts, the comments and each video's details. Use when the user wants to summarize or analyze public YouTube, TikTok or Instagram videos, or give an AI model their transcripts and comments. Delivers a pipeline that turns a video link into a timestamped summary, the claims it makes and the audience's reaction. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-brand-monitoring](skills/socialtap-brand-monitoring/SKILL.md) | Catch what people say about a brand across TikTok, Instagram, Threads, Reddit and Rumble: new mentions, their sentiment and the posts spreading fastest. Use when the user wants to monitor mentions of a brand or product on social media, set up social listening or catch complaints early. Delivers a recurring report of new mentions with their links, sentiment and what needs a reply. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-creator-vetting](skills/socialtap-creator-vetting/SKILL.md) | Before a sponsorship or a collaboration, see who a creator is, what they post and how their audience responds on TikTok, Instagram and YouTube. Use when the user wants to vet, audit or check an influencer or creator before a sponsorship: real engagement, fake followers, brand safety or past sponsorships. Delivers a vetting report with a recommendation. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-clipper-payouts](skills/socialtap-clipper-payouts/SKILL.md) | Pay clippers and creators on results: read the live view count of each submitted video on TikTok, Instagram, YouTube, Facebook and Rumble. Use when the user runs a clipping or creator campaign and needs to track the views of submitted videos or pay creators per view. Delivers view tracking that stores dated readings and works out each payout. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-link-in-bio](skills/socialtap-link-in-bio/SKILL.md) | Fill in a user's page at sign-up: paste a handle and get their picture, bio, links and latest posts from TikTok, Instagram, YouTube or Threads. Use when the user builds a link-in-bio page, creator profile or media kit tool and wants to prefill a user's page from their social accounts. Delivers the sign-up step that fetches their profiles and recent posts and fills in the page. Gets the data from the SocialTap API or its MCP tools. |
| [socialtap-reddit-monitoring](skills/socialtap-reddit-monitoring/SKILL.md) | Watch Reddit for a brand, a product or a problem people want solved: new posts and comments that mention it, the subreddits they're in and how they're voted. Use when the user wants to watch Reddit for mentions of a brand, a product or a problem, find threads worth answering or find leads on Reddit. Delivers one table of matches with their links, the ones that need an answer first. Gets the data from the SocialTap API or its MCP tools. |

## More

- Get an API key: [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-skills)
- Docs for agents: https://socialtap.dev/llms.txt
- The same skills on the site: https://socialtap.dev/.well-known/agent-skills/index.json (the `socialtap` skill: https://socialtap.dev/.well-known/agent-skills/socialtap/SKILL.md)
- MCP server: https://github.com/SocialTapDev/socialtap-mcp
- SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node) · [Python](https://github.com/SocialTapDev/socialtap-python) · [Go](https://github.com/SocialTapDev/socialtap-go)

---

This repository is generated from the SocialTap catalog. Questions: support@socialtap.dev.
