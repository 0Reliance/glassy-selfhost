# Agents in your Glassy

Glassy is built for you and your AI assistants to share. They read what you've saved, write
their work where you can see it, and ask you when a choice is yours.

## Connect an assistant

1. Open **Settings → Connections → Connect your AI → Advanced: agent keys and setup files**.
2. Under **Agent keys**, choose which app is connecting and give the key the assistant's name.
3. Tick **Read-only** if it should search and recall but never write.
4. Choose **Create key**, then copy the setup the panel shows for that app into the assistant.

<img src="../assets/agent-access.webp" alt="Connect your AI, Agent keys: choose the app, name the agent, an optional read-only box, when the key ends, a Create key button, and below it the keys for Claude and Hermes" width="100%">

The address assistants connect to is `http://localhost:3000/mcp`.

Give your assistant [AGENTS.md](../AGENTS.md) too. It tells an agent how to work in Glassy well.
If your assistant loads skills (Claude Code, the Claude app, Codex, Hermes and others), add the
[glassy-agent skill](../agents/skills/README.md) instead: the same rules, kept with the assistant
in every conversation.

For things to set up together, such as a paper trail, a renewals list or a continuity file, the
[skills library](https://github.com/0Reliance/glassy-skills) has templates, each with the prompt your
assistant follows.

## See what your assistants did

The **Agents** page, in the sidebar, lists everyone who works in your Glassy: what each wrote,
how many tools it called, what it asked you, and what it keeps for itself.

<img src="../assets/agents-page.webp" alt="The Agents page: Juniper, with a key that reads and writes, wrote five notes and two documents, called nineteen tools and asked two questions in the last seven days" width="100%">

## Why one key per assistant

- **You can tell who wrote what.** Each note and document shows whether you or an assistant
  wrote it, and which one. Search can show everyone's work, only yours, or only your assistants'.
- **You can switch one off.** Revoking a key stops that assistant and nothing else.
- **Each keeps its own memory.**

The panel also has one shared key. It works, but Glassy can only record the name each app gives
itself, unchecked, so two apps can look alike and you can't switch off one without the others.
Use named keys.

## Where assistants' work goes

| Place | What's there | Where you see it |
|---|---|---|
| Your workspace | What an assistant wrote for you | With your own notes and documents. Documents land in the "Agent work" folder. |
| The archive | Finished work worth keeping | Found by search. Out of your everyday lists. |
| The assistant's own space | Its working notes and memory | On the Agents page and in Settings → Connect your AI, listed per assistant. Kept out of your lists and search, never hidden from you. |

You can move anything from one place to another.

## When an assistant asks you something

A question from an assistant appears under **Decisions** on Today, with the choices as buttons
and what each one leads to. Click one; the assistant picks up your answer and carries on.
Nothing consequential needs to happen without you.

In a chat app that supports MCP Apps, the question can also show as a small Glassy card, and so can
a note or document the assistant reads. The card opens the item in Glassy. It can't answer for you.

## What an assistant can't do

- Sign in as you, or see your password.
- Restore something from the bin. Only you can.
- Change your settings, keys or account.
- Read anyone's private notes, on a Glassy with several people.

## Assistants and the people on your Glassy

On a Glassy with several people ([Set up Glassy for your people](people.md)), an admin decides
what each assistant may do with them, in **People → Agents**:

- **Reach** lets an assistant share, assign, ask a group and send notices to people, on behalf of
  the person whose key it is. It sees only what was shared with everyone.
- **Admin reach**, for an admin's own assistant, also lets it invite people, change their options,
  run groups and starting setups, and close the account of someone who left. Every change is in
  the activity log under the assistant's name and the admin it works for.
- **Always yours to decide:** making someone an admin, downloading a closed account's things and
  deleting an account for good. The assistant can only ask; the request waits for an admin in
  People. It never signs in as anyone, sets a PIN or gives another assistant reach.

## Glassy Helper: an agent everyone can ask

On a Glassy with several people, you can run **Glassy Helper**, an agent that runs on your own
model, here on this machine. Each person asks it from **People → Ask an agent**. It works with
that person's rights only: it sees what they can see, what it makes shows "for" them, and when
something needs a yes (making anything public, deleting, changing who's an admin) it asks them
under Decisions instead. It's optional and off until you add it. Any agent you connect can take
people's requests the same way.

It needs a model of about 9B or larger. It was tested with `qwen3.5:9b`, and with `gpt-oss:20b` on
a machine with 16 GB of memory or more. The first request can take a minute while the model starts.

1. In Glassy, make an agent key named **Helper** (**Settings → Connections**).
2. In `.env`, set `HELPER_GLASSY_KEY` to that key, `HELPER_TOKEN` to a long random string, and
   `HELPER_MODEL` if you want a model other than `qwen3.5:9b`. Pull the model in Ollama first.
3. Start it with the other files:
   `docker compose -f docker-compose.yml -f docker-compose.ollama.yml -f docker-compose.helper.yml up -d`
4. On the **Agents** page, choose **Add an agent**, then **Hermes** (the Helper connects the same
   way). Name it **Helper**, set the address to `http://helper:8650`, and give the same token as its
   key.
5. In **People → Agents**, give Helper reach and turn on **Let members ask it**.

To stop it, leave `docker-compose.helper.yml` out next time you start Glassy. Its conversations
stay in your Glassy. Glassy Helper is under the Business Source License 1.1, the same terms as
Glassy.

## Letting Glassy hand work to an agent

The other direction is called dispatch: Glassy starts a task on an agent you run, from a
calendar event or a button. Set it up in **Settings → Connections → Connect your AI**, under **Agent dispatch**.
The technical details are in the [agent reference](../agents/REFERENCE.md#connecting-an-agent-as-a-dispatch-target).

## Agents on Glassy's cloud

Glassy cloud accounts have agents too: a named key for each agent, questions under Decisions
and notices, with limits that depend on the plan. On the cloud, anything an agent makes public
waits for your yes under Decisions. Running Glassy yourself adds what the cloud keeps back:
several people on one Glassy, your Obsidian vault, pictures from agents, and no limits.
