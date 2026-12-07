# Prompt Log

The local `git config user.name` value is unset. The repository's existing Annie prompt log identifies Annie Thompson as the active user.

## Entry 1
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “update the webapp so these spec details are now included on the report page”
- **What changed:** Added a proportional material-emissions pie chart, visually separated environmental concerns and recommendations, and a report tab for browser-saved project inputs with a comparison view.
- **Worked:** Yes. Local browser checks passed for the calculation fixtures, unit equivalence, report history and comparison, thresholds, input validation, CSV failure handling, accessibility, and responsive layout.

## Entry 2
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “Read spec.md and review the design. Don't write any code. Point out any problems and suggest improvements.”
- **What changed:** No code. Reviewed the specification and current report UI; design feedback is provided with the task outcome.
- **Worked:** Yes.

## Entry 3
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “Commit these changes and push them to GitHub.”
- **What changed:** Prepared the validated report-page changes and prompt log for commit and push.
- **Worked:** Yes; commit and push are verified in the task outcome.

## Entry 4
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “in spec.md fil edit the project history detail under outputs. Simplify the past project inputs tab so it is a list of projects for the past that you can click on to remember the data. remove the compare inputs feature.”
- **What changed:** Updated the Outputs requirement to specify a clickable list of past projects that displays saved inputs, and explicitly exclude input comparison.
- **Worked:** Yes; the Outputs requirement now describes the simpler history-list interaction.

## Entry 5
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “Commit these changes and push them to GitHub.”
- **What changed:** Confirmed the Outputs update was already committed and pushed as `6134eed`; no source changes were pending.
- **Worked:** Yes; `main` was already synchronized with `origin/main`.

## Entry 6
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “update the prompts-log, so these recent changes are documented”
- **What changed:** Added Annie prompt-log entries for the past-project history spec update and the follow-up commit verification.
- **Worked:** Yes; both recent events are now documented.

## Entry 7
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “can you update spec.md with these additional details for how the validation file should be run.”
- **What changed:** Added instructions for running the validation checks in both environments, recording test setup and outcomes, preserving evidence, and rerunning failed cases. Added a saved-project-history check and clarified which scored inputs offer Unknown.
- **Worked:** The spec edit and documentation checks passed. The full browser validation plan was not rerun; the inspected Pages history tab still displayed input-comparison controls, contrary to the updated spec.

## Entry 8
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “open the webapp in browser so we can review the website.”
- **What changed:** Opened the deployed GitHub Pages app in a new browser tab. The local preview was unavailable because its server refused the connection.
- **Worked:** Yes; the deployed site opened for review.

## Entry 9
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “log all of these changes in prompt-inputs and commit. push them to github has well”
- **What changed:** Recorded the recent validation-spec update and browser-opening request in this prompt log. No file named `prompt-inputs` exists, so used the project-standard `prompts.md`.
- **Worked:** Yes; documentation checks passed, and the changes were committed and pushed.

## Entry 10
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “make another adjustment in outputs section of spec.md. For the past project inputs tab. add detail that says: "on past project input, user will be able to click on the name of a past project they created and see a short summary of the project results. at the bottom of this tab, they will be able to compare projects. make the compare project inputs separate from the above log of past projects by changing the background color sligthly. keep it consistent with other pages in the website that also have changed backgrounds.”
- **What changed:** Updated Outputs to require clickable project names, short result summaries, and a visually distinct comparison section at the bottom of Past project inputs. Updated the corresponding validation case.
- **Worked:** The spec edit passed documentation checks. Browser validation was not run.

## Entry 11
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “pull changes from github then open the updated app”
- **What changed:** Pulled the latest GitHub changes and opened the updated deployed app for review.
- **Worked:** Yes.

## Entry 12
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “adjust the describe project site page. Make it so existing land type and is the project within 300 feet of waterway dropdown box are not the same line. Below the is the project within 300 feet of a waterway create a graphic that represents their project area based on their answers. Start with a basic landscape that looks like the existing land type selection. If it is within 300 feet of waterway add some form of water to the graphic. If not leave the graphic as is. If vegetation will be removed add some trees/vegetation to the graphic. If not leave the graphic as is.”
- **What changed:** Put the waterway selector on its own row and added a live landscape preview that changes with land type, waterway proximity, and vegetation-removal answers. Added the matching specification check.
- **Worked:** Yes; local and deployed preview checks passed. The unrelated calculation, input-edge, history, CSV-failure, and accessibility cases in the full specification were not rerun.

## Entry 13
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “when the answer to the questions of waterway and vegetation are yes don't lett the added trees or water cover the foundational parts of the original landscape. Keep them to the side or adjust the original landscape to move the key features away form where the trees or water would be added. Also don't have words giving a description of the graphic”
- **What changed:** Reserved separate side areas for the water and tree overlays, repositioned land-type details into the open center, removed the visible caption, and kept the dynamic scene label for screen readers. Updated the specification and validation plan.
- **Worked:** Yes; local and deployed preview checks passed. The unrelated calculation, input-edge, history, CSV-failure, and accessibility cases in the full specification were not rerun.

## Entry 14
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “Adjust the format of the questions to how it was before the graphic was added and keep the graphic kind of small and below the waterway questions”
- **What changed:** Restored the original two-column layout for the land-type and waterway questions, kept vegetation on the next form row, and reduced the centered illustration below the environmental questions.
- **Worked:** Yes; local and deployed browser checks passed for the restored two-column question layout, compact centered preview, all seven land types, Yes/No/Unknown overlays, and mobile overflow.

