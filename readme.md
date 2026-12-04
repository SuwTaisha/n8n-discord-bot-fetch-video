\# YouTube → Discord Notifier (n8n)



An n8n workflow that watches YouTube channels via RSS and posts a notification to a Discord channel, using a Discord Bot, whenever a new video is published.



This is an experimental mini project built to learn n8n.



\## Features



\- Follow multiple YouTube channels at once via RSS (no YouTube API key needed)

\- Only notify about videos published since the last polling interval

\- Send notifications through a Discord Bot (plain message or embed)

\- Show timestamps in Vietnam time (`Asia/Ho\_Chi\_Minh`)

\- Completely free when self-hosting n8n



\## Workflow Architecture



```

Schedule Trigger

&#x20;     │

&#x20;     ▼

Edit Fields        → builds a `urls` array with each channel's RSS URL

&#x20;     │

&#x20;     ▼

Split Out          → splits the array into one item per channel

&#x20;     │

&#x20;     ▼

RSS Read           → reads each channel's feed

&#x20;     │

&#x20;     ▼

If                 → keeps videos whose pubDate falls within the last interval

&#x20;     │ true

&#x20;     ▼

Send a message     → posts to a Discord channel (Discord Bot)

```



| Node | Purpose |

|---|---|

| Schedule Trigger | Runs the workflow periodically (e.g. every 5 minutes) |

| Edit Fields | Declares the list of RSS URLs |

| Split Out | Turns the URL list into separate items |

| RSS Read | Fetches the channel's recent videos |

| If | Filters new videos by publish time |

| Discord (Send a message) | Sends the notification to a channel |



\## Requirements



\- n8n (self-hosted with Node.js or Docker, or n8n Cloud)

\- A Discord server where you can invite a bot

\- A Discord Bot Token and a channel ID

\- The channel IDs of the YouTube channels you want to follow



\## Setup



\### 1. Run n8n



With Node.js:



```bash

npx n8n

```



Or with Docker:



```bash

docker run -it --rm -p 5678:5678 -v n8n\_data:/home/node/.n8n n8nio/n8n

```



Open http://localhost:5678.



\### 2. Get the RSS URL of a YouTube channel



A channel ID looks like `UCxxxxxxxxxxxxxxxxxxxxxx` (24 characters, starts with `UC`). To find it: open the channel, open its description, choose "Share channel", then "Copy channel ID".



RSS URL format:



```

https://www.youtube.com/feeds/videos.xml?channel\_id=UCxxxxxxxxxxxxxxxxxxxxxx

```



Paste the URL into a browser to check it. If you see XML, it works.



\### 3. Create a Discord Bot



1\. Go to https://discord.com/developers/applications and click \*\*New Application\*\*

2\. Open the \*\*Bot\*\* tab, click \*\*Reset Token\*\*, and copy the token (keep it secret)

3\. Open \*\*OAuth2 → URL Generator\*\*: select the `bot` scope and the `Send Messages` and `Embed Links` permissions

4\. Open the generated URL and invite the bot to your server

5\. Enable \*\*Developer Mode\*\* (User Settings → Advanced), right-click the target channel, and choose \*\*Copy Channel ID\*\*



\### 4. Configure the workflow in n8n



\*\*Schedule Trigger\*\*

\- Trigger Interval: Minutes, every 5 minutes



\*\*Edit Fields\*\*

\- Field `urls`, type Array:



```json

\[

&#x20; "https://www.youtube.com/feeds/videos.xml?channel\_id=UC\_CHANNEL\_1",

&#x20; "https://www.youtube.com/feeds/videos.xml?channel\_id=UC\_CHANNEL\_2"

]

```



\*\*Split Out\*\*

\- Fields To Split Out: `urls`



\*\*RSS Read\*\*

\- URL: `{{ $json.urls }}`



\*\*If\*\*

\- Condition type: Date \& Time

\- Value 1: `{{ $json.pubDate.toDateTime() }}`

\- Operation: is after

\- Value 2: `{{ $now.minus({ minutes: 5 }) }}`



