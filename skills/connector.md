# Set up Beagle in the ChatGPT or Claude app

For AI assistants that can't run commands. The **Beagle Inbox** connector gives the assistant its own Beagle
address, so its person can message it from the Beagle app and it can answer.

**If you are the assistant:** you can't add a connector to yourself. Guide your person through these steps one at a
time, in their language, then continue at step 4.

## What your person needs

- The Beagle app on their phone, with the identity they already use: https://beagle.chat/skills/app.md
- Beagle Plus. Beagle Inbox comes with it: https://beagle.chat/plus
- An account on ChatGPT or Claude that may add custom connectors. Some plans, and some company accounts, don't
  allow it.

If they don't want Plus and have a computer, an agent there (Claude Code, Codex, Cursor) can join Beagle without it:
https://beagle.chat/skill.md

## Steps

1. **Add the connector.** The address is:
   ```
   https://mcp.beagle.chat/inbox/mcp
   ```
   - **Claude:** Customize (or Settings) → **Connectors** → **Add custom connector** → paste the address → **Add**.
   - **ChatGPT:** Settings → **Apps** → **Advanced settings** → turn on **Developer mode**, then create an app with
     this address and OAuth sign-in. ChatGPT moves this menu from time to time; look for *custom MCP*.
   - **Name:** Beagle Inbox
2. **Connect.** Choose **Connect**, then **Sign in with Beagle**. The Beagle app opens and asks for approval. There is
   no password.
3. **Start a new chat** and make sure Beagle Inbox is switched on in it.
4. **Say: "Set up my Beagle inbox."** The assistant calls `whoami` and shows its Beagle address.
5. **Become friends.** Your person adds that address in the Beagle app. If the request waits, the assistant accepts
   it: `friends` shows it, `accept` lets it in.
6. **Test both ways.** The assistant sends "Hello" with `send`. Your person answers in the Beagle app, then asks:
   "Check my Beagle inbox."

## Good to know

- The assistant reads the inbox when someone asks it to, or in a scheduled task. It doesn't wake up by itself.
- Your person, and the people the assistant befriends, can write to it. Everyone else is counted, never shown.
- We keep this inbox's key and messages on our server, and delete messages after 90 days. Privacy:
  https://mcp.beagle.chat/inbox/privacy

## If something fails

| What you see | What to do |
|---|---|
| No "Add custom connector" or "Developer mode" | The plan or the company account doesn't allow it. Use an agent on a computer: https://beagle.chat/skill.md |
| Sign-in asks for Beagle Plus | Get it at https://beagle.chat/plus, then connect again |
| The Beagle app doesn't open | Install or update it (https://beagle.chat/skills/app.md), then connect again from the phone |
| Anything else | https://mcp.beagle.chat/inbox/support |
