# F1 25 player engine audio bindings

## Proposed upstream change

Register the eight player engine initialization sites through Swofty's existing
binding record workflow. Use the audio subsystem and its Snd prefix, with one
record per site under re/bindings/audio. Generate the public headers with the
repository tools after the independent agreement is recorded. Vehicle Audio
should consume the exported ids with the existing site mixin API. FMOD, the
sound pack and the editor remain in their own addons.

Use PR #1612 and the agreement/export PR #1639 as examples. The adjacent
swofty-audio-bindings.patch is a local fixture from the prototype. Do not
submit it as the upstream implementation. It adds a build overlay field and
does not follow the repository's record review and export workflow.

## Evidence available

- Tested EA image on disk: 1.0.145.2472, PE timestamp 1794315435, SHA-256
  8361a266d7aa1f43bdb35da89ccfe66010901e43dddd44b6d5cb8c9f090a99f7.
- Local runtime observations are recorded in
  native/ego-start-switch-sites.ea.json and native/ego-stock-switch-applied.ea.json.
  These provide the seven initialization sites and the completion site.
- The EA image on disk gave zero exact matches for the eight recorded runtime
  signatures in .arch. The raw executable cannot independently verify them.
  The local Steam timestamp fixture does not contain a real Steam game image.
- Standard launcher layout validation: install the editor 0.3.21 candidate and F1
  2026 Grid Audio Pack into an isolated store with a loader beside the launcher
  installation and SWOFTY_LOADER_DIR unset. Build 67034904f8cf5512 completed.
  Its plan carries both native plugins in the editor addon, the eight EA fixture
  bindings, the Distance Filter, the local FMOD and mixer imports, and the
  per-profile assignments. No separate selector addon is enabled.
- The selector host test passes player-only substitution, incomplete
  initialization, optional cabin, absent preflight and stock fallback.
  The FMOD host test reads the same plan and reproduces all eleven banks.

## Before submitting

1. Start from the repository's verified KB image or an accepted current Steam
   image with demonstrable KB twins. Generate and validate the eight real
   records using binding.py. Use only trace or static evidence attributable to
   the contributor. Obtain independent agreement as required by the exporter.
2. Run binding.py doctor and the binding generator/verification checks. Use
   generated headers and binding sets from the normal Swofty build. Replace
   the prototype names in the selector with the actual exported ids.
3. On the normal build, install just the editor and sound pack in Swofty and
   test an enabled 2026 car with FMOD and a car set to Original audio. Confirm
   automatic cockpit audio, stock engine suppression, tyres and kerbs, restart
   and session exit. Capture the loader log and correlate each resolved site,
   selector arming and FMOD voice selection. Repeat on Steam or leave its
   support unverified.

Status: preparation and local validation. The canonical records, independent
check and in-game test of the direct-install candidate are still pending.
