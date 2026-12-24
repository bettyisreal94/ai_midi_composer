# Tickets

This file lists the open work from `TODO.md`. Each section is one GitHub
issue. This file uses Simplified Technical English.

Each ticket has a title, labels, a description, and acceptance criteria.
Some tickets have a "Depends on" line. The source in `TODO.md` is shown
for each ticket.

Labels used: `testing`, `linux`, `macos`, `feature`, `ci`, `docs`,
`security`, `bug`, `release`, `research`, `decision`, `stretch`.

---

## Group A: Test and verify

### 1. Load the plugin in a real DAW on macOS and Linux

**Labels:** `testing`, `macos`, `linux`

**Source:** TODO.md, Phase 0.

**Description:**
Only headless tools have validated the plugin so far. `pluginval` and
`clap-validator` do not replace a real DAW. No DAW was available on the
build machine.

Install Reaper or Bitwig on a macOS machine and on a Linux machine. Load
the CLAP and VST3 plugin in each DAW. Open the plugin window. Press every
button. Record the DAW name, the DAW version, the OS version, and the
result.

Add the result to `README.md` or to a new compatibility table.

**Acceptance criteria:**
- The plugin loads in one DAW on macOS, in CLAP and in VST3.
- The plugin loads in one DAW on Linux, in CLAP and in VST3.
- The plugin window opens and closes with no crash.
- A compatibility table lists each DAW, version, OS, and result.
- Each failure has its own GitHub issue.

---

### 2. Confirm the plugin builds and validates on Linux

**Labels:** `testing`, `linux`

**Source:** TODO.md, Section 3 (Platforms), Phase 0, Phase 2.

**Description:**
The plugin is confirmed on macOS only. No Linux machine was available.
The "Platforms: Linux and macOS" item in the version 1 scope stays
unchecked until Linux is confirmed.

On a Linux machine, build the workspace. Run `cargo xtask bundle
composer-plugin --release`. Run `pluginval` (strictness 5) on the VST3
bundle. Run `clap-validator` on the CLAP bundle. Compare the results with
the macOS results (`pluginval`: SUCCESS; `clap-validator`: 30 passed, 2
failed).

Write down the build requirements that you find. Add them to the
Requirements section of `README.md`.

**Acceptance criteria:**
- The workspace builds on Linux with no error.
- `pluginval` reports SUCCESS on the VST3 bundle.
- `clap-validator` shows no new failure compared to macOS.
- `README.md` lists all Linux build and run-time requirements.
- The "Platforms: Linux and macOS" box in `TODO.md` is checked.

---

### 3. Test live MIDI output in a matrix of hosts

**Labels:** `testing`, `macos`, `linux`

**Source:** TODO.md, Phase 2 (live MIDI output).

**Description:**
The plugin sends the clip as live MIDI output events. Not all hosts
accept live MIDI from a plugin. No test has shown which hosts do.

Test live MIDI output in each available DAW. For each DAW, answer these
questions:
- Does the host route the plugin MIDI output to another track?
- Does the clip loop in sync with the host transport?
- Do notes stop when the transport stops?
- Do notes stop when the user moves the playhead?

Record the results in a table in `README.md`.

**Depends on:** Ticket 1.

**Acceptance criteria:**
- The table lists at least two DAWs.
- The table gives a yes or no answer for each question above.
- Each failure has its own GitHub issue.

---

### 4. Set up CI for Linux and macOS

**Labels:** `ci`, `linux`, `macos`

**Source:** TODO.md, Phase 0.

**Description:**
The project has no continuous integration. The team postponed this task
until the project had a Git remote and stable core features. Check that
both conditions are now true before you start.

Add a CI pipeline that runs on every pull request and on every push to
`master`. The pipeline must run on a Linux runner and on a macOS runner.
Each run must:
- Build the workspace.
- Run `cargo test` for all crates.
- Run `cargo fmt --check` and `cargo clippy`.
- Build the CLAP and VST3 bundles with `cargo xtask bundle`.

Cache the Cargo build files to keep run time short.

**Acceptance criteria:**
- CI runs on Linux and macOS for each pull request.
- A failed test makes the CI run fail.
- The CI run builds both plugin bundles.
- `README.md` shows a CI status badge.

