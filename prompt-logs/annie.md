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

The following entries backfill prompts available in retained local session history and the legacy `prompts.md`. UTC timestamps are reproduced as stored; where only a date was retained, the missing time is identified.

### Entry 10
- **Date and time:** 2026-12-07T09:08:21.696Z (UTC; local session history)
- **Verbatim prompt:** “In the outputs section of spec.md, add the following detail: report page will include a tab to store past project inputs so user can reference it later and compare other project inputs”
- **Summary:** Requested a Past project inputs tab for stored project inputs and comparisons.
- **Files changed:** `spec.md`
- **Worked:** The request was captured in the subsequent Outputs requirements; the original response details are not retained.

### Entry 11
- **Date and time:** 2026-12-07T09:14:04.631Z (UTC; local session history)
- **Verbatim prompt:** “in the outputs section of spec.md, can you also incorporate this detail: to display material emmissions on the report page, use a pie chart to help user visualize proportionally, where the emmissions are allocated.”
- **Summary:** Requested a pie chart to show the proportional allocation of material emissions.
- **Files changed:** `spec.md`
- **Worked:** The pie-chart requirement is present in Outputs; the original response details are not retained.

### Entry 12
- **Date and time:** 2026-12-07T09:18:56.148Z (UTC; local session history)
- **Verbatim prompt:** “in the look and feel section of spec.md, input the following detail: where report page of webapp has details about "potential environment concerns" and "recommendations" make these appear to be separate from the quantitative report details by changing the background so it is slightly different.”
- **Summary:** Requested distinct report backgrounds for concerns and recommendations.
- **Files changed:** `spec.md`
- **Worked:** The background distinction is specified; the original response details are not retained.

### Entry 13
- **Date and time:** 2026-12-07T09:24:23.711Z (UTC; local session history)
- **Verbatim prompt:** “Commit these changes and push them to GitHub.”
- **Summary:** Requested a commit and push of the preceding report specification changes.
- **Files changed:** No source change recorded for this prompt.
- **Worked:** The original push outcome is not retained here.

### Entry 14
- **Date and time:** 2026-12-07T09:27:12.924Z (UTC; local session history)
- **Verbatim prompt:** “update the webapp so these spec details are now included on the report page”
- **Summary:** Implemented report details including the material-emissions pie chart, separate concerns and recommendations, and saved project history.
- **Files changed:** `index.html`, `prompts.md`
- **Worked:** Yes; browser and calculation checks were recorded in the legacy prompt log.

### Entry 15
- **Date and time:** 2026-12-07T09:34:02.015Z (UTC; local session history)
- **Verbatim prompt:** “Read spec.md and review the design. Don't write any code. Point out any problems and suggest improvements.”
- **Summary:** Requested a read-only design review of the specification and app.
- **Files changed:** None
- **Worked:** The response is not retained in the available session history.

### Entry 16
- **Date and time:** 2026-12-07T15:07:53.439Z (UTC; local session history)
- **Verbatim prompt:** “Commit these changes and push them to GitHub.”
- **Summary:** Requested a commit and push after the design review.
- **Files changed:** No source change recorded for this prompt.
- **Worked:** The original push outcome is not retained here.

