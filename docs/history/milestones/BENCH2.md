# BENCH2: a benchmark readers can trust (vocetlabs/dictation-bench)

Owner, 2026-11-23: lead the launch story with "I benchmarked open-source Mac dictation apps and published
the harness". Headline numbers are measured on the owner's own Mac, overnight, two apps per night; CI is only
for reproducibility checks.

The research (stars checked 2026-11-23) and the Codex credibility review are in
`/Users/gauri/vocet-screens/u9/codex-bench-credibility.md`, plus the Lead's summary.

## Acceptance criteria

1. `[auto]` **Disclosure.**
   - The README no longer says the project is unaffiliated with any app. State plainly that it is built by
     the developer of Vocet, one of the benchmarked apps.
   - Every results table carries that note.
   - `CONFIGS.md`: a changelog of every app's settings, with the reason for each.
2. `[auto]` **Same artefact for every app.**
   - Vocet is installed from the published notarised 0.2.0 DMG (with checksum), like the others, not built
     from source.
   - Record the app version, DMG SHA-256, model file SHA-256, backend and effective settings for every run.
3. `[auto]` **Three profiles per app** (`apps/<app>.<profile>.json`), local only. Cloud features stay out of
   these tables.
   - `shipped`: the onboarding default.
   - `best-asr`: the most accurate local speech model the app offers, language English, AI cleanup off.
   - `local-cleanup`: the app's own on-device AI cleanup on, where one exists without a cloud key; otherwise
     marked "n/a".
   
   Each profile names its model next to every score.
4. `[auto]` **Coverage.**
   - Add VoiceInk (a `make local` build: licensed, no trial; preseeded onboarding) and OpenWhispr (guest,
     local).
   - Add Hex and OpenSuperWhisper if they automate within a day each; otherwise list them as "not yet".
   - Name Buzz and Vibe as out of scope (file transcription, not dictation).
5. `[auto]` **One protocol everywhere:** Voice Arena's timing (300 ms padding, 0.5 s start delay, 4 s tail,
   2 s settle, **30 s timeout**). Remove the CI-only 60 s / 3 s difference, or label CI runs as a different
   protocol.
6. `[auto]` **Passes and statistics.**
   - `bench host-run`, a host runner for the owner's Mac, takes a list of `app:profile` jobs and N passes.
   - It rotates app order, uses a seeded clip order shared across apps, gives each pass a fresh output
     directory and one warm-up.
   - It refuses to start when the load is above 4 or a VM is running.
   - It restores the input device and text-correction settings when it finishes.
   - It records chip, RAM, macOS build and power.
   - `bench report` prints per-pass numbers, the mean, and 95% paired bootstrap intervals that resample
     speakers. Differences whose interval includes zero are reported as unresolved.
7. `[auto]` **Separate columns:**
   - spoken-text WER (speech accuracy);
   - intended-text WER;
   - ZER and AMEND ("sendable drafts", judge);
   - failure rate;
   - p50 and p95 latency.
8. `[auto]` **Judge check.** A second judge from a different model family, on a seeded stratified sample of
   at least 40 clips per app. Report agreement and any rank changes.
9. `[auto]` **Results page:** a static page (GitHub Pages or the repo README) with the tables, the hardware and
   links to numeric artefacts.
10. `[manual]` The owner runs `host-run` overnight, two apps per night. The Lead reports the results.
11. `[manual]` **Before publishing** (owner decisions):
    - invite each app's maintainers to review their profile;
    - the lawyer's view on the CC BY-NC data in a promotional post.

**Plan of passes.** `shipped`: 3 passes per app. `best-asr` and `local-cleanup`: 1 pass each at first, more
where intervals overlap. Each pass is about 1 h (151 clips × the clip plus about 11 s of fixed steps), so
roughly 8 passes fit in one night.

**Out of scope:** our own dataset (separate milestone), cloud tracks, and closed apps.

## Plan review (Codex gpt-6.1-sol high, Gemini 4 Argon high) and owner decisions, 2026-11-23

Changes adopted:
- **Profiles.** Headline is `shipped`, shown in two visible groups: "raw speech" apps and "speech + local
  cleanup" apps. The speech track (`best-asr`, renamed "maintainer-recommended local ASR") leads with
  spoken-text WER. In `local-cleanup` the ASR is held fixed and only cleanup changes; app-supported Ollama
  with one pinned local model is allowed and labelled; Apple Intelligence is marked "requires macOS 26"
  (the host has macOS 15).
- **Freeze before scoring.** Configs, models and protocol are frozen and committed to CONFIGS.md before the
  first scored run. The failure, timing and late-paste rules are defined up front: the deadline starts at
  stop-recording; failures are scored as empty hypotheses for WER and as failures for ZER; AMEND and latency
  are labelled conditional, with the failure rate shown.
- **Columns** add peak RAM (RSS) and model disk size.
- **Passes:** 3 `shipped` passes on different nights with app pairings rotated, and 1 pass per optional
  profile, all predeclared. No adaptive extra passes. The budget is 6 passes per night (about 72 min each).
- **Cut:** the hard load cutoff (log the load instead), adaptive passes, and a separate results site (use the
  README).
- **Judge check:** the same stratified sample for both judges, pinned IDs and prompts, and a small blinded
  human check of judge disagreements. ZER and AMEND are described as judge estimates.

Owner decisions:
- **VoiceInk:** use the official GitHub release DMG (not a `make local` build), within its built-in trial.
  Only if that blocks the runs does the Lead come back to the owner.
- **Disclosure** that Vocet's cleanup prompt was tuned on the public split's "tune" half: **not yet decided**
  (the owner will decide before any post).
- **Voice Arena rights:** wait for their reply to the first email before any follow-up. **No public post until
  the rights are clear.**
- **Maintainers:** collect the data first, then share configs and results with each maintainer before posting,
  and rerun if they correct a config.
- The own CC BY dataset is a separate milestone, in parallel.
