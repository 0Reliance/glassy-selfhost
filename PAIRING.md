# Pairing your home appliance to your own private instance

> The **Zero Reliance Pair** — *"Link your home Glassy to your own private cloud
> instance — fully yours, no Glassy servers in the loop."*
>
> This is the walkthrough behind Settings → Connections → Zero Reliance Pair on the cloud.
> Any Glassy account can do this: since D3 (2026-10-24) the **pairing token is
> the anchor, not the membership** — no tier is checked anywhere on the sync
> path. (The cloud Settings *pane* is shown to Pair holders, active Clear
> members, and — since 2026-10-27 — lapsed Clear members now see a courtesy
> card there instead of the row silently vanishing: a pair already configured
> keeps running, and the card names both restoration paths. The manual steps
> below need no entitlement at all.)

## What you are building

Two Glassy instances talking **only to each other**:

```
┌────────────────────┐         sync (TLS)        ┌──────────────────────────┐
│  Home appliance    │  ←──────────────────────→  │  Your VPS instance       │
│  (your hardware)   │    your token, your data   │  (your VM, your domain)  │
└────────────────────┘                            └──────────────────────────┘
```

No Glassy servers are in the loop. The membership check your appliance already
performs (its cloud account) is a separate relationship and stays as it is.
Once paired, the sync path is yours: we cannot see it, throttle it, or switch
it off — and neither can anyone else.

## Before you start

- A Glassy account — free is fine (Settings → Self-hosting mints the token; see
  step 2).
- A small VPS (1 vCPU / 1 GB is plenty) with Docker and a domain you control.
- ~15 minutes.

## Step 1 — Stand up your own instance

On the VPS, run the same installer your home appliance ran:

```bash
git clone https://github.com/0Reliance/glassy-selfhost.git
cd glassy-selfhost
cp .env.example .env
# set GLASSY_MEMBER_EMAIL to YOUR Glassy account email (free accounts work),
# GLASSY_SELFHOST_TOKEN (Settings → Self-hosting on the cloud),
# and the HTTPS overlay for your domain:
docker compose -f docker-compose.yml -f docker-compose.https.yml up -d
```

Your instance now runs at `https://<your-domain>` — the same software, your
hardware, your data volume.

## Step 2 — Connect your home appliance to it

On your **home appliance**, open Settings → Connections → Another Glassy, choose **Another Glassy**
and type `https://<your-domain>`.

Your new instance opens. Sign in there as its owner, check that the address it shows is your home
appliance's, and choose **Allow**. That is all: the two machines now hold a key that only they know,
it never reaches Glassy's servers, and both start copying what the other is missing.

The license check is untouched: it goes to licence.glassy.fyi (or the optional
`GLASSY_VERIFY_CLOUD_URL`) whatever the peer is. One setting names the peer, the other is only about
the license.

## Step 3 — Only if Allow can't be used

When the browser you use can't open both machines, or one of them runs a version before 2.90, use a
token. The **home appliance presents the token; the VPS validates it.**

1. On the **VPS instance**, open Another Glassy and choose **Make a token to paste by hand**. It is
   shown once.
2. On the **home appliance**, choose **Connect with a token instead**. Put `https://<your-domain>` in
   **Syncs to** and the token in **Pair token**, and press Enter in each. It is stored encrypted and
   read at every sync: no restart.

Or, when you can't open Settings on the appliance, set `GLASSY_SYNC_TOKEN=<the token>` and
`GLASSY_SYNC_PEER_URL=https://<your-domain>` in its `.env` and restart the appliance container. A token
saved in Settings is used first.

A sync that fails with `401 SYNC_AUTH_INVALID` means the appliance has no token, or one from another
instance.

To replace a token, make a new one on the VPS, paste it on the appliance, then turn the old one off on
the VPS. Making one cuts nobody off.

## Step 4 — Verify

- Home appliance → Settings → Connections → Another Glassy → **Sync now** — it should cycle
  green against your instance.
- Change a note on either side; it appears on the other within seconds
  (push) to five minutes (pull).
- The Another Glassy page (backed by `GET /api/sync-token/health`) shows the peer,
  the last cycle's status and the per-type cursors. `GET /api/capabilities`
  reports the lane's protection in `syncLane` (`freeCyclesPerHour: null` on an
  appliance — owned hardware carries no throttle).

## If something goes wrong

- **Sync fails after connecting** — the VPS's HTTPS certificate may not be trusted yet, or a token
  made by hand came from the wrong instance. Connect again with Allow; check
  `docker compose logs glassy`.
- **You want to go back to cloud sync** — on the home appliance choose **Disconnect**, then **Glassy
  cloud** or **Glassy Clear**. If you used `.env`, remove both settings there too. Nothing is deleted on either side.
- **The membership check broke** — that is a different relationship entirely;
  see the main README's troubleshooting section.

## The honest part

- **Yours to keep.** What you buy is never taken back; existing grants are never revoked and
  never touched.
- **We never reach into running systems.** A pair you have configured keeps
  running whether or not your membership is active — we cannot stop it and we
  would not.
- **Support scope:** product bugs are ours; your VPS is yours. We will help
  with Glassy's behavior on it; the VM itself is your machine.