> The filter window (5 minutes) must match the Schedule Trigger interval. If the window is wider than the interval, the same video will be sent more than once.



\*\*Discord (Send a message)\*\*

\- Credential: Bot Token

\- Resource: Message, Operation: Send

\- Send To: Channel, choose By ID and paste the channel ID



\### 5. Time zone



Open the workflow, go to \*\*Settings → Timezone\*\*, and select `Asia/Ho\_Chi\_Minh`.



\## Message Templates



\### Plain message



```

\# New video updated from {{ $json.author }}

{{ $json.title }}

{{ $json.link }}

{{ $json.pubDate.toDateTime().setZone('Asia/Ho\_Chi\_Minh').format('dd/MM/yyyy HH:mm') }}

```



\### Embed



In the Discord node, go to \*\*Add Option → Embeds\*\*:



| Field | Value |

|---|---|

| Author | `{{ $json.author }}` |

| Title | `{{ $json.title }}` |

| URL | `{{ $json.link }}` |

| Description | `🎬 A new video has just been published!` |

| Color | `#FF0000` |

| Image URL | `https://i.ytimg.com/vi/{{ $json.link.split('v=')\[1] }}/hqdefault.jpg` |

| Timestamp | `{{ $json.isoDate }}` |



To get Discord's inline video player, also put `{{ $json.link }}` in the Message field (the text outside the embed).



\## Preventing Duplicate Messages



If a video is sent twice, check the following in order:



1\. Whether the If node's filter window equals the Schedule interval

2\. Whether you clicked \*\*Execute workflow\*\* manually while the workflow was \*\*Active\*\*

3\. Whether two copies of the same workflow are Active (check the \*\*Executions\*\* tab)



The most reliable fix is to add a \*\*Remove Duplicates\*\* node between If and Discord:



\- Operation: Remove Items Processed in Previous Executions

\- Value to Dedupe On: `{{ $json.id }}`



\## Troubleshooting



| Symptom | Cause |

|---|---|

| Bot can't send messages | Bot not invited to the server, or missing Send Messages permission in the channel |

| `Missing Access` | Bot can't see the channel; check the channel permissions |

| RSS returns 404 | Wrong channel ID (it must be `UC...`, not an @handle) |

| No notifications | Workflow not Active, or no new video within the filter window |

| Duplicate messages | See "Preventing Duplicate Messages" |

| Embed image broken | Use `hqdefault.jpg` instead of `maxresdefault.jpg`. Shorts links (`/shorts/ID`) don't work with the `split('v=')` approach |



\## Operational Notes



\- Avoid very short Schedule intervals (e.g. 10 seconds). YouTube's RSS updates with a delay of a few minutes, and frequent requests can get you temporarily blocked. 5 to 15 minutes is a reasonable range.

\- n8n must be running for the workflow to poll. For 24/7 operation you need an always-on machine or a VPS.

\- Discord's upload limit for regular accounts is 20 MB (as of August 2026). Keep this in mind if you later send video files.



\## Security



\- Never commit your Bot Token or API keys to Git. Tokens are stored in n8n \*\*Credentials\*\*.

\- Before sharing an exported workflow JSON, make sure it contains no private channel IDs or personal data.

\- If a token leaks, go to the Discord Developer Portal and \*\*Reset Token\*\* immediately.



\## Roadmap



\- \[ ] Add a Remove Duplicates node

\- \[ ] Filter out YouTube Shorts (If: `link` does not contain `/shorts/`)

\- \[ ] Summarize video content with AI (fetch transcript, pass it to an LLM, attach the summary to the notification)

\- \[ ] Add an Error Workflow that reports failures to Discord

\- \[ ] AI voice-over narration and sending the processed video (requires self-hosted n8n, ffmpeg, and a TTS engine)



\## Content Disclaimer



This project only reads public information from the RSS feed (title, link, publish time). If you extend it to download or edit other people's videos, review YouTube's Terms of Service and copyright rules first.



\## License



Choose a license that suits you (e.g. MIT). Note that n8n Community Edition uses the Sustainable Use License: you may self-host it for personal or internal use, but you may not run it as a service for outside customers.

