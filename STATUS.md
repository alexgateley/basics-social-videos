# PC render status

| time (PC local) | job | brands | result |
|---|---|---|---|
| 2026-12-05 11:30 | PROOF vs-a-line-or-cuff-storybook | icu, rn, rt | PASS on numbers: ICU 1510 fr / 50.35 s, RN 1503 / 50.10 s, RT 1555 / 51.85 s; all -16.0 LUFS; 1080x1920 30 fps; take edges pass; 197 s total. Bundled fonts (gkit-fonts.js) render. Stills for comparison in proof/vs-a-line-or-cuff-storybook/ (RN 5.0, 13.0, 22.0, 37.0, 48.5 s). Waiting for the Mac's still comparison before real jobs. |
| 2026-12-05 14:13 | vs-chf-or-copd-storybook (v9-remake) | er, medic, rn, rt | DELIVERED 2c7ad38, Pages deployed. 57.3/56.7/56.7/58.9 s, -16 LUFS (er -16.6), take edges ok, stills 31-37 dB vs Mac |
| 2026-12-05 14:06 | vs-albuterol-or-salmeterol-storybook (v9-remake) | rt, rn, np, pharm | DELIVERED a2f0083, Pages deployed. 57.5/55.3/56.0/56.0 s, -16 LUFS, take edges ok, stills 33-38 dB |
| 2026-12-05 14:26 | vs-stridor-or-wheeze-storybook (v9-remake) | er, medic, rn, rt | DELIVERED c965e18 (deploy running). 55.6/55.0/55.0/57.2 s, -16 LUFS, take edges ok, stills 32-37 dB |
| 2026-12-05 14:26 | vs-simple-mask-or-non-rebreather-storybook (v9-remake) | medic, rn, rt | DELIVERED 40f19f8 (deploy running). 49.7/49.7/51.9 s, -16 LUFS, take edges ok, stills 32-36 dB |
| 2026-12-05 14:30 | vs-adenosine-or-diltiazem-storybook | ekgtech, er, icu, medic, rn | RENDERING |
| 2026-12-05 14:30 | vs-lab-iron-deficiency-or-chronic-disease-storybook | lab, np, rn | QUEUED |

Notes for the Mac: (1) RN end card in vs-medrt-common shows @thernbasics; the brief lists @rnbasicsnclex. (2) The brief's 2026-11-22 rule says no ekgtech/np/pharm content, but albuterol had np+pharm and adenosine has ekgtech. I only replaced files that were already hosted. Times are PC local (Chicago).
| 2026-12-05 14:43 | (deploy) | | Pages deploy 47567045883 SUCCESS: stridor, simple-mask, adenosine, lab-iron, acetaminophen all live |
| 2026-12-05 14:34 | vs-adenosine-or-diltiazem-storybook | ekgtech (ekg/), er, icu, medic, rn | DELIVERED 7a80f83. 55.9-57.3 s, -16 LUFS, take edges ok, stills 31-37 dB (Mac "settled" end stills are past the video end; last frame matches at 30.6+ dB) |
| 2026-12-05 14:39 | vs-lab-iron-deficiency-or-chronic-disease-storybook | lab, np, rn | DELIVERED d32eb17 as hosted slug vs-iron-deficiency-or-chronic-disease (no "lab-"). 58.2-58.9 s, -16 LUFS, take edges ok, stills 32.7-36.5 dB |
| 2026-12-05 14:43 | vs-acetaminophen-or-ibuprofen-storybook | rn, medic, er, np, pharm | DELIVERED f611b0d. 54.5-55.1 s, -16 LUFS, take edges ok, stills 32-36 dB |
| 2026-12-05 14:55 | shock-short-the-three-stages-of-shock | rn, icu | STOPPED, NOT PUSHED: take edges FAIL. Take 05 "Stage three is irreversible. Organs fail, and the..." starts mid-sound (2 ms of silence before it). Needs a re-voice of take 05 on the Mac. Everything else passed: 52.07/52.20 s, -16 LUFS, Comment line audible (-14.9 LUFS vs body -16.1, peaks at -1.5 dBFS, not clipped), stills 28-33 dB (visually identical, small motion offset). Render 202 s (86 s per brand). Hosted rn/icu files left as they are |
| 2026-12-05 13:18 | shock-short-the-three-stages-of-shock (re-render after take 05 re-voice) | rn, icu | PASSES all checks (52.10/52.23 s, -16 LUFS, 14/14 take edges, stills 29-33 dB, 204 s). HELD, NOT PUSHED: no existing rn/ or icu/ file for this video in basics-social-videos, so no slug to replace. Waiting for the Mac to name the paths |
