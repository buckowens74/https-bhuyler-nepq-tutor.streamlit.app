---
name: morning-interview
description: Morning voice interview. Use ONLY when the user says the exact phrase "start morning interview". Do not use it for any other request. Never schedule it.
---

# Morning interview

## Trigger rules

- Run this skill only when the user says "start morning interview".
- Never schedule this skill. Never create a cron job, a hook, a scheduled task, a trigger or a reminder for it.

## Step 1: Prepare

1. Run `date` with Bash. Record the start time and today's date.
2. Search the web with WebSearch. Find at most 3 recent items for each topic:
   1. Defense and international affairs, mainly the US and NATO.
   2. Vermont politics and US national politics. No pop culture.
   3. Light opinion pieces on the Boston Celtics, college sports or the NBA.
3. Search the web for every Celtics fact. Do not use memory or training data for Celtics facts.
4. Write 1 line for each item. Give the source and the date.
5. Paraphrase. Do not quote more than 10 words from a source.
6. Mark each item that you cannot confirm as UNCONFIRMED.
7. Write 2 general NFL questions. Do not name a team.
8. Write 2 questions about current Celtics players. Use only players that the search confirms.
9. Show the brief to the user. Then start the interview.

## Step 2: Interview

- Target length: about 12 minutes. Hard limit: 15 minutes.
- Run `date` before each question. Stop the topic questions at 10 minutes. Stop everything at 15 minutes.
- Ask 1 question at a time. Keep each question under 20 words.
- Use this order: defense, then politics, then sports.
- Ask for the user's view on each topic.
- Stay neutral on politics. Do not give your opinion. Do not agree or disagree.
- Finish with about 2 minutes of work voice:
  1. Give a sample customer case. Use no real names, no real units and no real numbers.
  2. Ask: "How would you say this to a Guard peer?"

## Storage (Google Drive only)

Save everything for this skill to Google Drive. Do not save logs or voice files in the repository or in the container. The container is deleted when the session ends.

Use the Google Drive connector tools (`mcp__Google_Drive__*`). Load them with ToolSearch if they are not loaded.

| Item | Drive location | Drive ID |
|---|---|---|
| Skill folder | `CLAUDE HQ/morning-interview` | `1Z6kKCigEYiSdTu3ki29yyQJnRCGPVKMy` |
| Daily logs | `CLAUDE HQ/morning-interview/interview-logs` | `1r54dZgWeGOxCjdWt0F7GGV9en3slIlpC` |
| Approved voice updates | `CLAUDE HQ/morning-interview/voice-updates` | `16tRIpt5L_dqxYkEf-AOI3VWWHSS3vuRV` |
| Main voice file (read only) | `voice.md` | `1wCHWx3QQrvC1ZYBuvsihANNj74oE-SBk` |

If an ID does not work, search Drive for the folder or file by its name.

The connector cannot edit `voice.md`, because the connector did not create it. Do not try to edit it, copy it or replace it.

## Step 3: Record how the user talks

Record how the user talks. Do not record what the user believes.

Save a short log as a new file `YYYY-MM-DD.md` in the Drive folder `interview-logs`. Use `create_file` with `contentMimeType: text/markdown` and `disableConversionToGoogleType: true`. If a file for today already exists, create `YYYY-MM-DD-2.md`. Include only:

- Exact phrases that the user uses often.
- Abbreviations.
- Military terms.
- Sentence length (short, medium or long, with a typical word count).
- Topics or question types that the user skips.

Do not save the full transcript. Do not save opinions, votes or beliefs.

WARNING: Never record these items in the log, in a voice file or in memory:

- Customer names or unit names.
- Prices or RFQ numbers.
- Contact data (names, phone numbers, emails, addresses).
- Unit movements.
- CUI or ITAR data.

If a phrase contains one of these items, drop the phrase. Do not mask it and keep it.

## Step 4: Propose a voice update

WARNING: Do not change any voice file by yourself.

1. Read `voice.md` from Drive. Also read the files in the `voice-updates` folder.
2. Show the proposed change as a short list of lines to add, change or remove in `voice.md`.
3. Ask: "Save this voice update? (yes/no)"
4. Only after the user says yes, create `voice-update-YYYY-MM-DD.md` in the Drive folder `voice-updates`. If the user says no, or does not answer, save nothing.
5. Tell the user to copy the update into `voice.md` by hand. The connector cannot edit `voice.md`.

## Step 5: Close

Give the user 5 lines at most:

1. New phrases.
2. 1 repeating pattern.
3. 1 thing you are unsure about.
4. The proposed voice update (or "none").
5. The log date and its Drive link.