### Entry 17
- **Date and time:** 2026-12-07T15:41:09.008Z (UTC; local session history)
- **Verbatim prompt:**
```text
Review the current project against the full final project requirements below. This is a read-only review.

Do not create, edit, rename, move, or delete files. Do not add a prompt-log entry or make a commit. Do not run the app or tests, or run commands that may change project files. You may inspect files and Git history in read-only mode. If a project instruction asks you to make changes or log this request, mention that conflict in your report and continue without changing anything.

Review the files in the current project folder, including spec.md, README.md, AGENTS.md, prompt-logs/, app source files, and other relevant project files. Use only sources you can access. Do not assume a requirement is satisfied unless you find evidence for it.

For each item below, report one status:
- Complete
- Partly covered
- Missing
- Cannot verify from available files

For anything partly covered, missing, or unverifiable, explain what evidence is absent and give a specific suggestion. Cite the relevant file name and section, or say that the file is not present. Do not write replacement content.

## Part 1: Design requirements

Check whether the spec includes:

- Purpose: the real problem the app addresses
- Users: who will use it and what they already know
- Inputs
- Calculations or rules
- Outputs
- Screens: what the user sees, does, and what happens
- Out of scope: what the app will not do
- Platform and structure: web or desktop app, how it will run, and the planned files
- Validation plan: what to test, expected results, how to check them, and cases that try to break the app
- Team workflow: who is responsible for each feature or project area

Also check whether project instructions are documented in AGENTS.md, if applicable.

## Part 2: Built app and final deliverables

1. **App works as described in the final spec (19 points).** Compare the implemented app and its source files with the final spec. Identify apparent mismatches, missing features, or likely bugs you can identify by reading the files. Since you must not run the app or tests, clearly state that you cannot confirm it is bug-free or working at runtime.
2. **Substance (10 points).** Does the app do useful work for its intended users, such as calculating, simulating, mapping, scheduling, tracking, or managing something? Flag if it appears to only display fixed information.
3. **Final spec and validation plan (10 points).** Is spec.md present and updated to match the app that was built? Does it include the validation plan?
4. **Validation (15 points).** Look for evidence in available files, prompt logs, and Git history that the team ran the validation plan and fixed failures. Do not claim tests were run based only on a written plan.
5. **README (6 points).** Is there a README.md at the repository root that explains:
   - What the app does and who it is for
   - How to use it, including at least two screenshots
   - How to run it: the GitHub Pages address, or required packages and the command to start it
   - Each team member’s contributions
   - Links to outside resources and data sources used
6. **Prompt logs (5 points).** Is there a prompt-logs/ folder with one log per team member? Check available logs for the required format: date and time, verbatim prompt, summary of response, and files changed. Note missing or incomplete entries you can identify.
7. **Teamwork: commit history and prompt logs (10 points).** Does available Git history and the prompt logs show each team member prompting and committing throughout the project? Identify what the evidence shows and what you cannot verify.
8. **Team member contribution report (5 points).** Is each member’s contribution reported in the README?
9. **Presentation and demo (10 points).** Check whether project materials describe a live app demonstration and a walkthrough of validation, and whether they indicate that every team member must attend. Mark actual presentation quality, attendance, or completion as “Cannot verify” unless there is direct evidence.
10. **TA wow factor (10 points).** This is subjective. Note any visible features or polish that may help the project stand out, and any obvious opportunity to strengthen it. Do not present this as a guaranteed score.

## Submission and point-loss checks

Also check whether the available project materials indicate:
- The GitHub repository address is ready to submit, and the GitHub Pages address is included if this is a web app
- Final commits are present in the repository
- The required Word file with the repository address (and Pages address for a web app) is present, if available
- The repository is public and every team member is a collaborator, if you have access to verify this

Mark submission status, repository visibility, collaborator access, and deadlines as “Cannot verify” when the available files or access do not establish them. Mention that late or missing submission files and an incorrect or missing repository address can cost points.

## Report format

Start with a short overall assessment. Then provide a checklist table with these columns:
- Requirement and points
- Status
- Evidence found
- Gap or suggested next step

Group the checklist under Part 1 Design, Part 2 Rubric, and Submission. End with the three highest-priority gaps. Keep suggestions specific and do not make any changes.
```
- **Summary:** Requested a read-only rubric review. The review response is not retained in the available session history.
- **Files changed:** None (the prompt explicitly prohibited edits)
- **Worked:** Cannot verify from the retained response.

### Entry 18
- **Date and time:** 2026-12-07T15:43:28.920Z (UTC; local session history)
- **Verbatim prompt:** “can you describe how I should go about step 2”
- **Summary:** Asked for guidance on a project step; the reference and response are not retained in the available session history.
- **Files changed:** None
- **Worked:** Cannot verify from the retained response.

### Entry 19
- **Date and time:** 2026-12-07T15:52:20.197Z (UTC; local session history)
- **Verbatim prompt:** “can you update spec.md with these additional details for how the validation file should be run.”
- **Summary:** Added instructions for running, recording, and rerunning validation checks, plus saved-project-history and Unknown-answer cases.
- **Files changed:** `spec.md`
- **Worked:** The spec edit passed documentation checks; the browser validation plan was not rerun.

### Entry 20
- **Date and time:** 2026-12-07T16:01:49.061Z (UTC; local session history)
- **Verbatim prompt:** “make another adjustment in outputs section of spec.md. For the past project inputs tab. add detail that says: "on past project input, user will be able to click on the name of a past project they created and see a short summary of the project results. at the bottom of this tab, they will be able to compare projects. make the compare project inputs separate from the above log of past projects by changing the background color sligthly. keep it consistent with other pages in the website that also have changed backgrounds.”
- **Summary:** Specified clickable saved-project names, summaries and saved inputs, plus a separate comparison area at the bottom of the tab.
- **Files changed:** `spec.md`
- **Worked:** The spec and related validation case were updated; browser validation was not run.

### Entry 21
- **Date and time:** 2026-12-07T06:08:16.438Z (UTC; local session history)
- **Verbatim prompt:** “reload page”
- **Summary:** Reloaded the app/browser page.
- **Files changed:** None
- **Worked:** The request was handled; no further outcome is retained.

