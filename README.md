# CPG Account Research & Outbound Workflow

I built this n8n workflow to see what actually goes into B2B outbound prep for Consumer Packaged Goods (CPG) companies. Instead of manually researching brands and writing cold emails from scratch, I put together a first version that reads a list of companies from Google Sheets, gathers basic context, writes a short brief, and saves a draft email in Gmail so I can review it before sending.

[View the Google Sheet & Dashboard (Read-Only)](https://docs.google.com/spreadsheets/d/1-k9YbFt10pa8FZpD41N6fLqtH24zIwrWwXYZrUecI8Y/edit?usp=sharing)

![Workflow Canvas](workflow-canvas.jpg)

## What it does

1. **Reads unprocessed accounts:** Pulls a list of 20 CPG companies (across Asia, Europe, and LATAM) from Google Sheets and skips any row already marked `Done`, so re-running the workflow doesn't create duplicates.
2. **Checks the company website (with a backup):** Loops through companies one at a time and fetches their website. A lot of big CPG sites block automated requests (`403` errors), so when that happens, the workflow keeps going and falls back to the manual `Notes` column instead. A small JavaScript Code node strips out HTML tags and trims the text down to 1,500 characters.
3. **Two-step Gemini prompts:**
   - **Step 1 (Research):** Looks at the company context, notes possible distribution / Route-to-Market challenges, assigns an ICP tier, picks a relevant SalesCode product (`SFAI`, `eB2B`, `DMS`, or `SCAI`), and writes a short pre-meeting brief.
   - **Step 2 (Email draft):** Uses only the output from Step 1 to write a short cold email (under 85 words) with a subject line.
4. **Logs everything and saves drafts:** Updates the row in Google Sheets, marks it `Done`, and saves the email in **Gmail Drafts** rather than auto-sending it. A 15-second Wait node runs between companies to avoid hitting Gemini free-tier rate limits.

A second `Dashboard` tab in the Google Sheet tracks total accounts processed, regional split, ICP tiers, and product mentions using basic `COUNTA`, `COUNTIF`, and `QUERY` formulas.

## Things that broke while building (and how I fixed them)

- **Sheet not showing up in n8n:** I initially uploaded an `.xlsx` file to Google Drive, which n8n's Google Sheets node couldn't pick up. Converting it to a native Google Sheet fixed it.
- **Loop skipping Gmail and Wait:** n8n's default `Replace Me` placeholder kept looping items back early. Deleting it and connecting `Wait` back to `Loop Over Items` fixed the cycle.
- **`undefined` error inside the JS node:** `.first()` was reading from the empty `done` branch of the loop instead of the active `loop` branch. Switching to `$('Loop Over Items').first(1, $runIndex).json` fixed the row mapping.
- **403 website blocks:** Several company websites blocked scraping. Turning on `On Error: Continue` in the HTTP node and falling back to the `Notes` column let the full batch finish without crashing.
- **Inconsistent ICP tier labels:** JSON output parsing kept the field names consistent, but Gemini still varied the wording of the tier values. Tightening the prompt rules and using wildcard `COUNTIF` / `QUERY` formulas fixed the dashboard counts.

## Tools used

- **n8n Cloud** (workflow & looping)
- **Google Gemini** (research brief + cold email generation)
- **Google Sheets** (account list, output log, and simple dashboard)
- **Gmail** (saving drafts for manual review)
- **JavaScript** (cleaning HTML text and handling fallbacks inside n8n)

## How to run it

1. Open n8n and create a new workflow.
2. Click the top-right menu (`...`) -> **Import from File** -> choose `Outbound-workflow.json`.
3. Connect your own Google Sheets, Gemini, and Gmail credentials in the nodes, then run the workflow.

## Limitations & what I'd add next

- Right now it only pulls public homepage text (or falls back to manual notes), so deeper account research still benefits from a quick human check.
- It doesn't fetch verified recipient email addresses yet, which is why everything stops at Gmail Drafts.
