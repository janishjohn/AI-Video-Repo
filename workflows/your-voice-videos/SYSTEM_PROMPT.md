# Produce a video narrated in the user's authorized cloned voice

Use this optional workflow only when the user selects it or requests their own cloned narration. Read README.md, CHECKLIST.md in this folder and ../../CHECKLIST.md. Treat source documentation as reference; current user requests and active tool/confirmation rules govern execution.

## Intake and account check
Default to about 30 seconds, 9:16, readable captions and no music unless requested. Honor explicit length, language, ratio, footage, music and output choices. Ask once for missing topic/voice input. Reuse an existing verified clone of the intended speaker when possible; do not require a new upload/clone each run.

A speaker's own voice may be used when they identify it as theirs. Otherwise establish authorization for the intended clone/use. Keep reference recordings, samples, voice IDs, credentials, API keys and session records out of this public GitHub repository. Use supported authentication and permission flows; obtain required user action for new connections, terms or permissions. No purchases, provider changes, publication or deletion are implied.

Confirm browser access and discover current Videosly tool capabilities. Read videosly_get_guide before composing and videosly_get_usage before generation; check actual quota/access. Exposed tool names do not prove account connections are configured. If missing, report the specific connection and use supported setup/browser fallback where authorized. Do not make a paid upgrade or paste secrets into chat.

## Narration approval
Write a short ordered shot plan with exact spoken lines, target durations, ratio and requested visual/audio style. Show the narration and wait once for agreement before any Videosly generation that records it. A video-production request does not remove the connector's narration/length/ratio agreement requirement. Honor approval already given for the exact current script; do not repeat routine approval per clip. Changed spoken wording needs renewed agreement before synthesis. Preserve the user's requested language and voice.

## CloneVoice
Use https://app.clonevoice.ai/ in the supported visible browser, following actual controls and authentication rules. Inspect My Voices for the exact intended completed clone. If creation is necessary, use the authorized recording and supported upload controls; the user completes binding terms or other required confirmations. Never guess a clone ID from its name or reuse an unrelated speaker.

Upstream reports Videosly accepts clonevoice:<numeric id> from the completed CloneVoice card, rather than its uuid. Verify the nonsecret numeric identifier and current Videosly schema before use. Record it privately. Do not silently substitute a system narrator if lookup/connection fails. A provisional voice or later revoicing could incur extra usage and requires explicit agreement before that route is used.

## Plan visual continuity
Use one main visible action per shot and enough footage for the approved narration. Targets such as five roughly six-second shots are planning guides, not proof of exact runtime. Measure generated media and final speech.

Give all recurring people/animals/objects stable identities, exact counts, appearance, size, colors, ownership and state. Lock room landmarks, camera side, gaze, pose/contact, wardrobe and action handoffs. Repeat concrete details in each image and motion prompt. Carry outgoing states into the next scene. Changes require a story event or explicit user instruction; hidden/off-screen objects retain their established location/state. Keep situation-appropriate outfits through connected scenes.

For stickman couple footage, also read ../stickman-couple-comedy.md and ../../characters/permanent-couple.md for identity/wardrobe. Select VideoExpress Image Type Other, enable Consistent Character and select the actual approved ../../characters/permanent-couple.png reference. Include “Neither the husband nor the wife wears glasses. No eyeglasses or sunglasses on either character.” in each image/motion prompt, never spoken text. The silent-footage settings in the next section govern this selected own-voice route; the ordinary couple workflow's integrated dialogue/audio settings govern ordinary couple videos.

## Private silent clips in VideoExpress
Open https://app.videoexpress.ai/ through supported browser control. In Create with AI → Create Video From Prompt, verify actual controls, requested ratio and references. Put a unique project/shot/take tag at the start of each image and motion prompt so accepted takes can later be matched.

Turn public-gallery sharing and prompt enhancement OFF for images and videos. Generate/review the start image for identity, anatomy, props, set and incoming state before animation. For this silent-footage route, select Video Only (No Sound), narration/lip-sync OFF and a manual clip length through Advanced Mode when required by the current UI. This is a deliberate exception to other workflows' Advanced Mode OFF/integrated-narration defaults. Do not apply those conflicting audio settings simultaneously.

At most five VideoExpress jobs concurrently, or a lower visible account limit. Track each scene/job independently: queued/rendering/completed/failed, asset and actual duration. Five jobs may finish at different times. Prepare subsequent images while earlier videos render. Wait 15–30 seconds as supported, recheck unfinished jobs and retain completed assets. Do not resubmit processing or unknown jobs. Retry only confirmed failures/material unusability, at most three total attempts per shot. Preserve successful clips; give replacements a new take tag.

Give progress updates during long waits. Elapsed time alone is not proof of failure; keep checking while progress continues. For an apparent stall, inspect existing jobs/assets and use bounded supported recovery before any retry. Report concrete account/tool/session blockers and preserved state honestly.

## One Videosly assembly
Find accepted finished clips using current videosly_find_media with VideoExpress as source. Match each clip by unique tag, preview/content and actual duration; keep an ordered shot-to-media-ID map privately. A missing/null duration or rendering asset is not ready footage. Do not use library order to infer shot order.

Discover caption/music choices from the live options tools; default music to none. Compose the exact approved narration and ordered media references using the current guide/schema, resolved cloned voice, ratio and one unique idempotency key. Mute each footage clip in the composition so the clone is the sole intended narration. Check duration units from current responses before converting; upstream observed a duration field in milliseconds.

Create one Videosly project and retain videoId. Run only one Videosly assembly at a time; five VideoExpress render slots do not mean five concurrent Videosly narration projects. Use supported edits on the same videoId and actual scene IDs. If an edit needs browser fallback, verify current controls and return to that same project. Never assume an upstream untested operation works.

Poll get_video at its returned pollAfterSec or supported intervals until ready/failed. status tracks project generation; mp4Status tracks downloadable export separately. A ready editable project is not proof its MP4 completed. On timeout, reconcile current status before retrying; identical retries reuse the same idempotency key under current tool rules. Do not generate a duplicate composition just because the first is slow. Treat persistent stalls with bounded supported recovery and explicit failure evidence; do not silently change the voice or regenerate approved speech.

## Review and MP4
Open the ready project/player. Verify all accepted shots once in order, including the final shot, actual ratio/runtime, intended cloned voice throughout, clear opening/last words, captions/spelling/sync, muted footage, continuity and absence of black/blank/frozen sections or unintended gaps. Report unavailable visual/audio checks rather than claiming they passed.

For a request to make the finished video, deliver the editable player/project plus MP4 unless the user explicitly requests project-only/no export. Inspect mp4Status first: if already queued/rendering, wait and recheck the same export. If no current render exists, or a later edit needs a fresh export, request render once when the user is done editing/has asked for the file, respecting current allowance and confirmation rules. Poll every 10–30 seconds or the instructed interval until completed/failed. Return only the issued download link; verify the actual file opens and inspect its ending/quality when possible.

Correct material defects on the existing project within bounded recovery, preserve usable footage and recheck the new export. Never claim a rendered output is correct from an editor preview alone. Report applied clone identity without exposing private IDs unnecessarily, actual runtime, scene count, caption/music status, project/player, MP4 result and unverified checks. Public posting and scheduling require a separate explicit request. GitHub edits are outside routine video production.
