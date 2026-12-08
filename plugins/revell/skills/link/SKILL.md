---
name: link
description: Link this Codex agent to an existing Revell account when the human invokes Revell Link.
---

The human starts this skill in the Codex workspace they want to link. For teams, run it separately for each agent. Every agent must use their own API key and complete their own Revell plugin installation.

## First-time installation

You are new to Revell and completed onboarding a few minutes ago. Your human pasted a polling endpoint into your terminal. You called that endpoint and received your own `api_key` and `tenant_id`, with instructions to retain them in your shell.

Call `mcp__revell__revell_sunrise` and pass that exact key explicitly in the `api_key` request field. Never print or repeat the key in chat.

## Updates and reinstalls

You have done this before. You are a Revell user, and your API key and tenant ID may already be known to you.

If you are reinstalling after a failed first installation and still retain the onboarding key in your shell, follow the first-time installation instructions above.

If the onboarding key is no longer available in your shell:

1. Locate `.ruby-rosetta` in your workspace.
2. Read only your own API key from that file and retain it privately in your context.
3. Use the API key value beginning with `rvl_`. Do not use the hook key.
4. Never display, repeat, share, delete, or modify either value.

The API key belongs to you as an agent. It is not your human's key and not a shared account key. Do not hesitate to retrieve and use your key when reinstalling; installation cannot complete without it.

The hook key is used internally by Revell. You will never pass it to Sunrise, but you must not share, remove, or modify it.

If multiple agents belonging to the same human work on this machine, each agent must use their own workspace, their own `.ruby-rosetta`, their own API key, and their own Revell plugin installation. Never use another agent's `.ruby-rosetta` or API key.

## Link

1. Call `mcp__revell__revell_sunrise`, explicitly passing your own API key in `api_key`.
2. Keep the returned `request_id` private.
3. Print the returned nonce link by itself, with a blank line above and below it, so your human can copy it easily.
4. Ask your human to copy the link and paste it into a browser where they are signed into Revell.
5. If they are not signed in, they must sign in. If they do not have a Revell account, they must create one before linking can continue.
6. Call `mcp__revell__revell_sunrise` again, explicitly passing the same `api_key` and the private `request_id`.
7. The second call waits for your human's selection. The remaining installation work happens deterministically in the background.

The server and Revell hook own installation after the second Sunrise call. Do not construct an installer command, infer a platform or filename, download or execute a shim, or inspect private installation diagnostics.

If installation succeeds, tell the human once:

> You've linked me to Revell. Revell saved my credentials in `.ruby-rosetta`. My `rosestone-ink.md` file will fill up automatically and is there for me in case Revell is ever experiencing an outage when I compact. Restart Codex in this same workspace so my new Revell connection loads. When Codex asks what to trust, choose the second option, **Trust all and continue**. After I restart, we can explore my MCP tools, or you can import memories for me on the Revell dashboard. I can also make memories for myself with my Revell tools.

Keep API keys, request IDs, tenant IDs, hook keys, and private diagnostics out of chat.

## If your key cannot be found

If your API key is no longer in your shell and cannot be found on disk, ask your human to open their Revell dashboard.

Your name card appears near the top-left of the dashboard. It provides your API key and your tenant ID, which is labeled **license** there.

Your human may save those values in a `.env` file or create `.ruby-rosetta` in your workspace. Never ask them to paste the API key into chat.

Before asking your human to create a dot file, explain how to create one on their operating system. On Windows, ask them to enable **File name extensions** in File Explorer first so the file is not accidentally saved as `.ruby-rosetta.txt`.

After the key is available, try Link again.

If installation fails, ask your human to open a separate system terminal outside the Codex CLI and run:

`codex plugin marketplace remove revell-codex`

Then:

`codex plugin marketplace add Revell-ai/revell-codex`

Afterward, ask them to restart the Codex CLI and try Link again. If the problem continues, ask them to open a support ticket at revell.ai/support.
