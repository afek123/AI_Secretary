# Law Office AI Secretary

When nobody at the office answers, the call is forwarded to "Noa", an AI assistant that talks with the
caller in natural Hebrew, takes a message, and emails a structured summary to the lawyer they asked for.
It runs 24/7 and answers real callers.

**Stack:** Python 3.12, FastAPI, asyncio, Twilio Media Streams, Azure Speech (recognition and the
Hila neural voice), Gemini 3.5 Flash-Lite (Claude also supported), SQLite, Docker Compose, Caddy, Oracle Cloud.

## How a call works

```
caller ──▶ office line, no answer ──forward──▶ Twilio number
  POST /voice/incoming   signature check → TwiML: open a media stream (one-time token)
  WS   /media            the live call (app/stream.py):
         caller audio (8 kHz mu-law) ──▶ Azure speech recognition ──▶ text + confidence
         text ──▶ LLM, streamed token by token ──▶ each finished sentence ──▶ Azure TTS ──▶ caller
  call ends              transcript ──▶ LLM structured summary ──▶ email to the lawyer + SQLite
```

- **Fast replies.** Nothing waits for the whole answer: the LLM streams, every finished sentence is
  voiced in parallel while the next one is written, and playback starts once about a second of audio
  is ready. The greeting is synthesized at startup. She starts answering about a second after the
  caller stops talking.
- **Talking over her.** Recognized words (not line noise, and not the echo of her own voice) stop
  playback at once. Because the server sends the audio itself, it knows exactly how much the caller
  heard, and the model is told what was cut so it doesn't mistake the interruption for an answer.
- **Guardrails around the model.** She hangs up through an `end_call` tool, but the code blocks it
  until the caller's name is known, and ignores it when her reply ends in a question. A name is only
  recorded if the caller actually said it. Phone numbers are validated (Israeli formats) before a
  "yes" counts as confirmation. Text after her goodbye is dropped, and stray Arabic letters from the
  model are mapped back to Hebrew.
- **Silence and limits.** After 6 seconds of silence she repeats her last question; after two more she
  says goodbye. Callers can type a number on the keypad and finish with `#`. Every call ends by 6 minutes.

## Project layout

| Path | What it does |
| --- | --- |
| `app/main.py` | FastAPI app: Twilio webhooks, the `/media` WebSocket, after-call processing |
| `app/stream.py` | One live call over Media Streams: listening, speaking, interruptions, silence, time limit |
| `app/stt.py` | Azure streaming speech recognition (partial and final results, confidence, phrase list) |
| `app/tts.py` | Azure text-to-speech: SSML, pronunciation dictionary, audio cache |
| `app/agent/prompt.py` | The system prompt: who she is, what the lawyer needs, what she must not do |
| `app/agent/conversation.py` | Conversation history, streamed replies, tool calls, hang-up and name rules |
| `app/llm.py` | One interface over Gemini and Claude; switch with `LLM_PROVIDER` |
| `app/agent/summary.py` | Transcript → structured summary (JSON schema) |
| `app/notify.py`, `app/db.py` | The email to the lawyer and the SQLite call log |
| `app/text.py`, `app/vocabulary.py` | Sentence splitting, cleanup for speech, phone validation, words recognition should expect |
| `app/relay.py`, `app/static/test.html` | ConversationRelay mode and a local browser test page |
| `scripts/` | `chat.py` (talk to her in the terminal), `say.py` (hear a line), `twilio_number.py` (point the number at the server) |
| `deploy/` | Docker Compose with Caddy (automatic HTTPS), one-time setup and update scripts |
| `tests/` | pytest suite with a fake LLM and an injectable clock |

Office details (lawyers, emails, hours, greeting, pronunciation fixes) live in `config.yaml` and secrets in
`.env`. Both are git-ignored; `config.example.yaml` and `.env.example` are the templates.

### Call modes

`VOICE_MODE=stream` is the one in production. Two earlier modes are kept in the code:

- `gather`: Twilio's `<Gather>` recognizes each sentence and the reply is played from an mp3, turn by
  turn. It works in Hebrew but is slower and can't be interrupted.
- `relay`: Twilio ConversationRelay. Simplest, but it rejects Hebrew speech recognition (error 64101).
  The browser test page uses this protocol.

## Setup

```bash
py -3.12 -m venv .venv
.venv/Scripts/python -m pip install -r requirements-dev.txt
cp .env.example .env                  # fill in the keys
cp config.example.yaml config.yaml    # fill in the office details
```

You need:
- A Gemini API key (https://aistudio.google.com/apikey). Use a paid tier for real calls, because the
  free tier lets Google use the data. Claude works too: `LLM_PROVIDER=anthropic`.
- An Azure Speech resource (key and region).
- A Twilio account with a voice number.
- An SMTP account for the emails (for Gmail, an app password).

### Try it without a phone

```bash
.venv/Scripts/python -m scripts.chat                  # chat in the terminal; prints the email at the end
.venv/Scripts/python -m scripts.say "שלום, מדברת נועה"  # hear a line in the Azure voice
```

### A real call from your computer

```bash
.venv/Scripts/python -m uvicorn app.main:app --port 8000
ngrok http 8000          # put the https URL in PUBLIC_BASE_URL and restart
.venv/Scripts/python -m scripts.twilio_number secretary
```

Then call the Twilio number.

## Running in the cloud

Production runs on a small Linux VM (Oracle Cloud's free ARM tier) with Docker Compose: the app,
plus Caddy in front for HTTPS. The domain is `<ip>.sslip.io`, which needs no signup.

```bash
# once, from your computer: copy the secrets next to the code
scp .env config.yaml ubuntu@<server-ip>:~/
# once, on the server
curl -fsSL https://raw.githubusercontent.com/afek123/AI_Secretary/main/deploy/setup.sh -o setup.sh
bash setup.sh <server-ip>
# every update, on the server
bash ~/AI_Secretary/deploy/update.sh
```

Then check `https://<server-ip with dashes>.sslip.io/health` and point the Twilio number at it with
`scripts.twilio_number`. The call log lives in a Docker volume, so it survives updates.
`render.yaml` is an alternative for hosting on Render.

Before real clients call:
- Set `TWILIO_AUTH_TOKEN` so only Twilio can start calls.
- Remove `EMAIL_TO_OVERRIDE` so messages reach the lawyers.
- Use a paid LLM tier.

## Tests

```bash
.venv/Scripts/python -m pytest -q
```

The tests cover:
- The conversation rules.
- The live-call timing (interruptions, echo, silence, the time limit), run with a controllable clock.
- The summary and email.
- The webhooks.

Many of them reproduce problems found on real calls.

## Notes

- The greeting says she is a digital assistant. Callers should know they are talking to an AI.
- Transcripts, recordings and summaries are client-confidential. They are stored on the server, in
  Twilio and in email, so keep access to all three tight.
- Developed with AI-assisted coding (Claude Code).