---

### 5. Write the manual release test checklist

**Labels:** `testing`, `docs`, `release`

**Source:** TODO.md, Section 9.

**Description:**
Automated tests cannot check some behavior. A maintainer must check
this behavior by hand before each release. A checklist does not exist
yet.

Create the file `docs/MANUAL_TESTS.md`. Add one section for each check
below. Each section must give the exact steps and the expected result.
- The plugin loads in a Linux host.
- The plugin loads in a macOS host.
- A prompt generates correct notes with a live API key.
- A prompt generates correct notes with a local model (Ollama).
- MIDI import and variation work.
- The API key is not visible in log output.

Add a step to the release process: a maintainer must complete the
checklist before a release.

**Acceptance criteria:**
- `docs/MANUAL_TESTS.md` exists and has all six checks.
- Each check has numbered steps and an expected result.
- `README.md` or a release document links to the checklist.

---

### 6. Test generation with real AI providers

**Labels:** `testing`

**Source:** TODO.md, Section 3 (Text-to-MIDI, provider support), Phase 4,
Phase 5.

**Description:**
The provider clients pass tests only against a local mock server. The
project has not made a real network call to a real provider. The project
has also not checked a real result in a DAW.

Do these tests by hand:
1. Use an OpenAI API key. Type a prompt. Press "Generate".
2. Use an Anthropic API key. Type a prompt. Press "Generate".
3. Use a local Ollama server. Type a prompt. Press "Generate".
4. Optional: repeat with DeepSeek, OpenRouter, and LM Studio.

For each test, press "Save as .mid". Open the file in a DAW. Confirm that
the notes match the prompt. Test "Vary current clip" with a loaded file.
Confirm the retry behavior with a model that returns bad JSON.

Report each problem as a separate issue. Update the prompt template if
the models often return invalid JSON.

**Acceptance criteria:**
- Each test above has a recorded result (date, model name, pass or fail).
- Each saved `.mid` file opens in a DAW and has the expected notes.
- Each failure has its own GitHub issue.

---

### 7. Confirm that the API key does not appear in log output

**Labels:** `testing`, `security`

**Source:** TODO.md, Section 3 (Local storage of API keys), Section 9.

**Description:**
The version 1 scope says that keys must not appear in plain log files.
Automated tests do not check this in a running plugin.

Run the plugin in a DAW with a log level of `debug` or `trace`. Save an
API key. Press "Generate" with a valid key and with an invalid key.
Search all log output and the settings JSON file for the key text.

Also search the code for any log statement that can print a request
header, a request body, or a `ProviderSettings` value.

**Acceptance criteria:**
- The key text does not appear in any log output.
- The key text does not appear in the settings JSON file.
- No log statement prints a request header or the raw key.
- A unit test checks that `Debug` output of `ProviderSettings` hides the
  key (add one if it does not exist).

---

### 8. Confirm "Save as .mid" on a real Linux desktop

**Labels:** `testing`, `linux`

**Source:** TODO.md, Section 11.

**Description:**
The `rfd` crate uses the XDG desktop portal on Linux. This needs a
portal backend, for example `xdg-desktop-portal-gtk`. Most desktop
environments include one. The project has not tested this.

On a Linux desktop, press "Save as .mid..." and "Load .mid...". Test on
at least GNOME and KDE. Test one setup with no portal backend. Record
what happens in each case.

Update the Requirements section of `README.md` with the run-time need
for a portal backend. If the dialog fails with no backend, show a clear
error message in the editor.

**Depends on:** Ticket 1.

**Acceptance criteria:**
- Both dialogs open and work on GNOME and on KDE.
- With no portal backend, the plugin shows an error and does not crash.
- `README.md` states the run-time requirement.

---

### 9. Confirm API key storage with a real Keychain and Secret Service

**Labels:** `testing`, `security`, `macos`, `linux`

**Source:** TODO.md, Section 11.

**Description:**
The project has tested only a read of a missing key. It has not tested a
save of a real key. These two cases are not tested:
- macOS: an ad-hoc signature can change on each rebuild. The OS can then
  treat the build as a different app. The OS can ask for Keychain access
  again on each build.
- Linux: no test used a real Secret Service provider, such as GNOME
  Keyring or KWallet.