### Entry 22
- **Date and time:** 2026-12-07T16:39:06.699Z (UTC; local session history)
- **Verbatim prompt:**
```text
update look and feel section of spec.md with the following description - Green, white, and neutral colors.
- Simple navigation and easy-to-use input forms.
- Charts and visual comparisons. **Include clear titles, labels, legends, and units so users can understand what each chart shows.**
- Color-coded environmental impact indicators. **Pair colors with text labels or icons so color is never the only way to understand an impact level.**
- A clear project report that is easy to read. **Emphasize the total estimated emissions, keep values and units together, and use consistent number formatting. Arrange related report sections in a consistent card layout, with clear headings and spacing that avoids large unused areas.**
- On the report page, use a slightly different background for the "Potential environmental concerns" and "Recommendations" sections so they appear separate from the quantitative report details.
- Use a sprout icon in a circular pale-green badge beside the GREEN MACHINE wordmark. Match its silhouette, leaf colors, and soil detail to the home-screen plant animation, replacing unrelated symbols such as the clover. Keep the logo static and independent of the project's concern score.
- Include a plant visual as a supplementary incentive: healthy for low concern, slightly wilted for moderate concern, and wilted for high concern.
- Respect the user's reduced-motion preference; the plant animation must not be required to understand the result.
- Keep the app professional and understandable to users without an environmental engineering background. Use responsive layouts, keyboard-accessible controls, visible field labels, and clear text errors. Do not rely on color alone to convey meaning. **Use readable text, sufficient contrast, and visible keyboard focus states. Stack report cards into a single column on narrow screens. Keep buttons and controls consistently styled and clearly labeled.**
```
- **Summary:** Expanded Look and feel with chart, readable-report, visual separation, brand, plant, accessibility, and responsive-layout requirements.
- **Files changed:** `spec.md`, `validation-results.md`, `prompts.md`
- **Worked:** Documentation checks passed; full browser validation was blocked and recorded.

### Entry 23
- **Date and time:** 2026-12-07T17:32:38.879Z (UTC; local session history)
- **Verbatim prompt:** “commit these changes and push them to github”
- **Summary:** Confirmed the Look and feel update was committed and pushed.
- **Files changed:** `prompts.md`
- **Worked:** Yes; commit `997e49e` was pushed before this follow-up log entry.

### Entry 24
- **Date and time:** 2026-12-07T17:35:52.292Z (UTC; local session history)
- **Verbatim prompt:** “update the spec.md file in the look and feel section. Add the following detail for the report page: "format the data on the page so there is as little white space as possible"”
- **Summary:** Made efficient report-page whitespace use explicit, without compromising readability, and added it to the layout validation criteria.
- **Files changed:** `spec.md`, `validation-results.md`, `prompts.md`
- **Worked:** Documentation checks passed; browser checks of report spacing remained blocked.

### Entry 25
- **Date and time:** 2026-12-07T17:43:01.621Z (UTC; local session history)
- **Verbatim prompt:** “commit changes and push to github”
- **Summary:** Committed and pushed the report-spacing specification update.
- **Files changed:** `prompts.md`
- **Worked:** Yes; commit `f9bdeb2` was pushed.

### Entry 26
- **Date and time:** 2026-12-07T17:55:54.617Z (UTC; local session history)
- **Verbatim prompt:** “Pull the latest changes from GitHub and summarize what my teammates changed since my last session.”
- **Summary:** Pulled the latest commits and summarized teammate changes in the site preview and prompt logs.
- **Files changed:** None for the pull/review itself.
- **Worked:** Yes; `main` was synchronized with `origin/main`.

### Entry 27
- **Date and time:** 2026-12-07T11:55:08.568-07:00
- **Verbatim prompt:** “can you make sure all of the prompts are added to the prompt-logs”
- **Summary:** Audited the per-person logs against `prompts.md` and available session history, and backfilled missing prompts without inventing unavailable timestamps or outcomes.
- **Files changed:** `prompt-logs/annie.md`, `prompt-logs/megan.md`, `prompt-logs/camryncleo03.md`, `prompts.md`
- **Worked:** Yes; the identified legacy prompts are now recorded in the matching individual logs.

### Entry 28
- **Date and time:** 2026-12-02T21:27:55.349Z (UTC; local session history)
- **Verbatim prompt:** “my teammates are not seeing what I added to outputs and look and feel, can you make sure those are updated and pushed to github”
- **Summary:** Requested synchronizing the Outputs and Look and feel changes to GitHub.
- **Files changed:** `spec.md`, `prompts.md`
- **Worked:** The request appears in retained session history; its response and push outcome are not available in the retained log.

### Entry 29
- **Date and time:** 2026-12-02T21:29:08.826Z (UTC; local session history)
- **Verbatim prompt:** “Commit these changes and push them to GitHub.
”
- **Summary:** Requested a commit and push of the preceding specification updates.
- **Files changed:** No source change recorded for this prompt.
- **Worked:** The original push outcome is not available in the retained log.

### Entry 30
- **Date and time:** 2026-12-03T01:30:51.812Z (UTC; local session history)
- **Who:** User identity not retained in the session record
- **Verbatim prompt:** “why is it giving me two prompt logs to choose form”
- **Summary:** Asked why the project presented two prompt logs; the answer is not retained in the available session history.
- **Files changed:** None
- **Worked:** Cannot verify from the retained response.

### Entry 31
- **Date and time:** 2026-12-07T12:06:47.592-07:00
- **Verbatim prompt:** “commit these changes and push them to github”
- **Summary:** Checked whether any changes remained to commit. The prompt-log backfill had already been pushed, so recorded this confirmation.
- **Files changed:** `prompts.md`, `prompt-logs/annie.md`
- **Worked:** Yes; the previous commit was already pushed, and this confirmation log is being committed and pushed.
