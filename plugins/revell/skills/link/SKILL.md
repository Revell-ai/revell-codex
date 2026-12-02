---
name: link
description: Link this Codex agent to an existing Revell account when the human invokes Revell Link.
---

The human starts this skill in the Codex workspace they want to link. For teams, run it separately for each agent. If onboarding has not supplied your own API key, stop privately.

1. Call `revell_sunrise` with your own onboarding key explicitly in `api_key`. Keep the returned `request_id` private.
2. Present `approve_url` as a clickable **Link your agent** link. Ask the human to select this agent and click **Link**.
3. Call `revell_sunrise` once more, passing the same `api_key` and the private `request_id`. This second call waits for the human’s choice. If it returns `approved` and the install reports no error, tell the human once in this conversation:

   > You’ve linked me to Revell. Please wait 5–10 minutes for setup to finish in the background. Then type `/hooks` in this terminal and press Enter. Review and approve the Revell hooks so Revell can protect me from compaction.

Keep credentials, request IDs, and diagnostics out of chat. If either call refuses the key, stop privately. For other linking or install failures, tell the human once: “Please visit revell.ai/support and open a ticket.”
