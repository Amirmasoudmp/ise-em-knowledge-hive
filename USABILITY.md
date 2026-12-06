# Usability review and cognitive walkthroughs

Review completed December 6, 2026. Reviewed app commit: `fb4afe3bbda616fcd893bb3d5116d87e04cf7d93`.

This was an expert review and browser-based task walkthrough, not a study with recruited participants. The observations below concern interaction and layout, not validation of the editorial BoK-to-EM mappings.

## Findings and changes

| Finding | Impact | Change |
|---|---|---|
| The original Human Factors side panel had 667 px of content in a 345 px scrolling region. | Readers had to discover a second scrollbar and move repeatedly between the map and panel. | Removed the side panel. Click opens a stable topic dialog with one scroll surface, a visible selection action, and previous/next controls. |
| Keyboard focus moving to a different area replaced the original preview. | Readers could lose the topic they were reading; preview and selection were conflated. | Hover only provides visual feedback. Opening details and adding an area are separate, labeled actions. |
| All major tasks, resource sections and decorative headlines competed on one long page. | The next action was difficult to identify. | Show one of three steps at a time: Areas, Habits, Activity. Use one system font and short functional headings. Move supporting information into disclosures. |
| Selection did not make the next action sufficiently prominent. | Users could miss how to continue. | Sticky action bar, counts, explicit instructions and a brief two-cycle highlight. Highlights can be disabled and respect reduced-motion preferences. |
| Small-screen testing found overflowing step labels and a topic window narrower than the viewport. | Some navigation labels were clipped and reading space was wasted. | Compact step controls, full-width mobile topic dialog and larger honeycomb cells below 420 px. The list alternative uses full-width rows on small screens. |
| An existing activity could become inconsistent with changed choices. | Readers might use an outdated scenario. | Display a clear changed-choices notice and an Update activity action. |

## Cognitive walkthroughs

For each task, the review considered whether the goal was clear, whether the required action was visible, whether its label matched the goal, and whether the resulting feedback was understandable.

| User and task | Expected path | Observed outcome |
|---|---|---|
| First-time professor: read Human Factors topics without selecting it. | Open the hexagon, read topics, close with Escape. | Eight topic summaries displayed. Opening did not select the area. Escape closed the dialog and restored focus to the originating hexagon. |
| Professor: create a 30-minute classroom activity combining two areas and three habits. | Add Work Design and Human Factors, continue to Habits, select three habits, build an activity. | One step visible at a time; counts and actions updated. Four illustrated stages displayed with 5 + 8 + 10 + 7 minutes and related resource links. |
| Professional: correct a selection mistake. | Clear selected areas, then Undo. | The two prior selections returned; continuation was enabled again. |
| Student: find a specific topic. | Search “fatigue,” open its result; try an unmatched search and clear it. | The relevant Human Factors area appeared. Empty results had a Clear search action. Search did not erase selections. |
| Instructor: change the activity length after generation. | Change to 15 or 50 minutes, then Update. | Stale activity notice appeared and cleared after updating. Stage times totaled 15 and 50 respectively. |
| Phone-width reader: browse a lower honeycomb area and continue. | Open details, read, close, select habits and create an activity. | Full-width topic view, persistent footer actions, no nested topic scroller, and a stacked activity workflow. |

## Verification performed

- Live Chrome browser: selection, browsing between topics, empty-state guards, search, list view, select-all habit controls, individual habits, undo, generation, stale-result updates, example variation and Copy confirmation.
- Keyboard: Enter opens an area; Escape closes it and restores focus; tab navigation cycles back into the dialog controls.
- Desktop Human Factors dialog: all eight summaries fit in a 585 px dialog with no internal overflow at the tested desktop viewport.
- Responsive preview widths: 320, 390 and 768 px. Final document scroll width matched available content width (305, 375 and 753 px with desktop scrollbars), so no horizontal page overflow was observed.
- At 320 px, the topic dialog covered the iframe viewport; its footer remained visible. Descendant scrolling regions inside the dialog: zero.
- Turning off Highlight next steps applied the no-motion state.
- JavaScript syntax, unique HTML IDs, complete document output and self-contained scripts checked.
- GitHub Pages deployment succeeded and the new app was verified at the public URL.

The [responsive preview](https://amirmasoudmp.github.io/ise-em-knowledge-hive/tests/responsive.html) makes narrow-layout checks repeatable. It does not emulate device hardware.

## Limits and next validation

No physical-device touch testing, screen-reader user testing, participant timing, SUS scoring, or browser-matrix certification was performed. Print/PDF output and external card/chapter content were not revalidated in this interface-focused revision. A useful next study is to ask three to five educators or students to read a topic, combine two areas and three habits, and revise an activity without assistance; record wrong turns and recovery attempts.
