# Motion direction and review

This guide adapts design and review techniques from [Motionmaxxing by Tejash Makwana](https://github.com/Tejashmakwana/motionmaxxing). If that skill is available, read its judgment and tools references for the job. Use the project's chosen renderer. The checks below work with Remotion, HyperFrames, HTML/GSAP, or an editor export.

## Before animating

1. Write the viewer's problem, audience, desired action and emotional change in one line each. Ground the idea in something particular to the subject, such as a real interaction, material, interface, phrase or result. For new concepts, sketch three distinct approaches and pick the one with the strongest visible proof. For a scoped reference adaptation, use the approved sequence.
2. Choose one focal action per beat. Write what the viewer should understand, what they can see that supports it, and how the beat leads into the next. Carry an object or gesture across a cut when it helps. Reserve the largest change in scale, framing or sound for the main reveal.
3. Define the stage, depth, light, texture, typography and accent behavior before drawing individual shots. Make the hero frame and its hardest transition first. Check a thumbnail, the midpoint of the transition and a frame with the headline hidden. The picture should still show an action or a result.
4. Time arrivals to decelerate into place and exits to accelerate away. Start with a crisp move of about one third of a second if the material suits it. Convert timing in seconds to the composition's frame rate. Keep one visual motion and blur style. Use speech or meaning to time whole words, and save character-by-character typing for a real input action.
5. Cue sound to meaningful changes in picture. Give a reveal time to breathe. For interface proof, zoom into the control and show its result. Use private or illustrative data only as the brief allows, then describe the provenance in the delivery notes.

Storyboard columns: time range, viewer takeaway, visible action or evidence, focal point, transition into the next beat, and sound cue.

## Review the exported video

| Gate | Check | Evidence |
| --- | --- | --- |
| G0 | The file decodes, shows actual motion, matches planned duration and contains audible sound when planned. | Motionmaxxing `look.py` and format metadata. |
| G1 | Interface proof is readable at phone size. The upstream starting target is UI text at least 4% of frame height and a UI fragment about 55% of frame width or intentionally cropped. | Inspect the decoded frames. For films without UI, apply the readability check to the main evidence and record the UI threshold as inapplicable. |
| G2 | No unintentional flat section longer than three consecutive frames under the upstream detector. | Use `look.py`. Examine flagged frames for a broken compositing layer or edit. |
| G3 | For the upstream check, the settled close holds up to 1.4 seconds and the last shot takes up at most 25% of runtime. | Use `look.py`. For wipes or subtle hard cuts, supply an accurate authored cut log with `--events` and verify it against the rendered picture. |
| G4 | The eye has one clear target. If two panels appear, give one at least twice the area or move the frame between them. | Inspect the sheet and transition frames. |
| G5 | Remove decorative corner labels, placeholder cards, presentation layouts and interface chrome that contributes no story information. | Use upstream `lint.mjs` for compatible HTML. Inspect frames manually for video-editor, canvas and other outputs the linter cannot see. |

On an installed Motionmaxxing checkout, point these commands to the actual tool path. Set `--expect` to the approved duration. Add `--expect-audio` when sound is planned.

```sh
python "/path/to/motionmaxxing/scripts/look.py" final.mp4 --out look --expect 20 --expect-audio --strict
node "/path/to/motionmaxxing/scripts/lint.mjs" film/index.html
```

Read the contact sheet, mid-change frames, and the reported gaps, hold length and sync. A motion score is a diagnostic. Record computed results, visual judgments, and unavailable checks in the delivery notes. If the tools are unavailable, use FFprobe, FFmpeg and decoded stills and identify which upstream gates were not run. Fix clear failures and rerun the checks on the file you will deliver. Keep user-approved style choices and report any difference from the upstream benchmarks.
