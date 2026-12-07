# GymFlow for Claude

Ask about your gym in plain language, and act on the answers with your confirmation.

[GymFlow](https://www.thegymflow.in) is gym management software for independent gyms in India. This plugin connects Claude to your GymFlow account through the hosted GymFlow MCP server.

## Example questions

- "How did my gym do this month?"
- "Whose memberships expire this week?"
- "Who owes me money, and how much in total?"
- "Show attendance for the last 7 days."
- "Send a payment reminder to a member with pending dues."

## Capabilities

### Read

| Tool | What it returns |
|------|-----------------|
| Gym summary | An overview of the gym |
| Revenue report | Revenue in INR |
| Expiring memberships | Memberships that are due to end |
| Pending dues | Members who owe money, with the gym-wide total |
| Search members | Members by name or GymFlow member ID |
| Member details | Plan, dates, status, dues, plan history and recent visits |
| Attendance report | Attendance over a period |
| Attendance leaderboard | The most consistent members |

Member contact details are not returned by the member search or member details tools.

### Actions

| Action | Effect |
|--------|--------|
| Payment reminder | Sends a WhatsApp payment reminder to a member |
| Check-in or check-out | Records a member's attendance |
| Mark a due as paid | Records a payment you have received. It does not collect money. |

Every action has two steps: a preview, then your confirmation. A preview can be used once and expires after 10 minutes. Payment reminders are rate limited.

## Requirements

- A GymFlow gym owner account with an active plan
- The AI assistant turned on for your gym

Member accounts cannot use the connector.

## Setup

1. In GymFlow, open the account menu, choose **Integrations**, and turn on **AI assistant**.
2. Install this plugin in Claude.
3. Connect the GymFlow server, sign in with your owner account and approve access.

To stop access, turn the AI assistant off on the same page.

## Security and privacy

- Sign-in uses OAuth 2.1 with PKCE. Your password is never shared with Claude.
- Access is limited to your own gym.
- Information returned by a tool is sent to Claude to answer your request. See the [privacy policy](https://www.thegymflow.in/privacy).
- This repository contains configuration only, with no application code or credentials. The server address is `https://app.thegymflow.in/api/mcp`.

## Documentation and support

- [User guide](https://www.thegymflow.in/ai-assistant-guide)
- [Privacy policy](https://www.thegymflow.in/privacy)
- [Terms of service](https://www.thegymflow.in/terms)

For help, contact support from inside your GymFlow account.

## Licence

Copyright (c) 2026 GymFlow. All rights reserved. See [LICENSE](LICENSE).
