# Remove Glassy, or move it to another machine

Two different jobs. Both start the same way: take a copy of your notes first.

## Take a copy first

Follow [Backups](backups.md#keep-a-copy-somewhere-else). It saves your database, images and
recordings into one file, and tells you to keep `.env` too. If you want everything as files
you can read anywhere, use **Download everything** in Settings → Data and search → Import & export,
once in each workspace.

## Move Glassy to another machine

1. On the old machine, make the full copy and keep `.env` (see above).
2. On the new machine, install Docker, get this repository, and run `./install.sh --no-start`
   so the folder and `.env` exist.
3. Put your old `.env` in place of the new one. Without its two keys, the AI keys you saved
   can't be unlocked.
4. Restore the full copy into the new volume: the steps under
   [Restore, from a full copy of the volume](backups.md#restore).
5. `docker compose up -d`, then `./doctor.sh`.
6. Sign in on the new address. If you use Glassy from other devices, add the new address to
   `CORS_ORIGINS` ([Use Glassy from other devices](reach-it-from-other-devices.md)).
7. Keep the old machine running until you have checked your notes on the new one, then remove it
   (below).

## Remove Glassy from a machine

**Stop it, keeping your notes** (you can start it again later):

```bash
docker compose down
```

This removes the container and keeps the volume that holds your notes.

**Remove it and erase your notes.** Only after you have a copy you have checked:

```bash
docker compose down -v
```

`-v` deletes the volume `glassy-selfhost_glassy-data`. There is no undo.

Then, if you want the rest gone:

- delete the Glassy folder (it holds `.env`, which has your pairing token and two keys);
- `docker image rm` the Glassy image, if you no longer need it.

## What stays after you remove it

- **Your Glassy account** (the one you signed up with at glassy.fyi) stays, and so does anything
  you saved in the cloud.
- **Your pairing token** lives in `.env`. If the machine or its `.env` is going to someone else, delete `.env` first.
- **Assistants' keys** were made in this Glassy and go with it. If an assistant also saved the
  address or key elsewhere, remove it there.
- **A second Glassy you synced with** keeps its copy. [Cloud Sync](cloud-sync.md#what-cloud-sync-is-not)
  is not a backup, and removing one side does not erase the other.