Test "Save API key", plugin restart, and key reload on both systems.
Record each permission prompt. On Linux, also test with no Secret Service
running. Confirm that the editor shows the keyring error.

Write the results in `README.md`. Add a note for developers about the
repeated Keychain prompt on development builds.

**Depends on:** Ticket 2. Ticket 17 can make the macOS result more stable.

**Acceptance criteria:**
- A saved key survives a plugin restart on macOS and on Linux.
- The number of permission prompts is recorded for each system.
- On Linux with no Secret Service, the editor shows a clear error.
- `README.md` has a note about prompts on development builds.

---

## Group B: New features

### 10. Add a "drag out" control for the generated clip

**Labels:** `feature`, `macos`, `linux`

**Source:** TODO.md, Phase 2 and Phase 3.

**Description:**
MIDI Agent lets the user drag a generated clip from the plugin window
into a DAW track. This plugin does not have this feature. "Save as .mid"
is the only way to move a clip out of the plugin.

Neither `egui` nor `baseview` can start a native OS drag session from a
plugin window. The feature needs platform-specific code:
- macOS: `NSDraggingSession` (Cocoa).
- Linux X11: the XDND protocol.

Write a short design note first. The note must say how the code gets the
native window handle and how it writes a temporary `.mid` file for the
drag. Then implement the feature for macOS and Linux X11. Add a drag
handle to the editor in `composer-ui`. Keep `composer-ui` free of
platform code. Put the platform code in `composer-plugin`.

Test in at least two DAWs on each platform. Some hosts can block a drag
from a plugin window. Record these cases.

**Depends on:** Ticket 1.

**Acceptance criteria:**
- The user can drag the clip from the plugin window into a DAW track on
  macOS and on Linux X11.
- The temporary file is removed after the drag ends.
- The design note records how Wayland is handled (supported or not).
- "Save as .mid" still works.
- The drag-out items in Phase 2 and Phase 3 of `TODO.md` are checked.

---

### 11. Add a "Copy MIDI" button

**Labels:** `feature`, `research`

**Source:** TODO.md, Phase 2.

**Description:**
The user must be able to press a button and paste the clip directly into
a DAW track with Cmd+V or Ctrl+V. This does not need a save dialog or a
file on disk.

Do not start to implement until the three open questions have an answer.

1. Which clipboard format does a DAW accept for a pasted MIDI clip?
   Standard MIDI file bytes are the first guess. Test this in Ableton
   Live, Bitwig, and Reaper. Some hosts can accept only their own
   internal format. In that case, close this ticket as "not possible".
2. Which crate gives cross-platform clipboard access (for example
   `arboard` or `copypasta`)? Does it work in the `nih_plug_egui`
   window on Linux and macOS?
3. Does a write to the shared OS clipboard have a bad side effect? For
   example, it can replace what the user copied before.

Write the answers in the ticket. If the feature is possible, add the
button to `composer-ui` and handle the action in `composer-plugin`.

**Depends on:** Ticket 1.

**Acceptance criteria:**
- The ticket records the answer to each of the three questions.
- If the feature is possible: pasting works in at least two DAWs.
- If the feature is not possible: the ticket is closed with the reasons.

---

### 12. Read MIDI files on a background thread

**Labels:** `feature`, `security`

**Source:** TODO.md, Phase 6.

**Description:**
"Load .mid..." rejects a file larger than 5 MB. The code still reads the
allowed file on the UI thread. A large file on a slow disk or network
drive can stall the editor.

Move the file read and `MidiClip::from_smf_bytes()` to a background task.
Use a seam like `background::GenerationStore`. The editor must show a
"loading" status while the task runs. The editor must disable the "Load
.mid..." button, and the buttons that need the clip, until the task ends.
Keep the 5 MB limit and the bounded read.

Check the other resource-limit follow-ups from the Phase 6 review. Create
a separate issue for each one that you find.

**Acceptance criteria:**
- The UI thread does not read the file.
- The editor shows a "loading" status during the read.
- A file larger than 5 MB is still rejected before parsing.
- Unit tests cover the new request bookkeeping.

---

### 13. Add audio-to-MIDI transcription: research the model

