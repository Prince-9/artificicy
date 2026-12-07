# Premiere / After Effects Dynamic Link

## Diagnose before clearing caches

1. Read the **actual saved Premiere project** media path and linked composition. Saved project XML may lag unsaved editor state.
2. Read `app.project.file.fsName` from the live AE session. Compare it character-for-character with the linked path.
3. Confirm the relevant nested comp instance/source ID, scene in/out and source time.
4. Save a fresh `File(canonicalPath)` explicitly. Verify that file's timestamp and read back AE's actual path.
5. Confirm the latest animation exists in the linked master itself, not only a different duplicate/precomp.

### Real failure: checkpoint file instead of linked AEP

The production session initially suspected caching because Premiere's saved XML pointed to the correct deliverable. A live AE probe then showed the actual active file was a checkpoint (`Before_Gaze_Line_Sync.aep`). Latest changes were being saved there. Explicitly saving the current edited project into the linked canonical AEP resolved the path mismatch.

**Do not call this a cache problem until paths have been checked.** Avoid checkpoint Save As operations while working through Dynamic Link; copy a canonical saved AEP to the checkpoint instead.

## If paths and current master are correct

- Ensure compatible AE/Premiere major versions.
- If Render and Replace was used, restore the unrendered clip to return to the live composition.
- Save and reopen the Premiere project if its preview remains stale.
- Handle preview/cache management through the user's approved editor workflow. Do not indiscriminately delete caches or kill Dynamic Link processes while other projects may be using them.
- If the user forbids Windows UI control, use scripting/read-only inspection and give the precise remaining Premiere step rather than taking over the desktop.

## Official references

- [Sharing with Dynamic Link](https://helpx.adobe.com/sa_en/premiere/desktop/use-premiere-with-other-apps/working-with-other-adobe-applications/share-assets-between-after-effects-and-premiere-using-dynamic-link.html)
- [Render and Replace](https://helpx.adobe.com/premiere/desktop/render-and-export/render-sequences-for-playback/render-and-replace-media-in-a-sequence.html)
- [Restore Unrendered](https://helpx.adobe.com/nz/premiere/desktop/render-and-export/render-sequences-for-playback/replace-rendered-clips-with-original-media.html)

A file-path check is evidence about the saved project, not a claim that the current Premiere playback was observed. State that distinction in the handoff.
