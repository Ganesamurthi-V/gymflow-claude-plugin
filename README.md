# GymFlow for Claude

Connect Claude to your gym on [GymFlow](https://www.thegymflow.in), gym management software for independent gyms in India.

## What you can ask

- "How did my gym do this month?"
- "Whose memberships expire this week?"
- "Who has pending dues?"
- "Show attendance for the last 7 days."

Claude can also send a payment reminder, check a member in, or mark a due as paid. Each of these shows a preview first and happens only after you confirm.

## Setup

1. You need a GymFlow gym owner account with an active plan.
2. In GymFlow, open the account menu, choose **Integrations**, and turn on **AI assistant**.
3. Install this plugin, connect the GymFlow server, sign in and approve access.

The plugin contains no code. It points Claude to the hosted GymFlow server at `https://app.thegymflow.in/api/mcp`. Member data you ask about is sent to Claude to answer you.

[User guide](https://www.thegymflow.in/ai-assistant-guide) · [Privacy policy](https://www.thegymflow.in/privacy) · [Terms](https://www.thegymflow.in/terms)
