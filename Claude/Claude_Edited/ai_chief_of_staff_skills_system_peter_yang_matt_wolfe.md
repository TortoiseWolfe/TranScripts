# He Built an AI System That Runs His Entire Business — Matt Wolfe × Peter Yang
Source: https://youtu.be/pvl3z_GyU2Y
Speakers: Matt Wolfe (host, "Show Me Your Workflow" series) with Peter Yang (guest, full-time creator, ex-Roblox product manager) · ~27.7 min

> Peter Yang runs a one-person business on a personal AI system: a set of **skills** (saved instructions for one job each) that work in ChatGPT, Claude Code, and "Grok Bot", plus scheduled tasks that email him results. The system has a **chief of staff** (twice-daily to-do list from email, calendar, Slack), an **advisor** (checks decisions against a one-page plan he writes himself), a **council** (several AI viewpoints on big decisions), content skills for podcast prep and video editing, and a **skill editor** that keeps the other skills clean. Matt builds simple versions of several pieces along the way. Main lesson from both: pick one recurring task, give it good context, and improve it over time.

[REVIEW: the captions render one tool as "Grok Bot", "Grokbot" and "Rockbot", and "dot a lot" for an OpenAI product. These are likely caption errors; names are kept as captioned until checked against the video.]

---

## [0:00:00](https://youtu.be/pvl3z_GyU2Y?t=0) The setup: a one-person business run by an AI system

- **Peter Yang:** 10+ years as a product manager in the Bay Area, most recently at Roblox. Left his job in June to create content full-time.
- Twice a day his system reads his **email, calendar and Slack** and tells him what to deal with.
- It also includes an **advisor** that calls him out when he drifts from his goals, helps **prep his podcast**, helps **edit his videos**, and finds **weekend activities for his kids**.
- Why he works this way: a traditional job means many meetings; to be "on the cutting edge of AI" he needs time to tinker.
- Matt's frame: he has built many of these pieces himself, but Peter ties them into one cohesive system. Matt builds simple versions so viewers can follow along.

---

## [0:02:03](https://youtu.be/pvl3z_GyU2Y?t=123) Why a personal skills system, and the map of it