**Labels:** `feature`, `research`, `stretch`

**Source:** TODO.md, Section 4 and Phase 8.

**Description:**
This is the first ticket of the audio-to-MIDI effort (Phase 8). Tickets
14, 15, and 16 depend on it.

Find an open pitch detection model. Basic Pitch by Spotify is one
option. For each candidate, record:
- The license of the code and of the model weights. The license must
  allow use in an open source project (MIT or Apache-2.0).
- The model size in MB.
- The time to transcribe 30 seconds of audio on a normal laptop CPU.
- The input format (sample rate and channels).
- Whether the model exports to ONNX.

Write the results and a recommendation in `docs/audio-to-midi.md`.

**Acceptance criteria:**
- At least two candidates are compared.
- The license of the weights is checked, not only the license of the code.
- The document gives one clear recommendation or states that no model
  is suitable.

---

### 14. Run the transcription model with the `ort` crate

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Phase 8.

**Description:**
Run the chosen model with the `ort` crate (ONNX Runtime bindings). The
plugin must not need Python at run time.

Add a function in `composer-core` that takes mono audio samples and
returns raw note events (pitch, start, end, confidence). Resample the
input to the sample rate that the model needs. Check that the plugin
bundle size and the build steps on Linux and macOS are still
acceptable. Decide how the plugin ships the model file (inside the
bundle or as a download) and write the decision in the ticket.

**Depends on:** Ticket 13.

**Acceptance criteria:**
- A test transcribes a known audio file. The test checks the expected
  pitches.
- The build works on Linux and macOS.
- The ticket records the decision on how to ship the model file.

---

### 15. Add an audio file import step in the UI

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Phase 8.

**Description:**
Add a "Load audio..." button to the editor. The button opens a file
dialog. Run the dialog on a background thread, as `dialog.rs` does for
the `.mid` dialogs. This avoids the macOS main-thread deadlock.

Decode the audio file (for example WAV and MP3, with the `symphonia`
crate). Reject a file that is too large or too long. Use the same kind
of limit as the 5 MB limit for MIDI files. Run the decode and the
transcription in a background task. Show "working", "done", and "error"
states.

**Depends on:** Ticket 12 and Ticket 14.

**Acceptance criteria:**
- The user can load a WAV file and a second format of your choice.
- A file over the size limit shows an error and does not crash.
- The UI thread does not decode or transcribe.
- `composer-ui` has no dependency on the audio code.

---

### 16. Convert transcription output into a `MidiClip`

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Phase 8.

**Description:**
Convert the raw note events from Ticket 14 into a `MidiClip`. Use the
Phase 1 data model.

The function must:
- Remove notes below a confidence threshold.
- Set a note velocity from the model output or a fixed default.
- Quantize timing only if the user asks for it.
- Call `MidiClip::validate()` and reject an invalid result.
- Show the new clip the same way as a Phase 5 result. The editor, "Save
  as .mid", and live playback must all use it.

**Depends on:** Ticket 14. Ticket 15 shows the result in the editor.

**Acceptance criteria:**
- Unit tests cover the threshold, velocity, and validation rules.
- A transcribed clip appears in the editor and can be saved as `.mid`.

---

### 17. Sign macOS bundles with a Developer ID

**Labels:** `release`, `macos`, `security`

**Source:** TODO.md, Phase 7.

**Description:**
The bundler adds an ad-hoc signature. macOS can block an ad-hoc signed
plugin on another machine. A signature that changes on each build also
causes repeated Keychain prompts (see Ticket 9).

A maintainer must get a paid Apple Developer account. Then:
1. Sign the CLAP and VST3 bundles with the Developer ID Application
   certificate.
2. Enable the hardened runtime.
3. Notarize the bundles with Apple and staple the ticket.
4. Add the steps to `xtask` or to `make`, with the identity in an
   environment variable. Never commit the certificate or the password.
5. Document the process in `README.md` or `docs/RELEASING.md`.

**Acceptance criteria:**
- `codesign --verify` and `spctl --assess` pass on a release bundle.
- The notarized plugin loads in a DAW on a second Mac with no warning.
- No secret is stored in the repository.
- The signing steps are documented.

---

### 18. Add Google Gemini support

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Section 4 and Phase 9.

