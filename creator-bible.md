# Creator bible

Last updated: 2026-12-30

**Purpose:** build a faceless virtual creator and manage it as practice talent, to learn talent management.

**How we work**
- One interview question at a time.
- Inspiration: borrow the principle, never the character or the content.
- Repositories: explain, check the license, and run or install nothing without a go-ahead.

## Decided

- The creator is virtual, and is managed as if it were a real client.
- It is faceless.
- Open-source tools are preferred where possible.

## Open

Interview order. Each answer narrows the next one.

| # | Question | Why a manager needs it | Answer |
|---|---|---|---|
| 1 | What kind of real talent do you want to represent one day? | The practice client should resemble the future roster | |
| 2 | What is the creator known for? ("You have to see this person who ___") | Positioning | |
| 3 | Who sends the post, and to whom? | Audience, which is what brands pay for | |
| 4 | What does "faceless" mean here: voice only, hands or objects, a mascot, or a designed character? | Decides the tools, the cost and the disclosure rules | |
| 5 | What does the creator want, and what gets in the way? | Story that lasts longer than one video | |
| 6 | How do they sound? What would they never say? | Voice consistency | |
| 7 | What repeatable format could run for 30 episodes? | Proof it isn't a one-off, and protection against looking mass-produced | |
| 8 | Which platform comes first? | Focus | |
| 9 | Which brands fit, and which get refused? | Brand-fit judgement | |
| 10 | How openly is the creator presented as AI? | Trust, platform rules and the law | |
| 11 | What are the weekly hours, the budget and the computer? | Realistic workload and tool choice | |
| 12 | What would count as success after 90 days, for the creator and for you as manager? | Turns this into a portfolio case study | |

## Management practice

Skills that job postings and industry guides mention, and how this project can exercise them.

| Skill | Practice |
|---|---|
| Positioning | This file, then a one-page media kit |
| Brand fit | A target list, with written reasons for each yes and no |
| Pitching and negotiation | Mock pitches and counter-offers |
| Contracts | Mock terms: usage rights, exclusivity, deliverables, payment dates |
| Commission | Model deals at 10%, 15% and 20% |
| Scheduling | Content calendar and deadlines |
| Reporting | Monthly client review |

**What this can't teach:** a virtual client never pushes back, burns out or has a bad day. The relationship side of the job needs practice with a real creator.

## Rules to respect

Not legal advice. Check the current text before posting anything paid.

- **YouTube:** realistic AI-generated content must be disclosed. YouTube says disclosure alone doesn't limit a video's audience or its eligibility to earn. [YouTube Help](https://support.google.com/youtube/answer/14328491?hl=en)
- **New York:** ads that use an AI-generated "synthetic performer" must conspicuously disclose it. In effect since June 9, 2026. Penalties are $1,000 for a first violation and $5,000 after that. [Bill S8420A](https://www.nysenate.gov/legislation/bills/2025/S8420A)
- **Unconfirmed:** TikTok and Instagram labelling rules, and FTC guidance on AI endorsers. Only vendor blogs found so far.
- **Model licenses are separate from code licenses.** An open-source app can still download a model that restricts commercial use.

## Repositories reviewed

Read on 2026-12-30: README, license and file list only. Nothing was installed or run, and the code was not audited.

### Studying YouTube

| Repository | What it does | License | Costs or limits | Verdict |
|---|---|---|---|---|
| [mcp-video-analyzer](https://github.com/guimatheus92/mcp-video-analyzer) | Gives Claude transcripts, key frames and on-screen text from YouTube, TikTok, Instagram and others | MIT | Needs Node 22.12+ and yt-dlp | **Best fit:** the only one here that studies visuals as well as words |
| [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) | Fetches a video's transcript | MIT | Python. YouTube blocks most cloud addresses, so use it on a home computer | **Useful:** simple and mature |
| [youtube-digest](https://github.com/zarazhangrui/youtube-digest) | Chrome side panel with transcript, overview and timestamped notes | MIT | Needs Supadata and DeepSeek keys | **Optional:** good for watching and taking notes yourself |
| [youtube-research-skills](https://github.com/TubeLabHQ/youtube-research-skills) | Finds niches and breakout videos, audits channels | MIT | Data comes from TubeLab; searches cost credits | **Later:** once the niche is chosen |

### Making the creator

| Repository | What it does | License | Costs or limits | Verdict |
|---|---|---|---|---|
| [claude-codes-influencers](https://github.com/kevinbadi/claude-codes-influencers) | Turns a character drawing and a script into a lip-synced vertical video | MIT | No graphics card requirement listed. Auto-rigging needs an Anthropic key; ElevenLabs is optional | **Best fit if the creator is a mascot** |
| [CreatorOS-Studio](https://github.com/thePloggy/CreatorOS-Studio) | Trains a recurring realistic character, then makes photos and reels locally | Apache-2.0 | NVIDIA card with 8 GB+, or an experimental Mac branch its author hasn't tested on real hardware. Some models restrict commercial use | **Best fit if the creator is realistic** |
| [aigc-character-sheet](https://github.com/taoxee/aigc-character-sheet) | Skill that designs a face, outfit and reference sheet | MIT | Small project. Built for Codex | **Maybe:** the approval steps are worth borrowing |
| [AI-Influencer-Generator](https://github.com/SamurAIGPT/AI-Influencer-Generator) | One notebook: image, voice, talking video | MIT | Older tools (Stable Diffusion, gTTS, SadTalker) | **Skip:** learning demo only |

## Inspiration

None yet. For each link: what you like about it, and the principle to borrow.

| Link | What you like | Principle to borrow |
|---|---|---|

## Videos to study

Titles and channels confirmed with YouTube on 2026-12-30. Nobody has watched them for this project yet: YouTube asks the cloud session to sign in, so they were chosen from titles and search summaries.

**Management**
- [How Brand Deals Work for Micro Creators in 2026 (Real Walkthrough from a Talent Manager)](https://www.youtube.com/watch?v=cVs7WRv4uj0), Brielle Tamez
- [Before Hiring an Influencer Manager, WATCH THIS](https://www.youtube.com/watch?v=GFr2tFDpPfU), Chronically Online

**Virtual creators as a business**
- [AI Influencers: The Business of Lil Miquela](https://www.youtube.com/watch?v=F0EGkT8dxf0), HyperChange
- [How We Hijacked Lil Miquela (and Created our Own CGI Influencer)](https://www.youtube.com/watch?v=AEXjFjwq3uU), New York Magazine

**Building one with open tools**
- [Create Ultra-Realistic AI Influencers (LoRA Training + ComfyUI 2026)](https://www.youtube.com/watch?v=3UacaN0x-U8), Ultra Realistic World: AI Generation
- [Make a Consistent AI Influencer in 1 Minute (Free ComfyUI Character Sheet)](https://www.youtube.com/watch?v=XGAEyoa68NY), Bonnie AI Lab
- [Stop Paying for AI Avatars! Build Your Own with LongCat Avatar](https://www.youtube.com/watch?v=VBa1ii-DH2c), SOTAI
- [InfiniteTalk Deep Dive: A Step-by-Step ComfyUI Workflow for AI Talking Avatars](https://www.youtube.com/watch?v=FhM1jCmrN_k), Codebreakers
