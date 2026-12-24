# RAMen Memory for Claude

One memory that follows you across Claude, ChatGPT, your devices and your local AI. Claude saves the lasting things
you tell it and looks them up when they matter, so you stop repeating yourself in every new chat. The newest fact
wins, and when the memory has nothing, Claude says so instead of guessing.

![RAMen](assets/ramen-256.png)

## Install

In Claude Code:

    /plugin install ramen-memory --marketplace MatthewLeibel/ramen-plugins

On Claude Code older than 2.1.275:

    /plugin marketplace add MatthewLeibel/ramen-plugins
    /plugin install ramen-memory@ramen

Sign in once: type `/mcp`, choose ramen-memory, press Enter and paste your RAMen license key (RAMen Free, or RAMen Pro
with a 14-day trial: https://getramenai.com/#plans). Test it: ask "What does RAMen know about me?"

Updates are off by default for marketplaces other than Claude Code's own. Turn them on in `/plugin` > Marketplaces >
ramen > Enable auto-update.

This plugin is for Claude Code. How RAMen works in claude.ai and in the Claude apps is shown at
https://getramenai.com/claude/.

## Try it

- "Remember that my sister's birthday is 14 March and that she loves gardening."
- "What do you know about how I like my emails?"
- "This session is getting long. Save it to RAMen so that I can go on in a fresh one."

## What it does

- `recall`: finds what you told any of your AI apps, with how you like your answers and your must-know facts first.
- `remember`: saves a lasting fact, in your words. Guesses wait for your OK. Must-know facts (up to 12; 3 on RAMen
  Free) go to every app with every lookup.
- `save_thread`, `resume_thread`, `recall_thread` (RAMen Endless): save a long session, continue it fresh or in
  another app, and find a detail in it. With RAMen Pro a long session is also saved as it grows, about every 15
  messages; you can switch that off.
- `forget`: deletes what you ask Claude to forget.
- `memory_status`: what RAMen keeps, guesses waiting, open items and saved sessions; it can also change settings
  when you ask.

The skill tells Claude when to use them.

## Privacy

- RAMen Online (https://ramen-online.matthewsleibel.workers.dev/mcp) runs on Cloudflare, connected over HTTPS with
  OAuth. Your key is kept as a one-way hash; the copy used to re-check your plan is encrypted.
- The plugin runs nothing on your computer. Claude sends RAMen only what it saves and what it looks up, never whole
  conversations. Your memory is encrypted at rest, and never read, sold or used for training.
- With RAMen Pro you can keep your memory on your own computer (On my devices). Claude still reaches it through the
  same server while that computer is on.
- Delete anything any time: ask Claude, or use your RAMen page
  (https://ramen-online.matthewsleibel.workers.dev/app), where Settings > Delete everything removes it all.

Privacy policy: https://getramenai.com/privacy.html · Terms: https://getramenai.com/terms.html ·
Help: support@getramenai.com