## Entry 15
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “make it so the dropdown box for existing land type and project within 300 feet are on the same line. Make the graphic be a square below the 300 feet of waterway question and next to the vegetation questions”
- **What changed:** Kept land type and waterway on one row, placed a square landscape preview beside the vegetation question on the following row, and updated the site-preview requirement and validation expectation.
- **Worked:** Local and deployed browser checks passed for the shared land-type/waterway row, square preview beside vegetation, all seven land types, Yes/No/Unknown overlays, and mobile layout.

## Entry 16
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “make the graphic in the same spot but make it more rectangular or make it not so tall so it doesn't extend the info box very far past the questions”
- **What changed:** Kept the preview beside vegetation and below the waterway question, changed it to a compact landscape aspect ratio, and shortened the visible scene so the form panel extends less below the questions.
- **Worked:** Local and deployed browser checks passed. The preview stayed beside vegetation below the waterway question and its height was cut in half.

## Entry 17
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “In the graphic of the landscape removed the hill that is in the back so there is only the lighter colored one”
- **Clarification:** Keep the darker foreground ridge and remove the lighter rear hill.
- **What changed:** Removed the lighter rear-hill shape and its land-type-specific styling, leaving the foreground ridge as the single landscape hill.
- **Worked:** Local and deployed browser checks passed; the lighter rear hill is removed and the darker foreground ridge remains.

## Entry 18
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “without obstructing the vegetation or water add more of the distinctive features that show each of the different landscapes are different from the others”
- **What changed:** Added clearer crop rows, desert cacti and rocks, forest trees, grassland seed heads, mixed scrub and flowers, developed-site details, and wetland pools and reeds in the center area, away from the optional side overlays. Updated the site-preview requirement and validation expectation.
- **Worked:** Local and deployed browser checks passed for all seven distinct scenes, overlay separation, all answer states, and mobile layout.

## Entry 19
- **Date:** 2026-12-07
- **Who:** Megan Johnson (`git config user.name`)
- **Prompt:** “push all changes to github”
- **What changed:** Confirmed the app and validation updates were already pushed to GitHub and recorded this request in the prompt log.
- **Worked:** Yes; pushed this prompt-log entry after confirming the repository was synchronized.

## Entry 20
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “update look and feel section of spec.md with the specified colors, chart clarity, report layout and formatting, branding, plant, accessibility, and responsive-layout requirements.”
- **What changed:** Expanded Look and feel with chart, non-color, report layout, readability, contrast, keyboard focus, and narrow-screen requirements. Updated the accessibility and layout validation case while preserving the existing site-illustration requirements.
- **Worked:** The specification edit and whitespace check passed. Full browser validation was blocked: local form interaction timed out, and the deployed page had an existing saved draft and an unconfirmed version.

## Entry 21
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “commit these changes and push them to github”
- **What changed:** Confirmed the look-and-feel specification changes were already committed and pushed; no source changes needed to be recommitted.
- **Worked:** Yes; `main` was up to date with `origin/main`.

## Entry 22
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “update the spec.md file in the look and feel section. Add the following detail for the report page: "format the data on the page so there is as little white space as possible"”
- **What changed:** Made the report page's compact use of white space explicit and included it in the accessibility and layout validation criteria.
- **Worked:** The specification edit passed whitespace checks. Browser validation was not completed; the report-specific check remains blocked pending a safe, fresh test profile and confirmed deployment version.

## Entry 23
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “commit changes and push to github”
- **What changed:** Preserved the pending Outputs wording change and aligned the saved-project comparison validation case to compare project outputs.
- **Worked:** Documentation checks passed. Browser validation of saved-project comparison was blocked because the deployed browser contained an existing draft and local form interaction had previously timed out.

## Entry 24
- **Date:** 2026-12-07
- **Who:** Camryn Cleo Marshall (`git config user.name`)
- **Prompt:** “Pull the latest changes from GitHub and summarize what my teammates changed since my last session.”
- **What changed:** Fast-forwarded `main` to the latest GitHub commit and summarized the incoming site-preview, report-history/chart, CSV-loading, specification, and validation updates.
- **Worked:** Yes; `main` is synchronized with `origin/main`, and the local prompt-log edit was preserved.

## Entry 25
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “can you make sure all of the prompts are added to the prompt-logs”
- **What changed:** Compared the per-person prompt logs with the legacy prompt list and retained session history, then backfilled the missing records and marked unavailable timestamps or outcomes.
- **Worked:** Yes; all identified prompts were added to their respective member logs.

## Entry 26
- **Date:** 2026-12-07
- **Who:** Annie Thompson (`git config user.name` is unset)
- **Prompt:** “commit these changes and push them to github”
- **What changed:** Confirmed the prompt-log backfill was already committed and pushed; recorded this follow-up.
- **Worked:** Yes; commit `c257861` was on GitHub before this prompt-log update.

## Entry 27
- **Date:** 2026-12-07
- **Who:** Camryn Cleo Marshall (`git config user.name`)
- **Prompt:** “Commit my changes and upload them to the github repository”
- **What changed:** Committed the pending report screenshot and Camryn prompt-log edits, along with this request log entry.
- **Worked:** Yes; commit `9457df3` was pushed to `origin/main`.
