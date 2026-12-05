# Your voice videos: CloneVoice + VideoExpress + Videosly

Add your own cloned narration to VideoExpress visuals, assembled as one editable, captioned Videosly project. This is an optional workflow in AI-Video-Repo; it is not a separate GitHub fork or an installed skill.

## What you need
- A browser-capable agent with access to CloneVoice and VideoExpress.
- Connected Videosly tools with permission/allowance to generate and edit videos.
- Your own voice recording, permission to use it, and an existing clone or supported CloneVoice access.
- VideoExpress and CloneVoice connections configured in Videosly. Check actual account access and limits before production; repository files do not create connections or supply a subscription.

Videosly tools are exposed in the chat used to prepare this workflow, but authentication, quota and the user's service connections have not been verified. No test video or voice clone was made during this addition.

## Which workflow to choose
Use this for explainers, narrated animal stories or other videos in your own voice. Use the existing couple workflow for husband-and-wife dialogue; a single cloned narrator must not silently replace the couple's exchange.

Read [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md), [the checklist](CHECKLIST.md) and [the starting request](START_HERE.md). The root repository SYSTEM_PROMPT.md belongs to the animal workflow; it is not this three-app recipe.

## How it works
1. Identify or create an authorized clone in CloneVoice.
2. Approve exact narration, requested duration and ratio once.
3. Generate private silent footage in VideoExpress; at most five clips render at once.
4. Find completed footage through Videosly's connected-media tools and match every shot.
5. Create one Videosly composition with the exact clone, captions and ordered footage. Run only one Videosly assembly at a time.
6. Review/edit that same project. Deliver the player and, for the default finished-video request here, an exported and checked MP4.

Keep all existing identity, object, location and outfit continuity rules. Stickman footage uses Other, Consistent Character and the approved couple reference with no glasses; these settings do not apply automatically to unrelated realistic/animal projects.

This is a documented production procedure, not an unattended GitHub Action. Product confirmations, sign-in and account limits may require intervention. New voiceover wording/length/ratio must be agreed before Videosly generation.

## Origin and verification
Adapted from [Your Voice, Your Video](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos), inspected at commit 4170dd6d46c6440f45a9465d4fdaa2d8c3e39121 (upstream version 0.3.1).

The upstream authors report a 2026-12-04 run using a cloned voice, two silent VideoExpress clips and one 16:9 narrated/captioned Videosly project. Their notes mark several browser fallback/edit paths and vertical production as untested. This is upstream evidence, not verification in your account. Consult the upstream [tested-run notes](https://github.com/ai-playbooks/clonevoice-videosly-videoexpress-your-voice-videos/blob/4170dd6d46c6440f45a9465d4fdaa2d8c3e39121/docs/tested-run.md) before relying on a fallback.

Upstream has no declared license at inspection. This folder is a concise independently written adaptation with attribution, not a copy of its skill bundle. Review source updates deliberately; preserve your personal defaults and check current tool schemas.
