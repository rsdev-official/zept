# Zept

**One multimedia processor. Text, images, video and audio.**

Zept turns recordings, videos, links and screenshots into clean text and files.
You choose: in the cloud, or privately on your Mac. Control by hand, or let agents
handle it. A version for Windows is coming soon.

**[Download Zept for the Mac](../../releases/latest)**: open the `.dmg` and drag
Zept to Applications. An installed Zept finds its updates itself.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/flows-dark.png">
  <img alt="The map of a flow: folders, steps, files" src="pictures/flows-light.png">
</picture>

- **On your computer or at a provider.** Whisper, Cohere Transcribe, Parakeet and
  Apple's transcriber run on the Mac itself. OpenAI, Groq, Mistral, Gemini,
  ElevenLabs, Deepgram and AssemblyAI work with your own key, and so does a
  server of your own. Nothing leaves your Mac unless you choose such a model.
- **Recording.** Record a meeting or a note, your microphone and the Mac's own
  sound together, straight into a flow. The words appear while you record.
- **Dictation.** Hold a shortcut and speak: the text appears where you were
  typing, in any app.
- **Medical dictation.** Speak after a visit: your own sentences stand under your
  own headings, in a Word file. A language model only says where each one belongs,
  so no word and no dose is changed.
- **Flows.** Decide once what happens to the files in a folder: transcribe, tell
  the speakers apart, correct, summarise, name, save.
- **Languages.** A recording in two languages is written in both. A transcript or
  its subtitles can be had in another language, with the times and speakers kept.
- **Clean files.** Word, PDF, Markdown, plain text, web page, SRT, VTT, CSV and
  JSON.
- **A library.** Search every transcript and screenshot at once. Name the
  speakers, correct the text, add notes, and play the sound in step with it.
  What a language model corrected is marked, and one click takes it back.
- **Questions.** Ask about everything you have recorded. The answer names the
  recording and the minute, and one click opens it there.
- **For an office.** One computer does the work for all. People without Zept use a
  page in their browser, each with a key of their own: they add recordings, correct
  the text, search and ask. One switch keeps everything in the building, and old
  recordings can be deleted by themselves.
- **For AI apps.** Claude, Codex, Gemini and others can search your transcripts
  and work with your flows. Webhooks and scripts carry results elsewhere.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/library-dark.png">
  <img alt="The library: transcripts with their speakers, and playback" src="pictures/library-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/questions-dark.png">
  <img alt="A question to every recording: the answer, and where each thing was said" src="pictures/questions-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/models-dark.png">
  <img alt="The models, and what each of them can do" src="pictures/models-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/office-dark.png">
  <img alt="The page for an office: recordings on the left, a transcript with its speakers on the right" src="pictures/office-light.png">
</picture>

## What it needs

A Mac with Apple silicon and macOS 26. Speech models are downloaded when you
choose them. Three helpers come from their own pages on GitHub when you first need
them: Ollama, for language models on your Mac, CrispASR, for Cohere Transcribe, and
yt-dlp, for links.

Zept is try before you buy: try it with every function first. For continued use,
[buy a licence](https://www.reliably.software/zept/): €19 once with VAT, for one
person on up to three computers, with every update of Zept 2.

## This page

It holds the downloads and what is new in each version. Zept's source code is not
published. More about Zept, with help and privacy:
[reliably.software/zept](https://www.reliably.software/zept/).

Questions and problems: [Issues](../../issues). Everybody can read them, so leave
out recordings, transcripts and licence keys; for anything private write to
support@reliably.software.

## Third-party software

Zept is built on Tauri, WhisperKit, FluidAudio and FFmpeg (LGPL build), among
others. Their licences are in [LICENSES.md](LICENSES.md) and, for every package,
in the app under Settings, About. Each release also holds the source code of its
LGPL parts.

## Licence

Copyright © 2026 Reliable Solutions. All rights reserved. See [LICENSE](LICENSE).
