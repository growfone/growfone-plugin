![Growfone: your business phone, in the conversation. A voice turns into a written answer to "Who should I call back first?"](assets/banner.png)

# Growfone

Growfone is a business phone system for calls, SMS, WhatsApp, email, contacts and leads. This plugin connects your Growfone workspace to Claude and adds ready-made skills for the work around your calls: who to call back, what to say, what to write down and what to do next.

## What you can ask

- "Who called while I was away, and who should I call back first?"
- "Prepare me for my next call."
- "Write up that last call, set the outcome and remind me on Thursday."
- "Which leads have gone quiet, and what should I send them?"
- "Turn this into a PDF and email it to the client."
- "Plan a calling campaign for everyone tagged Expo."

## Skills

![Ten skills around every call: two before it, four after it and four across the week. The call itself is yours.](assets/skills.png)

**Before the call**

| Skill | What it does |
| --- | --- |
| `daily-briefing` | What needs you today: tasks, missed calls, voicemails, unread messages and meetings |
| `call-prep` | Everything worth knowing about a person before you call them |

**After the call**

| Skill | What it does |
| --- | --- |
| `call-wrap-up` | Records the outcome, notes, tasks and callback |
| `missed-call-follow-up` | Finds missed calls nobody returned, says who to call first and drafts the messages |
| `customer-message` | Replies by SMS or WhatsApp, with the consent and 24-hour rules checked first |
| `send-document` | Makes a PDF, Word or Excel file with your logo and sends it from your own mailbox or by WhatsApp |

**Across the week**

| Skill | What it does |
| --- | --- |
| `pipeline-review` | Where open leads stand, which are stuck and what to do about each |
| `calling-campaign` | Prepares a calling campaign that your team dials in Growfone |
| `business-report` | Calls, messages and sales for a week or month on one page |
| `build-automation` | Turns "when this happens, do that" into a Growfone automation |

## Get started

1. Add the plugin. In Claude Code: `/plugin install growfone --marketplace growfone/growfone-plugin`
2. Connect Growfone, sign in, and choose the workspace and what Claude may do.
3. Ask for your daily briefing.

You need a Growfone account. If you use the Growfone connector already, the plugin uses the same connection.

## You stay in control

![You ask for a quote to be sent on WhatsApp. Growfone shows the message, the number and the file. It is sent after you answer "Yes, send it."](assets/approval.png)

- **It asks first.** Before a message, email or invitation goes out, a campaign starts, an automation is turned on, a live board link is made or a teammate's role changes, you see exactly what will happen and say yes.
- **It works as you.** Claude sees and does only what your Growfone role and the permissions you approved allow. Growfone checks this on every request.
- **It can't delete anything**, make payments or read your email inbox. It doesn't start AI phone calls.
- **Messages and calls use your Growfone credits**, as they do in the app.

## Recorded calls

Growfone can record and transcribe your team's calls. This is how the other person is told:

- **They call you.** Before the conversation starts, a spoken notice says that the call may be recorded. It is on by default. You can also ask callers to press 1 to agree; if they don't, the conversation isn't recorded.
- **You call them in a campaign.** After they say hello, a spoken notice says who is calling and that the call is recorded. It is on by default.
- **You dial them yourself, or start a recording during a call.** Growfone plays no notice here, so you tell the person yourself before you go on. `call-prep` puts this sentence first in your preparation. If they say no, stop the recording. You can also turn recording off for a phone number.

Keep the notices on: many countries and states require them. The plugin itself records nothing. It reads the summaries and transcripts that Growfone already has, if your role allows it.

## Data

The plugin is the folder [`plugins/growfone`](plugins/growfone). It holds instructions and the address of the Growfone connector, `https://mcp.growfone.com/mcp`. It has no scripts, runs nothing on your computer and stores nothing. When Claude uses Growfone, the details needed for that request go to Growfone, and the answer comes back to Claude. That can include contacts, call summaries and transcripts, messages, leads and calendar entries. See the [privacy policy](https://www.growfone.com/privacy-policy).

## Help

[Guide](https://www.growfone.com/mcp/guide) · [Contact](https://www.growfone.com/contact) · support@growfone.com

Found a problem or have an idea? [Open an issue](https://github.com/growfone/growfone-plugin/issues/new/choose). Security reports go through [SECURITY.md](SECURITY.md).

Made by Growfone Innovations Private Limited. The files in this repository are under the [MIT licence](LICENSE); the Growfone name, logo and pictures are not.
