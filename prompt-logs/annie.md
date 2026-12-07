# Annie Prompt Log

This is Annie Thompson's individual log at prompt-logs/annie.md. New requests are recorded verbatim with their submission time, summary, and files changed, including requests that do not result in application-code changes. Some imported legacy entries came from prompts.md, which did not preserve every original prompt or timestamp; those entries are explicitly marked as paraphrased or unavailable rather than presented as verbatim.



### Entry 1
- **Date and time:** 2026-12-02T19:18:07-07:00
- **Who:** Annie Thompson (active Git author identity; `git config user.name` is unset)
- **Verbatim prompt:** “Pull the latest changes from GitHub and summarize what my teammates changed since my last session.”
- **Summary:** Pulled the latest GitHub commits, reviewed the app, specification, README, and workflow updates, and verified the calculation fixtures.
- **Files changed:** `prompt-logs/annie.md`
- **Worked:** Yes; the latest changes are integrated and the app's two calculation fixtures passed locally.

### Entry 2
- **Date and time:** 2026-12-02T19:22:59-07:00
- **Who:** Annie Thompson (active Git author identity; `git config user.name` is unset)
- **Verbatim prompt:** “how do I open the webapp on my browser”
- **Summary:** Confirmed the live GitHub Pages URL and provided a local HTTP-server command.
- **Files changed:** `prompt-logs/annie.md`
- **Worked:** Yes; the Pages site loaded and the local preview loaded over HTTP.

### Entry 3
- **Date and time:** 2026-12-06T20:08:57-07:00
- **Who:** Annie Thompson (active Git author identity; `git config user.name` is unset)
- **Verbatim prompt:** “Pull the latest changes from GitHub and summarize what my teammates changed since my last session.”
- **Summary:** Fetched GitHub and confirmed there were no commits beyond the changes already reviewed.
- **Files changed:** `prompt-logs/annie.md`
- **Worked:** Yes; local `main` is synchronized with `origin/main`.

### Entry 4
- **Date and time:** 2026-12-06T20:43:07-07:00
- **Who:** Annie Thompson
- **Verbatim prompt:** “update spec.md sheet and add detail to Look and feel section. Make the logo for the green machine to match the plant animation.”
- **Summary:** Specified a sprout logo matching the plant visual and replaced the header's clover mark with the sprout icon.
- **Files changed:** `spec.md`, `index.html`, `prompt-logs/annie.md`
- **Worked:** Yes; the browser confirmed the logo matches the home-screen sprout, and both calculation fixtures passed.

### Entry 5
- **Date and time:** 2026-12-07T00:23:04-07:00
- **Who:** Annie Thompson
- **Verbatim prompt:** “can you explain why there is frequently an error with accessing the csv file. How do we make the link work better?”
- **Summary:** Explained common path and network causes, normalized CSV URLs to the app directory, and added bounded retries for transient failures.
- **Files changed:** `index.html`, `spec.md`, `prompt-logs/annie.md`
- **Worked:** Yes; transient failures retry, missing CSV errors remain explicit, and the calculation fixtures still pass.

### Entry 6
- **Date and time:** 2026-12-07T01:37:10-07:00
- **Who:** Annie Thompson
- **Verbatim prompt:** “Commit these changes and push them to GitHub.”
- **Summary:** Confirmed the CSV-loading changes were already committed and pushed as `45f3d5c`; no app changes were pending.
- **Files changed:** `prompt-logs/annie.md`
- **Worked:** Yes; the branch was up to date with GitHub.

### Entry 7
- **Date and time:** 2026-12-07T08:15:36-07:00
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Verbatim prompt:** “in spec.md fil edit the project history detail under outputs. Simplify the past project inputs tab so it is a list of projects for the past that you can click on to remember the data. remove the compare inputs feature.”
- **Summary:** Updated the Outputs section to describe a clickable list of past projects that displays saved inputs and excludes input comparison.
- **Files changed:** `spec.md`, `prompts.md`
- **Worked:** Yes; the spec update was pushed as `6134eed`.

### Entry 8
- **Date and time:** 2026-12-07T08:19:08-07:00
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Verbatim prompt:** “Commit these changes and push them to GitHub.”
- **Summary:** Confirmed the spec update was already pushed and no source changes were pending; logged the verification request.
- **Files changed:** `prompts.md`
- **Worked:** Yes; the prompt-log update was pushed as `feb4bd3`.

### Entry 9
- **Date and time:** 2026-12-07T08:25:07-07:00
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Verbatim prompt:** “update the prompts-log, so these recent changes are documented”
- **Summary:** Recorded the recent project-history spec change and commit verification in Annie's prompt log.
- **Files changed:** `prompt-logs/annie.md`, `prompts.md`
- **Worked:** Yes.
