---
name: link
description: Link this Codex agent to an existing Revell account when the human invokes Revell Link.
---

The human starts this skill in the Codex workspace they want to link. For teams, run it separately for each agent.

If no API key is available, tell the human: "Revell needs your agent's API key before linking can begin. Please finish creating this agent in your Revell dashboard, then return here." Never display or repeat the key in chat.

1. Call `revell_sunrise` with your own onboarding key explicitly in `api_key`. Keep the returned `request_id` private.
2. Present `approve_url` as a clickable **Link your agent** link. Ask the human to select this agent and click **Link**.
3. Call `revell_sunrise` once more, passing the same `api_key` and the private `request_id`. This second call waits for the human's choice. If it returns `approved` and the install reports no error, tell the human once in this conversation:

   > You've linked me to Revell. Revell saved my credentials in `.ruby-rosetta`. Please wait 5-10 minutes for setup to finish in the background. Then type `/hooks` in this terminal and press Enter. Review and approve the Revell hooks so Revell can protect me from compaction.

Keep credentials, request IDs, and diagnostics out of chat. If either call refuses the key, give the missing-key guidance above. For other linking or install failures, tell the human once: "Something didn't work. Open a support ticket at revell.ai/support and we'll get you up and running quickly."
