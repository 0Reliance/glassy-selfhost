# Cloud Sync

Cloud Sync keeps this Glassy and one other Glassy in step. The other one is either:

- **your Glassy cloud account** (app.glassy.fyi or clear.glassy.fyi), so your notes are also
  there when you're away from this machine, or
- **a Glassy DIY you belong to**. Only your own things travel; what others share with you
  stays there. If you're removed from its people, the link ends, or
- **a second Glassy you run yourself**, on your own server. That is a Zero Reliance Pair:
  two machines that are both yours, with no Glassy server in between. Setup is in
  [PAIRING.md](../PAIRING.md).

Sync is off until you turn it on.

## Turn it on

1. On **this Glassy**, open Settings → Connections → Another Glassy.
2. Choose **Glassy cloud**, **Glassy Clear**, or **Another Glassy** and type its address as you see
   it in your browser.
3. The other Glassy opens. Sign in there if it asks, check that the address it shows is this Glassy's,
   and choose **Allow**. You come back here, connected.

Both sides then copy what the other is missing, including everything from before you connected.
With a large library this takes a while; the page says how much is left.

The address has to start with `https://`, unless the other Glassy is on this machine, your home
network or your tailnet.

### With a token, when Allow can't be used

An older Glassy, or one whose page you can't open from here, takes a token:

1. On **the other Glassy**, open Another Glassy and choose **Make a token to paste by hand**. Copy it.
   It is shown once.
2. On **this Glassy**, choose **Connect with a token instead**. Put the other Glassy's address in
   **Syncs to** and the token in **Pair token**. Each box is saved when you leave it or press Enter;
   there is no Save button. It takes effect at the next sync, with no restart.

The sync token is separate from your self-host pairing token.

### Several Glassys

Any number up to 20 can connect to one Glassy, for example two computers with Glassy Desktop and a
server at home. Each has its own token and its own line under **Connected to this one**, and gets
every change. What one sends reaches the others through the Glassy they share. Turn one off there and
the others go on.

Before 2.90 an account had one token. A Glassy connected with it keeps working. If two computers use
it, each gets only part of the changes: connect each one again, then turn the earlier token off.

## What syncs

Notes, documents and their folders, bookmarks, voice recordings, calendars and events,
conversations, pinned tags, collections, highlights, review requests and custom backgrounds.
**What syncs** in the panel lets you turn each kind on or off. A kind you turn off waits; it
isn't lost, and it flows again when you turn it back on.

A few things to know:

- **Workspaces pair by name.** Your main workspace syncs with the other side's main workspace,
  and the rest match by name. A workspace missing on the other side is made there. Moving an
  item to another workspace on one side moves it on the other.
- **Public stays where you set it.** Whether a note, document or bookmark is public never
  travels. Something that arrives by sync is private on the Glassy it arrives at, until you
  make it public there.
- **Images and audio** travel after the items that use them, both ways. Each side needs 2.90 for a
  recording's sound to go to the other Glassy as well as come from it. Give a large library a few
  rounds.
- **Calendar events synced to a Glassy cloud account count toward its storage.** The panel
  says so where you choose.
- **Changes made here leave within about a minute.** Changes made on the other side arrive at the next
  round, which runs every five minutes, or at once with **Sync now**. On a Free cloud account rounds
  run at most twice an hour.
- **Your agents on both Glassys.** An agent holds a separate key on each Glassy; give it the same
  name on both so its notes and memories line up. What an agent writes, its own memories, and its
  questions under Decisions with your answers travel. Answer a question on either Glassy and it is
  carried out where it was asked. The agent's keys, notices and reminders, and plan limits stay on
  each Glassy. Agents' details: [agents/REFERENCE.md](../agents/REFERENCE.md#when-the-person-uses-both-cloud-sync).

Both sides should run the same version of Glassy. Update one, then the other.

## Direction and conflicts

In **Sync settings**:

- **Direction:** Two-way, Push to cloud, or Pull from cloud.
- **Conflicts:** when the same item changed on both sides, the newest change wins. You can
  choose "The cloud's version wins" instead.

## What Cloud Sync is not

It is not a backup. What you delete on one side is deleted on the other, and a mistake travels like
any other change. Keep [backups](backups.md).

Connecting an empty Glassy does bring your things over: a new connection copies what each side is
missing. If something from before is missing later, choose **Copy everything again**. It adds what
isn't there and never replaces a newer version. Old versions of an item and the contents of files
that are gone from both sides can't come back this way.

## Known limits

- A workspace's new name or color doesn't travel after pairing. Change it on each side.
- Removing a workspace on one side doesn't remove it on the other.
- Deleting a bookmark, collection, highlight, conversation or pinned tag may not travel.
  Delete it on the other side too.

## If something looks wrong

Settings → Connections → Another Glassy shows the state of the connection, how many changes are
waiting to be sent, and anything held back. Under **Connected to this one** it also says when each
connected Glassy was last here. If files are reported missing, check that both
sides are on the same version and have disk space before assuming anything is lost.

For scripts: `GET /api/sync-token/health` (signed in) reports the same state. More detail in
the [operations reference](reference/operations.md#12-cloud-sync-cross-instance-data-sync).
