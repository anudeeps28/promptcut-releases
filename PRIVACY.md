# Aidit Studio privacy policy

_Last updated: 30 November 2026_

Aidit Studio was called PromptCut until November 2026. Nothing below changed with the name.

Aidit Studio is a video editor that runs on your computer. This page says what it keeps, what it sends over the internet, and to whom.

## In short

- Aidit Studio has **no analytics, no tracking and no crash reporting**. It never sends anything to a server of ours.
- Your projects, chats and logs **stay on your computer**.
- Aidit Studio talks to other services only to update itself, to download the files it needs, and when **you** connect an AI service or agent and ask it to do something.

## What stays on your computer

- **Your projects**: your footage, your edits, earlier versions, and the conversations you have with the AI in each project. They are saved in the project's own folder (by default in Documents → PromptCut → Projects).
- **Logs**: a record of what the app and the AI did, so problems can be found. They are kept on your computer only. Some are deleted automatically after 7 or 14 days.
- **Settings and keys**: your preferences, and the keys for services you connect.
  - Keys for your own AI model (Settings → Agents → Your own key) are encrypted with your system's protected storage (the macOS Keychain, or Windows' data protection).
  - Keys for media services (Settings → AI media, such as ElevenLabs or OpenAI) are kept in a file in your user folder that only your user account can read. They are not encrypted.

Nothing on this list is uploaded anywhere by Aidit Studio.

## What Aidit Studio sends over the internet

**Updates.** The installer version (downloaded from our website or releases page) checks GitHub (github.com) for a newer version every few hours and downloads it. The Microsoft Store version is updated by the Microsoft Store instead and does not check on its own. GitHub sees your internet address, as with any download.

**Files Aidit Studio needs.** The first time you transcribe a recording, Aidit Studio downloads a speech model (about 190 MB) and a small voice-detection model from Hugging Face (huggingface.co). Transcription then happens **on your computer**: your recording is not sent anywhere.

**Your AI agent.** Aidit Studio works with an AI agent you install and sign in to yourself, such as Claude Code (Anthropic) or Codex (OpenAI). Aidit Studio runs that program on your computer and passes it your requests. The agent then talks to its own company under its own terms and privacy policy. Aidit Studio never sees your sign-in. If you install an agent from inside Aidit Studio, it first shows you the agent maker's official install command and runs it only after you agree.

**AI services you connect.** If you connect a service for voice-overs, images, video, sound, translation or search (for example ElevenLabs, OpenAI, Google Gemini, Higgsfield, Pexels), Aidit Studio sends that service what is needed for the request you or your agent made, such as the text to speak or the picture to animate, with your key. It sends nothing to a service you have not connected. Each service handles that data under its own privacy policy.

**Your own model.** If you set up your own AI model with a key, the conversation in the chat (your messages, the AI's replies, and the pictures you attach) is sent to the address you set up, such as OpenAI's or Anthropic's.

**Things you ask for.** When you fetch a web page or download something from GitHub inside Aidit Studio, it contacts that address.

## Children

Aidit Studio is not directed at children and does not knowingly collect any information from anyone.

## Changes

If this policy changes, the new version will be published here with a new date. If Aidit Studio ever adds usage statistics or crash reports, this page will say so, and what they contain, before the version that adds them is released.

## Contact

Questions about privacy: anudeep2806@gmail.com
