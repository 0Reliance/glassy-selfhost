# AI on your Glassy

Glassy on your machine uses AI that you bring. Glassy provides none here and never bills you
for any. You choose where it runs, and you can mix.

| Where | What it costs you | Good for |
|---|---|---|
| **This device**: models in your browser | Nothing | Trying things with no setup. Works while Glassy is open in a tab. |
| **Your own server**: Ollama | Nothing | Everything, privately, including work that runs while you're away |
| **Your own key**: a provider you have an account with | That provider's bill | The strongest models |

## This device

Settings → Workspace → Local AI models. Pick a model; your browser downloads it once and runs
it on your device. Nothing leaves the machine.

On-device work only runs while Glassy is open in a tab on that device. With a large library,
search takes a few visits to catch up.

## Your own server (Ollama)

**Ollama is already on this machine.** Glassy finds it at its usual address. Pull a model for
answers and one for search:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

If you use a different model for answers, set `OLLAMA_MODEL` in `.env` to its exact name as
`ollama list` shows it.

**You don't have Ollama.** Start the one that comes with Glassy:

```bash
./install.sh --with-ollama
docker compose -f docker-compose.yml -f docker-compose.ollama.yml exec ollama ollama pull llama3.2
docker compose -f docker-compose.yml -f docker-compose.ollama.yml exec ollama ollama pull nomic-embed-text
```

Models are a few gigabytes each and live in their own Docker volume. Have an NVIDIA graphics
card? Install the NVIDIA Container Toolkit and uncomment the `deploy` block in
`docker-compose.ollama.yml`.

**Ollama is on another machine.** Set `OLLAMA_BASE_URL` in `.env` to its address, then
`docker compose up -d`.

Search by meaning always reads your library with the Ollama named in `OLLAMA_BASE_URL`. Adding
an Ollama server in Settings → Workspace → API keys does not change that. To move search to
another server, change `OLLAMA_BASE_URL`.

## Your own key

Settings → Workspace → API keys. Add a key from a provider you have an account with. Glassy
stores it locked, on your machine, and uses it for answers, writing help and tags. The provider
bills you directly.

If you have both a key and Ollama, Glassy asks your own server first and uses your key when the
server isn't answering. Change that with "Answer with" in Settings → Workspace → AI assistant.

## Search by meaning

Search finds things by what you meant as well as by the words you typed. Searching by words
always works. Searching by meaning needs one model to read your library.

- By default that is `nomic-embed-text` on your own Ollama.
- You can choose an on-device model instead, in Settings → Workspace → Local AI models.
- Each workspace uses one search model at a time. Results from two different models can't be
  compared, so Glassy never mixes them.

**Settings → Data and search → Second Brain** shows which model reads your library, whose
it is (your server, your key or your device), how much is ready, and what it needs if it paused.

Changing the search model means reading the library again with the new one. The Second Brain
panel has a rebuild button for that; it asks you to confirm, and search by words keeps working
while it catches up.

## Voice notes

Your Glassy keeps every recording, and the recorder says before you start where its words will
come from ("Transcribes with: …"). In order:

1. **A key a person saved** (OpenAI or Gemini, Settings → Workspace → API keys).
2. **Your own transcription server.** The simplest is the one that comes with Glassy: add
   `-f docker-compose.whisper.yml` when you start it (below). Or point `TRANSCRIPTION_SERVER_URL`
   in `.env` at a Whisper server you already run.
3. **Your Ollama**, when it has a model that hears audio. On the machine running Ollama:
   `ollama pull gemma4:e2b` (or `gemma4:e4b`). Glassy finds it by itself; set
   `OLLAMA_TRANSCRIPTION_MODEL` to pin one. This needs a recent Ollama.
4. **Whisper in the browser**, on a computer only (about 150 MB, downloaded once).

Phones and tablets use 1–3: they save the recording first, and the server makes the words. They
need an `https://` address for the microphone ([how to get one](reach-it-from-other-devices.md#tailscale)).
A long recording on a computer is also saved first, then transcribed in parts of about five minutes, so it fits every
provider's limit; its card says "Words on the way…" until they arrive. With nothing set up, the
recording is kept with its audio, and **Transcribe** in the Voice studio makes its words later. With nothing set up you can still speak a
note on a phone: open a note and use the microphone on the phone's own keyboard.

**Whisper on this machine, with no key.** Start Glassy with the Whisper file added:

```bash
docker compose -f docker-compose.yml -f docker-compose.whisper.yml up -d
```

The first start downloads the Whisper model once (about 500 MB). The recorder then says
"Transcribes with: your transcription server", and the audio never leaves this machine. For
another model, set `WHISPER_MODEL` in `.env` (default `Systran/faster-whisper-small`; a larger
one is more accurate and slower). To stop using it, leave the file out the next time you start
Glassy.

<img src="../assets/ai-choice.webp" alt="The AI assistant settings: an Answer with menu set to your own server first, and a panel saying every note is ready for search by meaning" width="100%">

## When there is no AI yet

Nothing breaks. Notes, documents, bookmarks, voice recording, calendars and search by words all
work. Glassy tells you what you could turn on, and where.

The full technical detail: [operations reference](reference/operations.md#6-ai-providers-byok--ollama).
