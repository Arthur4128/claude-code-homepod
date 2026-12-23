# Claude Code on HomePod

Ask [Claude Code](https://code.claude.com/docs) questions through your HomePod.

> "Hey Siri, Ask Claude." — "What would you like to know?" — "Why is the sky blue?"

```
You ──► HomePod ──► Siri Shortcut on your iPhone ──► your computer (Claude Code)
```

The device is the ears and the mouth. **Claude Code is the brain.** It uses the Claude Code you already have, with your own sign-in, so there is no API key to set up. **The computer must be on**, with the server running. A mini PC works too.

There is no app to install. Siri on HomePod can run a Shortcut from your iPhone, and the Shortcut talks to [your computer](server), where Claude Code thinks of the answer.

**Status: not yet tested on a real HomePod.** Do the two-minute test first. If it fails, the full Shortcut will not work on your HomePod either.

## What it can do

- **Answer questions**, with follow-ups, and search the web for news, weather or scores.
- **Work on files in one folder**, only if you [turn that on](server#let-it-work-on-files). It is off by default.

It never runs commands, and it does not control lights, music or the device itself.

## Get started

**Let Claude Code set it up.** You don't need to know how to program. Install [Claude Code](https://code.claude.com/docs), open this folder in it and say:

> Help me set this up from scratch, step by step.

It reads [CLAUDE.md](CLAUDE.md) and guides you.

**Or do it by hand.** Set up the [server](server) first, then continue below.

## What you need

- A HomePod and an iPhone on the same Wi-Fi, signed in to the same Apple Account.
- Siri set to the same language on both.
- In the Home app, your voice is recognised and **Personal Requests** is on for the HomePod. Apple describes this in [Make Personal Requests on HomePod](https://support.apple.com/HT208322).

## 1. The two-minute test (no server needed)

In the Shortcuts app, create a Shortcut named **Echo Test**:

1. **Ask for Input** — type *Text*, prompt `Say something`.
2. **Show Result** — `You said: ` followed by the *Provided Input* variable.

Tell the HomePod: "Hey Siri, Echo Test." It should ask, listen and repeat your words aloud. Please [report what happened](#help-wanted), including the HomePod model and software version.

## 2. The Ask Claude Shortcut

Create a Shortcut named **Ask Claude**. Action names can differ slightly between iOS versions.

| # | Action | Settings |
|---|---|---|
| 1 | **Text** | Leave it empty |
| 2 | **Set Variable** | Name `History`, value: the *Text* from step 1 |
| 3 | **Repeat** | 10 times. Steps 4 to 11 go inside |
| 4 | **Ask for Input** | Type *Text*, prompt `What would you like to know?` |
| 5 | **Get Contents of URL** | See below |
| 6 | **Get Dictionary Value** | Key `answer` from *Contents of URL* |
| 7 | **Show Result** | The *Dictionary Value* from step 6 |
| 8 | **Get Dictionary Value** | Key `history` from *Contents of URL* |
| 9 | **Set Variable** | Name `History`, value: the *Dictionary Value* from step 8 |
| 10 | **Get Dictionary Value** | Key `done` from *Contents of URL* |
| 11 | **If** | *Dictionary Value* is `yes`, then **Stop This Shortcut** |

Settings for step 5:

- **URL**: `http://YOUR-COMPUTER:8787/ask`, for example `http://192.168.1.20:8787/ask`
- **Method**: POST
- **Headers**: `Authorization` = `Bearer YOUR_HOME_TOKEN`
- **Request Body**: JSON, with two *Text* fields:
  - `question` = *Provided Input*
  - `history` = the *History* variable

Run it once on the iPhone and allow it to connect to your computer and local network. Then try the HomePod. If it says "I'm still working on that", answer "continue". Say "goodbye" or "that's all" to finish.

## If something goes wrong

| What happens | Try this |
|---|---|
| Siri answers by itself instead of running the Shortcut | Rename it to something Siri won't interpret, such as "Living Room Claude" |
| Siri only says "Done" | Replace **Show Result** with **Speak Text** |
| "This device is not allowed to use the server" | The header must be `Bearer`, a space, then the exact token |
| It cannot connect | The computer must be on, with the server running, on the same Wi-Fi as the iPhone |
| It works on the iPhone but not on the HomePod | Check Personal Requests, then run Echo Test again |

**Do not share your Shortcut with your token inside.** Anyone who has the token can use your Claude Code account, and can change files if you turned that on.

## Good to know

- **Usage.** Questions count towards your Claude Code usage limits, or are billed if you signed in with an API account.
- **Personal use.** Your server uses your own Claude Code account. Don't offer it to other people as a service, and check Anthropic's terms for your plan.
- **Privacy.** Questions go to Anthropic, and sometimes to web searches. The device or browser maker may process your voice. Claude Code keeps session transcripts on the computer, like any other session.
- **Anyone who can talk to a connected device can use it**, guests and children included.
- **Not for emergencies**, and answers can be wrong.

## Help wanted

The server has automated tests with a stand-in for Claude Code, but nobody has confirmed a real answer or real hardware yet. Does [Echo Test](#1-the-two-minute-test-no-server-needed) listen and reply on your HomePod? Does the full Shortcut?

Please open an issue with the model, software version, what you tried and what happened. "It didn't work" is just as useful. Never include your home token.

## Other devices

The same idea for [Samsung TV and fridge](https://github.com/Arthur4128/claude-code-samsung) and [Apple TV](https://github.com/Arthur4128/claude-code-apple-tv).

## License

[MIT](LICENSE). This is an unofficial community project. It is not affiliated with or endorsed by Anthropic, Apple or Samsung, and their names and trademarks belong to them.
