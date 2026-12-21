<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="mearem-logo-dark.png">
    <img src="mearem-logo.png" width="257" height="76" alt="mearem">
  </picture>
</h1>

**Every LinkedIn, email and WhatsApp conversation, one thread per person, for the AI you already use.**

mearem is a Mac app. It keeps a searchable index of your own mail and chats on your own Mac, ties each message to the right person, and lets the AI apps you connect (Claude, ChatGPT, Cursor and anything else that speaks MCP) search it, brief you on someone, and draft replies for you to approve.

- **It runs on your Mac.** The index stays on your disk. There is no mearem cloud holding your mail or chats, and they are never sent to us. What an AI app reads through mearem goes to that app's provider, which is your choice.
- **Mail and chats together.** Gmail, Apple Mail and Thunderbird for email; Beeper for LinkedIn, iMessage, Signal and other chats; WhatsApp through Beeper or read by the Mac itself.
- **Nothing sends without you.** A model can draft; you approve.

[Download for Mac](https://mearem.com) · [Guides](https://mearem.com/guides) · [Connect an AI app](https://mearem.com/connect) · [Privacy](https://mearem.com/privacy)

## What is here

| Repository | What it is |
|---|---|
| [mearem-bridge](https://github.com/mearem/mearem-bridge) | The program mearem starts to read WhatsApp as a linked device: a mautrix (`bridgev2`) bridge with no Matrix homeserver. AGPL-3.0. |

The Mac app itself is not open source. It starts mearem-bridge as a separate program and reads its output, and its Acknowledgements link to the bridge's source at the version it carries.

## Get in touch

support@mearem.com. For a problem with mearem-bridge, open an issue in its repository; please report a security problem by email.

mearem is made by Turbo Labs, LLC.