**Description:**
Add a provider for the Google Gemini API. Implement the `AiProvider`
trait in `composer-core/src/provider.rs`. The implementation must be
blocking, not `async`.

Add Gemini to the provider list in the settings panel
(`composer_ui::ProviderSettings`). Add default values for base URL and
model. Store the API key with `keyring` under a key that includes the
provider kind and base URL, as for the other providers.

Test the client against the local mock server. Cover a successful reply,
an error status, and a malformed body. Do one manual test with a real
key (see Ticket 6).

**Acceptance criteria:**
- The user can select Gemini, save a key, and generate a clip.
- The three automated tests pass.
- `README.md` lists Gemini as a supported provider.

---

### 19. Add xAI Grok support

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Section 4 and Phase 9.

**Description:**
Add a provider for xAI Grok. First check if the xAI API is compatible
with the OpenAI chat format. If it is, add a Grok preset to
`OpenAiCompatibleProvider` (base URL and default model) and do not write
a new client. If it is not, implement a new `AiProvider`.

Add Grok to the provider list in the settings panel. Add tests as for
Ticket 18.

**Acceptance criteria:**
- The user can select Grok, save a key, and generate a clip.
- Automated tests cover a successful reply, an error status, and a
  malformed body.
- `README.md` lists Grok as a supported provider.

---

### 20. Add an OpenRouter mode that lists many models

**Labels:** `feature`, `stretch`

**Source:** TODO.md, Phase 9.

**Description:**
OpenRouter works today as an OpenAI-compatible provider. The user must
type the model name. Add a mode that fetches the list of models from the
OpenRouter models endpoint. Show the list in the settings panel, with a
search box. Run the fetch in a background task. Never block the UI
thread.

If the fetch fails, the user must still be able to type a model name.
Cache the list for the session.

**Acceptance criteria:**
- The settings panel shows a model list for OpenRouter.
- A failed fetch shows a message and keeps manual entry.
- A unit test covers parsing of the models response.

---

### 21. Check the state of Rust AU tooling

**Labels:** `research`, `macos`, `stretch`

**Source:** TODO.md, Section 4 and Phase 10.

**Description:**
AU is necessary for Logic Pro and GarageBand. Rust tools for AU were not
mature when the project started. Check the state again, after CLAP and
VST3 work well.

Look at the current `nih_plug` AU status, other Rust AU wrappers, and the
option of an AUv3 wrapper around the CLAP plugin. For each option, record
the maintenance status, the effort, and the risks. Write the result and a
recommendation in `docs/au-support.md`.

If a solid option exists, create a new ticket to implement it.

**Acceptance criteria:**
- The document compares at least two options.
- The document gives a clear recommendation (implement now, or check
  again at a given date).

---

### 22. Decide on AAX support

**Labels:** `decision`, `stretch`

**Source:** TODO.md, Section 4 and Phase 10.

**Description:**
AAX needs an SDK license from Avid. The license has legal terms that can
conflict with an open source project. Version 1 does not support AAX.

A project maintainer must read the Avid license terms. The maintainer
must decide if the project can accept them. Record the decision and the
reason in `docs/aax-decision.md`. Do not add AAX code unless the
maintainer accepts the terms.

**Acceptance criteria:**
- The decision and reason are in the repository.
- The ticket is closed. If AAX is accepted, a new implementation ticket
  is open.

---

## Group C: Release and legal

### 23. Check the license of every dependency

**Labels:** `release`, `docs`

**Source:** TODO.md, Section 10.

**Description:**
The project uses MIT or Apache-2.0. Each dependency must allow both
commercial use and open source use. This includes the `nih_plug` git
dependency.

Run `cargo deny` or `cargo license` on the workspace. Review each
license, including indirect dependencies. Look for GPL, AGPL, and
other licenses that conflict with MIT or Apache-2.0. Note that VST3
bindings have their own license terms. Check them.

Add a `deny.toml` file with the allowed licenses. Add the check to CI
(Ticket 4). Write a `THIRD_PARTY_LICENSES` file if a license requires
it.

**Acceptance criteria:**
- No dependency has a conflicting license, or each conflict has an issue.
- `deny.toml` exists and `cargo deny check licenses` passes.
- CI runs the license check.

