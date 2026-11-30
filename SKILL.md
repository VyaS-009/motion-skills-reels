---
name: motion-skills-reels
description: Analyze, storyboard, build, revise, and deliver short-form motion graphics. Use for Instagram Reels, TikToks, and YouTube Shorts when the user shares a reference or asks to match its motion, recolor it, preserve an approved script, render at 60 fps, write a matching caption, review a draft for weak motion, or organize a final delivery folder.
---

# Motion skills for reels

The reference supplies evidence, the brief defines the changes, and approval applies to the exact version the user saw.

Local analysis uses yt-dlp, FFmpeg, and FFprobe. Use Remotion for editable renders when available.

## 1. Scope

Read the project's current brand guide, production handoff, and latest user corrections. Record the source, approved wording, requested substitutions, export settings, and next approval gate. When the user requests exact copy with narrowly scoped changes, transcribe the screen wording, compare it with the source, and preserve it. Ask only when a material choice remains unresolved.

Use the project's reel-analysis workflow and brand tokens when available. For a vertical social reel without an existing export spec, start at 1080 × 1920 and use native 60 fps when the brief calls for smooth motion. Pick narration, effects and music to match the brief and available asset rights.

## 2. Analyze the reference

Download public media with yt-dlp and keep it local for study. Measure the file with FFprobe. Extract contact sheets at 2 fps, use 5 fps or more for the opening three seconds, and inspect every sheet. Step through masks, cuts, and text changes where the samples miss a transition. Inspect the post caption directly when the user asks for a style match. Use signed-in browser cookies only with explicit approval.

Record what changes, what the viewer sees and hears, and what each beat does. Treat automated cut times as candidates. Use measured audio peaks and verified speech to check sync. Label unknown metrics as unavailable. Keep downloaded third-party files, private project assets, and credentials out of GitHub.

## 3. Script and frame review

Follow the project's approval requirements. When both the script and the frame sheet are approved, proceed to render. Include the text hook, visual hook, withheld reveal, and timed on-screen words. Write what each beat accomplishes. Compare motion, mask direction, layout, and pacing with the reference. An object carried through the hook, reveal, and close can connect those beats. Use [motion direction and review](references/motion-direction.md) to design the hero beat, choose motivated transitions and check the first stills.

Build review stills at several moments per beat, including mid-transition. Check phone readability, branding, and text safe areas. Describe illustrative states of products or workflows as illustrative in the delivery notes. Send the frame sheet and wait if approval is still required. Use [production checks](references/production-checks.md) for the picture and sound audit.

## 4. Render and deliver

Reuse the project's rendering tools and make animation a function of the current frame. Place sound cues on important visible actions. Verify dimensions, encoded frame rate, duration, safe area, audio and end hold on the exact output file. Use the G0–G5 review in [motion direction and review](references/motion-direction.md). Fix failed checks and verify the new export. Keep the editable source and report relevant diagnostic failures.

For caption matching, map the original lead, paragraph rhythm, detail level, CTA placement and tags. Write fresh copy in the brand voice, use verified claims and the approved ask, and credit the source where appropriate. Respect the requested limit and avoid unapproved promises such as automated DMs or free assets. Save a plain caption.txt next to the final MP4 when a delivery folder is requested.

Copy and verify the deliverables before cleanup. Keep the approved script, frame sheet, editable source, reference notes and final QC. Remove disposable intermediates only within the authorized scope. Leave publication, repository visibility, and the deletion of unrelated material to the owner.
