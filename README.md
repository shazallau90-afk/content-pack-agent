# Multi-step content agent

A Python agent that builds a weekly content pack for Shazia Ranks: one blog draft, three social posts and one newsletter.

## How it works

1. **Planner** picks the week's topic and three search queries.
2. **Researcher** searches the web, reads pages and pulls facts. A fact is kept only if its quote is really on the page.
3. **Writer** drafts the pack from those facts and tags each claim, for example [S1].
4. **Reviewer** finds claims with no source or weak support, using a model check and a rule check. The writer then fixes them, for up to two rounds.

The reviewer also runs a self test: a fake claim is added to a copy of the draft to confirm it gets caught.

## Run it

    pip install -r requirements.txt
    export GEMINI_API_KEY=your_key
    python agent.py

## Output

- `output/weekly_content_pack.md`: the content pack with sources
- `output/review_report.md`: what the reviewer caught
- `output/tool_calls.jsonl`: every tool and model call

## Limits

A source tag shows where a claim came from, not that the source is correct. Read the pack and check the links before publishing.

## Sample run

The files in `output/` come from a run on 23 December 2026 using `gemini-3.5-flash-lite`, because the default model was returning 503 errors. To choose a model, set `GEMINI_MODEL`.

The only manual edits to the content pack: one grammar fix in social post 1 and a shorter blog heading.

In this run the reviewer's one confirmed catch was the planted self test claim. It reported no problems in the real draft.
