# Recording prompt: Anthro Collect training videos

Give this to whoever records (Ryan, or a helper). It turns the plan in `docs/TRAINING_VIDEO.md` into
exact shots with exact file names, so the clips can be cut and joined without guessing.

---

## The prompt

> You are recording short training videos for **Anthro Collect**, a student research project at
> Ashesi University. Field agents and tailors in Ghana will watch them on their phones before using
> the app. Record **real use of the real app** in **Practice mode**, with a **test collector account**.
> Never show a real name, phone number, invite code, PIN or receipt code. Everyone filmed has agreed
> to appear. Keep **Do Not Disturb** on.
>
> Record two kinds of footage:
> 1. **Screen recordings** of the phone (portrait), with touches shown (Android) or the screen
>    recorder's own taps (iPhone). One file per shot below.
> 2. **Room footage** from a second phone held steady (portrait, at chest height), showing hands,
>    the tape, the steel tape and straight edge, the A4 sheet, the pose and the collector kneeling.
>    One file per shot below.
>
> Speak the "Say" lines as you go, calmly and slowly, or record them afterwards as voice notes with
> the same file name ending in `-voice`. Leave 2 seconds of stillness at the start and end of every
> file. If you make a mistake, keep going and redo the line; it will be cut.
>
> Name every file exactly as listed (e.g. `c1-android-02-install.mp4`) and put them all in one
> folder outside OneDrive, e.g. `C:\anthro-video\raw\`.

## Shots

`S` = screen recording, `R` = room footage. Times are a guide.

### Clip 1: Get started (record the whole clip on Android, then again on iPhone)

| File (Android; for iPhone use `iphone`) | Type | Shot | ~sec |
| --- | --- | --- | --- |
| `c1-android-01-link.mp4` | S | WhatsApp: tap the app link; it opens in Chrome (iPhone: Safari) | 10 |
| `c1-android-02-install.mp4` | S | Android: ⋮ → **Install app** → Install. iPhone: Share (or ••• → Share) → **Add to Home Screen** → Open as Web App on → **Add** | 20 |
| `c1-android-03-icon.mp4` | S | Home Screen: the icon; tap it; the app opens full screen | 8 |
| `c1-android-04-join.mp4` | S | **Join with invite code**: fill the fields (pause the recording while typing the PIN) → **Join** → **Waiting for approval** | 35 |
| `c1-android-05-approved.mp4` | S | After approval: **Check again** → Home appears | 8 |
| `c1-android-06-setup.mp4` | S | **Set up the app**: tape units, second language, **Save** | 15 |
| `c1-android-07-phonecheck.mp4` | S | **Check this phone** → **Start the check** → allow camera (iPhone: Motion & Orientation, then camera) → all four lines green | 30 |
| `c1-android-08-signin.mp4` | S | Sign out → **Sign in** (phone + PIN, cut the PIN typing) → Home | 15 |

### Clip 2: One participant, start to finish (Android; iPhone insert at shot 14)

| File | Type | Shot | ~sec |
| --- | --- | --- | --- |
| `c2-01-start.mp4` | S | Home → **Start practice participant** → **Adult** → **Next: consent** | 10 |
| `c2-02-read.mp4` | R | Collector reading the consent text aloud to the participant | 15 |
| `c2-03-ticks.mp4` | S | Two required ticks, two optional ticks (leave one unticked), name, signature, **Save consent** | 30 |
| `c2-04-receipt.mp4` | S + R | **Consent saved** with the receipt code (S); writing it on a slip and handing it over (R) | 15 |
| `c2-05-about.mp4` | S | **Start measurements** → **About the participant** → **Before you start** | 20 |
| `c2-06-stated.mp4` | S | **What do you think your height is?** → type → **Next** | 10 |
| `c2-07-height-room.mp4` | R | Barefoot against the wall; steel tape from the floor; straight edge flat on the head; reading the tape | 25 |
| `c2-08-height-screen.mp4` | S | **Steel tape** → type → **Save reading, measure again** → second reading → **Next** | 20 |
| `c2-09-two-measures.mp4` | S + R | Neck girth and waist girth: drawing, tape on the body (R), typing (S); waist twice | 40 |
| `c2-10-unusual.mp4` | S | Type 7.8 instead of 78 → warning → **Type again** | 12 |
| `c2-11-skip.mp4` | S | **Skip** → **Participant declined** | 10 |
| `c2-12-finish.mp4` | S | Quick scroll through the remaining screens → **Summary** → **Finish** | 15 |
| `c2-13-setup-room.mp4` | R | Plain wall, nobody behind, shoes off, A4 flat in front of the toes; the collector kneels 2.5–3 m away | 20 |
| `c2-14-camera.mp4` | S | **Take photos** → **Open the camera** → "Getting the camera ready" (first time) | 15 |
| `c2-14-iphone-allow.mp4` | S | iPhone only: allowing motion and camera | 8 |
| `c2-15-front.mp4` | S + R | Front pose: Person box "Zoom out" → zoom − → green; Level green; 3, 2, 1 | 30 |
| `c2-16-review.mp4` | S | Head blurred; three Yes answers → **Use photo** | 15 |
| `c2-17-side.mp4` | S + R | Side pose, near arm forward, sheet beside the feet → photo → **Use photo** | 25 |
| `c2-18-done.mp4` | S | **Skip back photo** → **Photos saved** → list shows **Complete** | 10 |

### Clip 3: Sending and the rules (Android)

| File | Type | Shot | ~sec |
| --- | --- | --- | --- |
| `c3-01-offline.mp4` | S | Airplane mode on → badge "Offline: … saved on this phone" → off → counts down to **All saved** | 25 |
| `c3-02-waiting.mp4` | S | Tap the badge → **Waiting to send** → **Send now** | 15 |
| `c3-03-signout.mp4` | S | **Sign out** with work waiting → the question → **Back** | 12 |
| `c3-04-update.mp4` | S | Home: **Update ready · Restart now** (record when an update is waiting, or skip) | 6 |

The rule cards for clip 3 are made at editing time (no recording needed).

### Tips

Record later, the same way, named `tipA-…` to `tipG-…` following `docs/TRAINING_VIDEO.md`.

## Hand-over

When the folder is ready, say so in the session. Editing then joins the files in order, cuts the
2-second pauses and mistakes, adds the title cards, the captions in `docs/video/*.srt`, the
ANDROID / IPHONE labels and the rule cards, and exports 720p MP4s small enough for WhatsApp.
