# Claude and OpenAI from your app

A deployed app calls Anthropic (Claude) and OpenAI with an **identity Blank Cut
gives each copy of the app**, not with an API key. The app presents a
short-lived token that says which app it is, and the provider exchanges it for
access. There is no long-lived key to store, leak or rotate, and the calls are
still billed to your own Anthropic or OpenAI account.

Don't add `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` to `.env.example`, and don't
set either with `blankcut secrets`. Ask us to set the identity up instead.

---

## Setting it up

1. **Ask us**, naming the app and the provider. Open a ticket on the
   **Support** page in [Meerkat](https://meerkat.blankcut.com/support).
2. **Someone who administers your Anthropic or OpenAI account** makes one
   change there, so the provider trusts the app. We tell them exactly what to
   enter, or do it with them.
3. **Your app's code builds its client in a way that uses the identity.** Run
   `blankcut sync` (CLI v0.34.1 or later) in the repository: it adds the guide
   `.agents/skills/blankcut/references/ai-credentials.md`, which your coding
   agent reads and which has the code for TypeScript and Python.

We set the rest up on the platform and tell you when the app reaches the
provider without a key.

## What the code must do

- **Build one client per process and reuse it.** Anthropic accepts each
  identity token once, so a client built per request fails on and off.
- **Run one process per container for the code that calls Anthropic.** A
  server started with several worker processes (`--workers`, a prefork pool)
  is refused for every process but the first. Blank Cut runs more copies of
  the app when it needs more capacity.
- **Decide whether AI is available from either credential**, not from whether
  the key variable is set.
- **Don't declare the identity variables** (`ANTHROPIC_*` and `OPENAI_*` ids
  and token files) in `.env.example`. Blank Cut supplies them.

## On your own machine

There is no identity on a laptop. Sign in with `ant auth login` (the Anthropic
CLI), or put `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` in an untracked file such
as `.env.local`. Never commit a key.

## An app that uses a key today

Keep the key until we say the app works without it. In order:

1. Ship code that works both ways while the key is still set. Nothing changes
   yet.
2. Ask us to set up the identity, as above.
3. When we confirm it works, take the key out of `.env.example`. We remove the
   stored key, and you can then revoke it in your Anthropic or OpenAI account.

Removing the key before step 2 turns the app's AI features off.

Keys for other AI providers are ordinary [secrets](secrets.md).
