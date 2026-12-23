# The Siri Shortcut

This is step 6 of the [README](README.md).

## What you need

- A HomePod and an iPhone on the same Wi-Fi, signed in to the same Apple Account.
- Siri set to the same language on both.
- In the Home app, your voice is recognised and **Personal Requests** is on for the HomePod. Apple describes this in [Access personal content and requests on HomePod](https://support.apple.com/HT208322).

## 1. The two-minute test (no server needed)

In the Shortcuts app, create a Shortcut named **Echo Test**:

1. **Ask for Input** — type *Text*, prompt `Say something`.
2. **Show Result** — `You said: ` followed by the *Provided Input* variable.

Tell the HomePod: "Hey Siri, Echo Test." It should ask, listen and repeat your words aloud. Please [report what happened](https://github.com/Arthur4128/claude-code-homepod/issues), including the HomePod model and software version.

## 2. The real Shortcut

**Choose your phrase first.** The Shortcut's name is what you say after "Hey Siri". It can be anything short that Siri doesn't already understand, and it does not need to mention Claude. Create a Shortcut with that name. Action names can differ slightly between iOS versions: **Show Result**, for example, may be called **Show Content**.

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
| Siri answers by itself instead of running the Shortcut | Choose another phrase, one that doesn't sound like a normal request |
| Siri only says "Done" | Replace **Show Result** with **Speak Text** |
| "This device is not allowed to use the server" | The header must be `Bearer`, a space, then the exact token |
| It cannot connect | The computer must be on, with the server running, on the same Wi-Fi as the iPhone |
| It works on the iPhone but not on the HomePod | Check Personal Requests, then run Echo Test again |

**Do not share your Shortcut with your token inside.** Anyone who has the token can use your Claude Code account, and can change files if you turned that on.