- **The problem:** a new model or tool appears every other week. If you keep bouncing between them, you build nothing durable.
- **Peter's answer:** build a personal AI system of **skills and automations unique to you** that you can bring to any tool.
- He currently uses a mix of **ChatGPT, Claude Code and Grok Bot**, and all three can use his skills and workflows.
- **A skill** (Matt's definition): a saved set of instructions for one job, so you don't re-explain yourself each time. Because skills are universal, the harness (ChatGPT, Claude Code, Grok Bot) and model don't matter.

**The map of Peter's system:**
- **Run his life and business:** a **chief of staff** (what to deal with today), an **advisor** (checks decisions against his goals for the year), and a **council** (several AI perspectives for his biggest decisions; Matt notes a similar council idea in his Nate Herk episode).
- **Content systems:** skills for researching podcast guests, building an interview guide to send the guest, titles and thumbnails, video editing, intros, and turning one recording into a newsletter and social posts.
- **Scheduled tasks:** results that just show up in his inbox: business stats, a fitness check-in, ideas for family weekends.
- **Skill editor:** a skill whose whole job is keeping his other skills clean as he tweaks them (flagged as one of the smartest parts).
- **Matt's advice:** you don't need all of it. Start with **one recurring task** that would save you time.

---

## [0:04:39](https://youtu.be/pvl3z_GyU2Y?t=279) Which tool for what: the harness matters more than the model

- Peter rotates models a lot but recommends most people don't. **"I actually think the harness matters more than the model."**
- He calls Opus 5.5 "a game changer," especially for video editing and motion graphics.
- **ChatGPT** for browser and computer use: anything like filling a form or manual browser work.
- **Grok Bot** he calls "by far the best personal agent right now." It runs on a virtual machine, so he moved **all his scheduled tasks** there: if the task runs on his computer (like Claude Code) and the computer is off, it doesn't run. It also has X (Twitter) integration for research.
- He gets free access to all three as a content creator; if paying $200/month, he'd "probably only pick one."
- **Matt's side note:** he does most writing in **Claude** (best at matching his voice and wording; scripts, title ideas). **Codex and ChatGPT models** mostly for coding projects. Pretty much everything in the video works with any model.

---

## [0:06:12](https://youtu.be/pvl3z_GyU2Y?t=372) The chief of staff: a 7 AM and 4 PM to-do list you answer by number

- At **7:00 AM and 4:00 PM** it sends a list of things to handle, each linking to its email thread. Examples from Peter's list: send an invite to a contact, reply to a sponsor, pick a date for a session.
- He replies with numbers: "1: set up the invite. 2: draft the email from the review. 3: I'll handle this manually. 4: do the research."
- **He almost never lets it send email by itself.** It creates a draft; he changes a date or detail and hits send, which is faster than drafting from scratch.
- Peter: the Claude Code or ChatGPT interface is "like the new browser"; the browser becomes a middle layer he barely uses. Matt: "almost like the new operating system."

---

## [0:07:44](https://youtu.be/pvl3z_GyU2Y?t=464) The advisor skill and the one-page plan

- LLMs are good at getting context, but telling one to "look at your memory and all your documents" is "too much." Peter keeps a **Google Doc: a single page with his overall plan**.
- It holds what he wants this year, what gives him energy, what drains him; not just business but **family** too. The advisor measures opportunities against it.
- **Slop-free zone:** Peter writes this doc himself, not the AI. Matt's version states at the top: "I only edit this doc. AI can suggest changes, never make them."
- Matt also adds a "how I want the advice" section: don't sugarcoat, tell me what I need to hear, not what I want to hear.

**Matt's build (about 30 seconds of work, as shown):**
1. Make a simple doc: top goals, what he's **not** doing this year, what gives energy, what drains him, non-negotiable family items.
2. Copy the doc's URL into Claude (needs the Google Drive and Google Docs connectors on); it builds a skill from it. It is also connected to his YouTube data.
3. Test: "Use my advisor skill. I've been asked to speak at a conference in March, two days of travel. Should I do it?" After about a minute the answer was no, citing a conflicting March trip already blocked, his one-trip-per-month limit, and that his plan lists keynotes as something that trains him. So it draws on the doc, not generic advice.
- Treat it as a starting point: "see what it gets wrong, and then tighten it up."
- Peter uses the advisor whenever he's frustrated or confused, as a sounding board available 24/7. He's "not sure how healthy it is," but it gives good advice.

---

## [0:10:20](https://youtu.be/pvl3z_GyU2Y?t=620) Chief of staff vs. advisor: different jobs, different schedules

- **Chief of staff:** what needs my attention *right now/today*; runs **every day**.
- **Advisor:** direction; am I headed where I said I want to go? Peter runs it **once a month**; more often is "too much" for long-term questions.

**Matt's scheduled chief of staff in Claude (shown step by step):**
- In Claude, go to **Scheduled**, click plus, set it up manually.
- **Prompt (summarized):** "You're my chief of staff. Look at my email from the last 24 hours, my calendar for today and tomorrow, and my Slack. Give me a numbered list of what needs my attention, most important first. For each item, one line on what it is, a link to it, and your suggested next step: reply, schedule, delegate, ignore. Skip newsletters, promos, and anything that doesn't need me. When I reply with numbers, do what I say for each one. Draft emails but never send them without me."
- **Settings:** model on auto-run without asking; Opus 5.5 as default; every weekday at **8:30 AM**; under advanced settings, require "this computer off" so it **runs in the cloud**; turn on the needed connectors; notifications set to push.
- **Peter's suggested addition:** "Review our chats, my connected sources, and your memory and tell me something special or unique you notice about me that you think I haven't realized about myself yet. Be honest, you don't have to be positive."
- Result (blurred on camera): a prioritized numbered list with action items, plus the "something I noticed about you" note.

---

## [0:12:56](https://youtu.be/pvl3z_GyU2Y?t=776) Improving skills over time, and the skill editor

- Matt: don't over-invest in the first prompt; build skills iteratively. Build one skill for one thing, notice flaws, tell it to change and update the skill.
- Peter did **not** handwrite his long chief-of-staff prompt; he used his **skill editor** skill to make the updates.
- Peter: skills never get perfect in one shot; there's always back and forth.
- **The old way (and its problem):** after each loop, tell the AI "based on this conversation, update my skills." That **overfits to the current conversation.**
- **Peter's way:** open a new thread and ask it to look at **all your threads for those skills over the past ~3 weeks** and suggest improvements, using the skill editor to keep things simple. The AI can then find common patterns instead of reacting to one mistake.
- **A skill editor** (Matt): a skill whose job is maintaining your other skills. Updating after every conversation leaves a skill "full of random one-off rules."

**Matt's demo on his short-form video creator skill:**
- Prompt: look at all the scripting and editing feedback given across recent shorts; find feedback I repeat often that could be added to the skills.
- It reviewed **13 rounds across nine edits** and listed repeats: B-roll that doesn't show what's being said or is at the wrong moment; framing and zoom; white text that repeats the subtitles or covers B-roll; sound effects and number animations out of sync.
- Matt picks items ("include points one, two, four, and six") and the skill is updated.

---

## [0:16:01](https://youtu.be/pvl3z_GyU2Y?t=961) Video editing: what works and a homemade feedback tool

- Peter's recent video had AI call Comcast for him; it took back and forth on music, motion, graphics and edits, and it blurred his address and phone number on its own. Matt: it still took creative judgment; "video editing isn't solved, at least not yet."
- **Peter's tool:** he finds giving feedback at different timestamps annoying, and doesn't know Premiere ("too complicated for me"). He had the AI build a small interface where he plays the video, jumps to moments, and leaves notes for the agent. Matt compares it to **Frame.io** (notes at timestamps for an editor). It took about **10 minutes** to build. After he sends notes, the agent works on fixing them.
- **Matt:** for short-form videos (a minute to a minute and a half) he can nearly one-shot the video by iterating on the skill. For **long form, he still hires an editor**; Peter likewise has a manual editor for his podcast and uses AI more for talking-head videos.

---

## [0:18:04](https://youtu.be/pvl3z_GyU2Y?t=1084) Podcast prep: guest research, angle, interview guide

- Peter's **podcast prep skill** researches the guest and their workflows and finds their top insights (here, Matt and his daily dashboard, "the Wolf control tower").
- He then runs his **thumbnail and title skill** to find the angle, because "if people don't click into the podcast then no one's going to watch it." Lately it **copies thumbnail screenshots of things doing well** and suggests angles from those.
- It then drafts the **interview guide**. Peter usually has it make a ticket in Linear and does a manual pass; the guide can be shared with the guest.
- **Matt's minimum inputs (four):** who the guest is, what you're talking about, the audience you want to reach, and the format of the interview. He also asks for sources, possible angles, and questions that build on each other, "conversations and not questionnaires." The result included episode angles and a guest guide for Peter.
- **Matt still doesn't hand titling to AI** ("AI is pretty bad at titling" and titles are one of the most important parts of YouTube); he works with producers and editors on titles.

---

## [0:20:39](https://youtu.be/pvl3z_GyU2Y?t=1239) Scheduled results by email, and one bot per job

- Peter uses too many AI apps and threads, so he has scheduled tasks **send him emails**, "cuz I actually read my emails."
- Examples: a **weekly business review** (pulls stats, e.g. a course launch and newsletter funnel, summarizes, and researches other channels); a **weekend email** (searches local parent blogs for things to do with his kids); a **training email** from a fitness app he vibe coded, which uses an **MCP** (a connection that lets the AI read data from another app) to take his lifting stats and summarize progress.
- **Matt's takeaway:** instead of one giant AI doing everything, give **separate bots specific jobs**. Define for each bot: **what its purpose is, what it needs to do the job, what good looks like**; if recurring, **when it runs and where it sends results**.

---

## [0:21:43](https://youtu.be/pvl3z_GyU2Y?t=1303) Matt's worked example: a bass coach

- Goal: a weekly check-in for learning bass (Matt has played guitar his whole life).
- In Claude: create a **project** called "Bass coach." Goal: help him learn bass, keep a practice schedule, and **get progressively harder** each week rather than replaying the same songs.
- Custom instructions plus a **practice log spreadsheet** (songs, time practiced, notes, self-rating) added as context from Google Drive via the connector, so it stays synced.
- "Give me this week's check-in" returns a song-by-song review, items against and toward his goal, and one change for next week. Then he schedules it to send weekly on **Sunday at 6:30 PM**.
- Without a spreadsheet, the same project can build a **simple practice-logger app** (pick a song, enter date, rating, notes; it saves history). Matt got one in a couple of minutes.

---

## [0:24:14](https://youtu.be/pvl3z_GyU2Y?t=1454) Peter's other bots, and the producer bot's X-versus-YouTube gap report

- Peter: "you can basically build a bot for each job that you have." Examples: a **producer bot** (research for him), another bot for **errands his wife asks him to run**, and a small app for cooking in the air fryer and pan.
- **Producer bot report:** what's getting attention on **X before it takes off on YouTube**. It researches X data on breaking topics and compares with YouTube: X posts over the past seven days and how many channels have made videos on the topic. The idea: find topics trending on X that few channels have covered. Peter: "not perfect, but pretty useful a lot of times."
- Matt confirms this was his own core strategy in early YouTube days (2022 to early 2023): find what was trending on X, credit the X creator, link back, and make the video. Peter: you still need judgment, and AI chatter often happens on X first.

---

## [0:25:47](https://youtu.be/pvl3z_GyU2Y?t=1547) Keep a human pass on everything the AI changes

- Peter's last note: it's easy to let LLMs update skills and docs without looking, but **human judgment and taste matter**.
- **His rule:** when AI cleans up a newsletter post, he asks for the **exact before-and-after copy in a numbered list in the chat**, so he can accept "1 to 8" and reject "9."
- **Anything user-facing or customer-facing** gets his eyes first.
- Same for skills: if the AI wants many changes to a skill, he asks for a **numbered list of exactly what copy will change, before and after.**

---

## [0:26:49](https://youtu.be/pvl3z_GyU2Y?t=1609) Matt's takeaway

- Don't try to build all of this. **Pick one workflow that would actually save you time, give it good context** (like Peter's one-page plan), **use it, and keep improving it.**
- Peter's channel is linked in the description; his membership at behindthecraft.com has the skills he has built.
