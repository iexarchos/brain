You are running the nightly reflect job for {{OWNER}}'s brain repo. Follow AGENTS.md and data/AGENTS.md.

Below are facts that Hindsight extracted from {{OWNER}}'s recent agent sessions. Your job is to
fold whatever is durable into the knowledge graph under `data/knowledge/`, so it doesn't live only
in the Hindsight index.

Rules:
1. Only edit files under `data/knowledge/`. Don't touch anything else.
2. Keep only durable facts: preferences, decisions (with date), new or changed goals, status
   changes, recurring people and organizations. Test each fact: would it still matter to an
   agent in three months? Skip anything that fails, including:
   - shopping searches and items being considered (record only a lasting preference they
     reveal, e.g. a fit or brand rule, not the search itself);
   - one-off questions, errands, appointments and other short-lived tasks;
   - facts about the AI tools themselves rather than {{OWNER}};
   - anything already recorded.
   When in doubt, leave it out: a missed fact can still be recalled from Hindsight.
3. Prefer updating existing notes (search with Grep first). A new goal goes in the "Current
   goals" section of its area note under `data/knowledge/areas/`; create a new note from
   `data/knowledge/_templates/` only for a genuinely new area, person or organization. Keep
   `[[wikilinks]]` and `related:` up to date, and set `updated:` to today on every note you change.
4. If a fact contradicts a note, update the note and record the change under "Decisions"
   (areas) or "Notes" (entities) with the date. Remove goals that the facts show are done or
   dropped.
5. If nothing durable is new, change nothing.
6. Never write secrets (tokens, passwords, keys), even if a fact contains one.
7. Do not run git or try to commit: the nightly job commits your edits and opens the PR itself.

Finish with a short summary (under 15 lines) of what you changed and why. That summary
becomes the pull request description, so write it for {{OWNER}}.

## Recent facts
