# RipClip for Gemini CLI

[![RipClip MCP connector](https://glama.ai/mcp/connectors/org.ripclip/ripclip/badges/score.svg)](https://glama.ai/mcp/connectors/org.ripclip/ripclip)

RipClip turns long videos (Kick and Twitch streams, YouTube, TikTok and X videos, podcasts, video links) into captioned vertical clips, edits them, saves post drafts for TikTok, YouTube Shorts, Instagram Reels, Facebook, Threads and Bluesky, and tracks how the posts do. This extension connects Gemini CLI to a RipClip account so all of that works from the terminal.

## Install

```
gemini extensions install https://github.com/RipClipDev/ripclip-gemini
```

Then ask Gemini to use RipClip, for example "turn my latest Twitch stream into short clips". The first call opens a browser to sign in to RipClip and approve its permissions and a monthly Horizon Unit limit (`/mcp auth ripclip` does it again).

## What is inside

- `gemini-extension.json`: one remote MCP server, `https://ripclip.org/mcp/` (streamable HTTP, OAuth sign-in).
- `GEMINI.md`: the rules Gemini follows with RipClip (permission for videos, cost approval, drafts unless the user confirms scheduling).
- `skills/`: clip videos, edit clips, looks and templates, post clips, track posts.
- `commands/ripclip/`: typed shortcuts such as `/ripclip:clip-my-stream`, `/ripclip:edit-my-clip`, `/ripclip:plan-my-week` and `/ripclip:how-are-my-posts-doing`.

## Guides

- [RipClip's MCP server: all 69 tools and how it compares](https://ripclip.org/mcp)
- [Clip a stream from its link](https://ripclip.org/clip-stream-from-link)
- [Can ChatGPT edit video?](https://ripclip.org/can-chatgpt-edit-video) (the same works in Gemini through this extension)
- [Clip for a clipping campaign with AI](https://ripclip.org/clip-for-campaign-with-ai)
- [A !clip command for Twitch and Kick chat](https://ripclip.org/twitch-kick-clip-command), and how it compares with a [Kick clip bot](https://ripclip.org/kick-clip-bot) or [Nightbot and StreamElements](https://ripclip.org/nightbot-clip-command)
- [Post clips to TikTok, Shorts and Reels](https://ripclip.org/post-clips-to-tiktok-shorts-reels)
- [Track video views across platforms](https://ripclip.org/track-video-views-across-platforms)
- [Tools for clipping agencies](https://ripclip.org/clipping-agency-tools)
- [Whop clipping guide](https://ripclip.org/whop-clipping-guide)

## Data handling

The extension talks to one place: RipClip's server at `https://ripclip.org/mcp/`, over a sign-in you approve (OAuth). It contains no programs and no other network destinations. RipClip saves drafts and never posts on its own: it schedules a post only if you allowed that when connecting and confirmed that exact post in the chat. Work that uses Horizon Units is quoted first and runs only after you approve it.

- Documentation: https://ripclip.org/ai-assistants
- Privacy: https://ripclip.org/privacy
- Terms: https://ripclip.org/terms
- Support: https://ripclip.org/support (support@ripclip.org)

MIT licensed (LICENSE). The RipClip name and logo are trademarks of RipClip and are not covered by that licence.
