# Production checks

## Source and scope

- Record the source, allowed changes, approved text, output folder and approval status.
- Inspect the full contact sheets, especially the first second, transitions, matched sound events and last frame. Keep missing metadata out of claims. For speech, cross-check the transcript against the source.
- For a reference caption, note the opening CTA or hook, short-paragraph rhythm, concrete build details, and tag placement. Use the approved CTA and stay under the requested length.

## Picture and sound

- Drive movement from the composition frame in Remotion. Make both the review sheet and final render at the intended timebase.
- Use the delivery aspect ratio, frame rate, and platform safe area specified for the project. For a 1080 × 1920 vertical review, x=60 to 960 and y=245 to 1536 is a conservative starting overlay. Check the intended platform UI. Inspect masks and full-bleed effects separately from clipped text.
- Respect each sound's internal sync point and decode 24-bit WAVs correctly. When the project has no loudness spec, around −14 LUFS and at or below −2 dBTP is a practical starting point. Measure after AAC encoding. Check half-second gaps against the intended sound design.
- Review four decoded moments per beat and the exact state changes. Look for overlaps, intentional partial masks, mobile-readable copy and the settled close. For a short CTA, try a 0.6 to 1.4 second resolved hold and adjust for reading time.

## Checks

```sh
ffprobe -v error -show_entries format=duration:stream=codec_name,width,height,r_frame_rate,avg_frame_rate,nb_frames -of compact final.mp4
ffmpeg -hide_banner -i final.mp4 -af "ebur128=peak=true" -vn -f null -
ffmpeg -hide_banner -i final.mp4 -af "silencedetect=noise=-45dB:d=0.5" -vn -f null -
```

Use the [motion direction and review guide](motion-direction.md) for Motionmaxxing's G0–G5 checks and renderer-specific evidence. Run Earshot when installed. Record when an automated check flags the approved synthesis or absence of music separately from sync failures. When the safe-area script assumes a single background, supplement with an overlay on decoded frames.

## Delivery

Verify the final video and caption in the named directory. Compare local hashes after copying. Recycle only known duplicates, scratch media, and intermediate exports after verification. Preserve creative source, analysis, approvals and final QC.

## References

- Skill structure and progressive disclosure. [Anthropic’s Skill Creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)
- Deterministic animation timing. [Remotion frame API](https://www.remotion.dev/docs/use-current-frame)
- Export settings. [Remotion render CLI](https://www.remotion.dev/docs/cli/render)
- Scene, loudness and silence analysis. [FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html)
- Export review and motion hold checks. [Motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing)
