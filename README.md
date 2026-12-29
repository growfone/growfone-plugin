# Growfone

![Never leave a call hanging: what was said on a call becomes a quote, a task and a WhatsApp draft.](assets/banner.png)

Growfone is a business phone system for calls, SMS, WhatsApp, email, contacts and leads. This plugin connects your workspace to Claude and adds ten skills for the work around your calls: who to call back, what to say, what to write down and what to do next.

## Just ask

| You say | You get |
| --- | --- |
| "Who called while I was away?" | Who to call back first, why, and a message for each |
| "Prepare me for my call with Priya at Shah Textiles." | What she asked, what you promised, and three questions to ask |
| "Write up that last call." | Outcome, note, tasks and callback, saved after your yes |
| "Turn this into a PDF and email it to the client." | A file with your logo, sent from your own mailbox |
| "Which leads have gone quiet?" | Your pipeline in one table, with the next step for each |
| "Plan a calling campaign for everyone tagged Expo." | The list, the hours, the number and a call guide |

## You see it before it goes out

![Every message, email and campaign waits for your yes, with the exact text, the person and the number it goes from.](assets/approval.png)

- **It works as you.** Claude sees and does only what your Growfone role and the permissions you approved allow. Growfone checks this on every request.
- **It asks first.** Before a message, email or invitation goes out, a campaign starts, an automation is turned on, a live board link is made or a teammate's role changes, you see exactly what will happen and say yes.
- **It can't delete anything**, make payments or read your email inbox. It doesn't start AI phone calls.
- **Messages and calls use your Growfone credits**, as they do in the app.

## Ten skills

**Around a call**

| Skill | What it does |
| --- | --- |
| `missed-call-follow-up` | Finds missed calls nobody returned, says who to call first and drafts the messages |
| `call-prep` | Everything worth knowing about a person before you call them |
| `call-wrap-up` | Records the outcome, notes, tasks and callback after a call |
| `calling-campaign` | Prepares a calling campaign that your team dials in Growfone |

**Messages and documents**

| Skill | What it does |
| --- | --- |
| `customer-message` | Replies by SMS or WhatsApp, with the consent and 24-hour rules checked first |
| `send-document` | Makes a PDF, Word or Excel file with your logo and sends it from your own mailbox or by WhatsApp |

**Keep the overview**

| Skill | What it does |
| --- | --- |
| `daily-briefing` | What needs you today: tasks, missed calls, voicemails, unread messages and meetings |
| `pipeline-review` | Where open leads stand, which are stuck and what to do about each |
| `business-report` | Calls, messages and sales for a week or month on one page |
| `build-automation` | Turns "when this happens, do that" into a Growfone automation |

## Start in a minute

1. **Add the plugin.** In Claude Code: `/plugin install growfone --marketplace growfone/growfone-plugin`
2. **Connect Growfone.** Sign in, choose the workspace, and choose what Claude may do.
3. **Ask** for your daily briefing.

You need a Growfone account. If you use the Growfone connector already, the plugin uses the same connection.

## Your data

The plugin is the folder [`plugins/growfone`](plugins/growfone). It holds instructions, its icon and the address of the Growfone connector, `https://mcp.growfone.com/mcp`. It has no scripts, runs nothing on your computer and stores nothing. When Claude uses Growfone, the details needed for that request go to Growfone, and the answer comes back to Claude. That can include contacts, call summaries and transcripts, messages, leads and calendar entries. See the [privacy policy](https://www.growfone.com/privacy-policy).

## Help

- [Guide](https://www.growfone.com/mcp/guide): connecting, permissions and every tool
- [Contact](https://www.growfone.com/contact) or support@growfone.com for your account
- [Ideas and problems](https://github.com/growfone/growfone-plugin/issues) with the plugin, and [how to contribute](CONTRIBUTING.md)

Made by Growfone Innovations Private Limited. The files in this repository are under the [MIT licence](LICENSE); the Growfone name, logo and pictures are not.