---

### 24. Add the generated-MIDI ownership text to the README

**Labels:** `docs`, `release`

**Source:** TODO.md, Section 10.

**Description:**
Add a short section to `README.md`. The section must say that users own
the MIDI files that they generate. It must say that the project places no
restriction on generated MIDI.

Add one sentence that tells the user to read the terms of their AI
provider. Provider terms can add rules for generated output. The project
does not control these rules.

**Acceptance criteria:**
- `README.md` has the ownership statement and the provider-terms note.
- The text uses short, clear sentences.

---

## Group D: Robustness and open questions

### 25. Stop a large memory allocation when the plugin loads corrupted state

**Labels:** `security`, `bug`

**Source:** TODO.md, Section 11.

**Description:**
The built-in state loader in `nih_plug` can try a very large memory
allocation when it reads corrupted or random state bytes. This can abort
the host process. `clap-validator` found this with its
`state-invalid-random` test.

The plugin now saves real state, so this risk is more serious. Do one of
these:
- Find the upstream `nih_plug` issue and use the fix.
- Add a size check before the state is parsed. Reject state data that
  is larger than a set limit.

Add a test that loads random bytes as state. The test must not abort.

**Acceptance criteria:**
- `clap-validator` passes `state-invalid-random`.
- A unit test loads invalid state and gets an error, not an abort.
- The ticket links the upstream issue, if one exists.

---

### 26. Re-run `clap-validator` `param-conversions` when the plugin has parameters

**Labels:** `testing`

**Source:** TODO.md, Section 11.

**Description:**
The `param-conversions` test divides by zero when a plugin has no
parameters. This is a bug in `clap-validator`, not in this plugin.

Run the test again when the plugin has real parameters. Confirm that it
passes. If the plugin will never have parameters, record this and add
the test to a known-failures list in the CI configuration (Ticket 4).
Report the bug upstream to `clap-validator`, if no report exists.

**Acceptance criteria:**
- The test passes, or the failure is documented as a known upstream bug.
- CI treats this one failure as expected, if it still fails.

---

### 27. Decide which local model runtime the quick-start guide uses

**Labels:** `decision`, `docs`

**Source:** TODO.md, Section 11.

**Description:**
The project supports Ollama and LM Studio. Both use an OpenAI-compatible
API. The quick-start guide must not confuse new users.

Compare both tools for these points: ease of install on Linux and macOS,
default API port, license, and how well they run small models that can
write valid MIDI JSON. Then decide: Ollama, LM Studio, or both. Write the
decision in the ticket. Add a "Quick start with a local model" section to
`README.md`. Include the base URL and an example model name.

**Depends on:** Ticket 6.

**Acceptance criteria:**
- The decision and reasons are in the ticket.
- `README.md` has a working quick-start section for the chosen runtime.
- A new user can generate a clip by following only these steps.

---

### 28. Decide on a built-in fallback model for offline use

**Labels:** `decision`, `research`

**Source:** TODO.md, Section 11.

**Description:**
Today the user must set up a provider before the plugin can generate
MIDI. A small built-in model can work with no network and no setup. It
also makes the plugin larger, adds a license question, and can give
worse results.

Answer these questions:
- Which small model can output valid MIDI JSON reliably?
- What is the license of the model weights?
- What is the effect on the bundle size and the CPU use?
- Can the model run outside the audio thread with no effect on the host?

Make a decision: ship a model, offer an optional download, or always
require a provider. Write the decision and reasons in the ticket. If the
decision is to ship a model, create the implementation tickets.

**Depends on:** Ticket 6, Ticket 14.

**Acceptance criteria:**
- The ticket answers the four questions.
- The ticket records one clear decision.

---

## Not ticketed

These items are in `TODO.md`, but they are not planned work. They are
decisions to stay out of scope.

- Windows support. The project targets Linux and macOS only. Open a
  ticket if this changes.
- A hosted subscription service. The project only wraps APIs that the
  user supplies.

One extra idea is in the Phase 6 notes, but it is not a task. A drop
target for `.mid` files (a file dropped onto the plugin window) needs a
test to find out if `egui-baseview` sends file-drop events. Open a ticket
if a maintainer wants this feature.
