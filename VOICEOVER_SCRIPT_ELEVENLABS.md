# SmartMarg Pitch Video — Voiceover Script (For ElevenLabs)

Paste each block below into ElevenLabs (recommended: **warm Indian English male/female executive voice**, ~`0.95–1.0` speed, natural stability) — OR generate one continuous track and drop the `.mp3`/`.wav` file(s) into `Video/assets/voice/`.

> **How syncing works once you drop the audio:**
> - **Option 1 (Fastest & cleanest)**: Generate one audio file per cue (`vo_1_1.mp3` .. `vo_4_2.mp3`, plus `vo_3_5_hi.mp3` for the Hindi WhatsApp voice note) and place them in `Video/assets/voice/`.
> - **Option 2 (Single master file)**: Generate one continuous ElevenLabs MP3 for the entire script and place it at `Video/assets/voice/master_elevenlabs.mp3`. I will detect the pause boundaries, align every scene cut, character animation, and subtitle group to your exact audio timestamps, and mix it with the soft background music + SFX.

---

## ACT 1 — The Hook & Customer Friction

### Cue `vo_1_1` (~12s) — *Highway Dispatch Hook (Confused Fleet Owner & Driver)*
> Every morning, a fleet owner dispatches trucks onto India's highways— while flying blind on two simple questions: how much credit is left, and where is fuel leaking?

### Cue `vo_1_2` (~18s) — *Spreadsheet Overwhelm → SmartMarg Discovery*
> BPCL already captures every swipe. Yet today, operators still download raw M-I-S spreadsheets and stitch vehicle logs manually. Customers don't want another C-S-V export— they want fast operational and predictive answers.

---

## ACT 2 — BPCL Ecosystem Data & 3-Layer Hybrid AI

### Cue `vo_2_1` (~19s) — *BPCL Ecosystem Already Has the Data*
> The best part? BPCL doesn't need new sensors to start. Our existing Fleet Card transactions, highway geospatial tags like Top-10 N-H corridors, settlement status logs, and F-A Master records already hold the full operational picture.

### Cue `vo_2_2` (~22s) — *Discovering SmartMarg's 3-Layer Hybrid AI*
> Introducing SmartMarg— built on a three-layer Hybrid AI engine. Deterministic APIs compute every rupee and litre. Predictive ML and anomaly models spot risks early. And a grounded L-L-M translates it into plain language— strictly read-only and isolated by fleet ID.

---

## ACT 3 — Asking, Getting Answers, Planning & Omnichannel Reach

### Cue `vo_3_1` (~15s) — *Inside the SmartMarg Portal (5 Core Capabilities)*
> Inside the SmartMarg portal, core analytics become instant: compare outlets, track fuel spend, pull summaries, audit driver cards, and check credit. Now, hybrid AI upgrades those foundations into action.

### Cue `vo_3_2` (~14s) — *Hero 1: Asking About Credit & Planning Ahead*
> First, predictive credit runway. Instead of discovering a blocked card at a highway pump, SmartMarg forecasts exact days of credit remaining— and triggers a proactive nudge before a truck stalls.

### Cue `vo_3_3` (~18s) — *Hero 2: Anomaly Audits & Honest Missing-Data Guardrail*
> Second, anomaly and leakage audits. ML flags unassigned pool-card swipes or abnormal volumes. And when odometer logs are missing, SmartMarg never guesses— it withholds kilometres per litre and reports only verified litres and spend.

### Cue `vo_3_4` (~11s) — *Hero 3: Planning Routes & Optimal BPCL Outlets*
> Third, prescriptive routing— recommending optimal BPCL COCO and GHAR outlets by heavy-vehicle bays, amenities, and past fleet usage.

### Cue `vo_3_5a` (~7s) — *Omnichannel Accessibility Intro*
> And it meets customers where they work— on the web portal, WhatsApp, and regional voice notes.

### Cue `vo_3_5_hi` (~4s) — *Driver's Hindi/Hinglish WhatsApp Voice Note*
> *(Tip: Use a natural Hindi/Indian voice in ElevenLabs for this 1 line)*
> भाई, सह्याद्री की गाड़ियों का आज कितना क्रेडिट बचा है?
> *(Romanized/Hinglish alternative if preferred: "Bhai, Sahyadri ki gaadiyon ka aaj kitna credit bacha hai?")*

### Cue `vo_3_5b` (~4s) — *FSO Support Touchpoint*
> Backed seamlessly by F-S-O support touchpoints.

---

## ACT 4 — Phased Rollout & Leadership Discovery Ask

### Cue `vo_4_1` (~12s) — *De-Risked 2-Phase Rollout*
> We don't ask to boil the ocean on day one. Phase one validates accuracy in a strict read-only sandbox— earning trust before unlocking Phase two predictive alerts.

### Cue `vo_4_2` (~13s) — *Concrete 4-Week Pilot Ask*
> Our ask today is simple: authorize a four-week joint discovery sprint across Business, IT, Data, and Security— for a focused pilot on fifty to one hundred fleets.

---

## Soft Background Music Note
To add soft background music cleanly:
- Drop any soft royalty-free corporate track (e.g., from Pixabay, Mixkit, or ElevenLabs Music) at `Video/assets/bgm/soft_corporate.mp3` alongside your voiceover, **or** run `! npx hyperframes auth login` (free) so I can pull a track directly from HeyGen's 10k+ royalty-free catalog and auto-duck it under your voiceover.
