---
name: glassy-troubleshoot
description: Find and fix a Glassy Self-Host that isn't working. Use when someone says Glassy won't start, can't sign in, can't be reached, search or an agent connection is failing, or notes seem missing.
---

# Fix a Glassy that isn't working

Full tables, with every message and its fix: `agents/TROUBLESHOOT.md` in the glassy-selfhost
repository (https://github.com/0Reliance/glassy-selfhost). This is the short form.

**Done when:** `./doctor.sh` shows no "problem" line and you have told the person about any
"attention" line that needs them.

## Do this

1. **Look, changing nothing:** `./doctor.sh --json` in the Glassy folder. Each finding has a
   `level` (`ok`, `attention`, `problem`), a `message` and a `fix`. Start with the first `problem`.
2. **Read more if needed, still changing nothing:** `docker compose ps`,
   `docker compose logs --tail 60 glassy`, `curl -s http://localhost:3000/api/health`.
3. **Match what they described** to the table in `agents/TROUBLESHOOT.md`: starting and reaching
   Glassy, signing in, agents, search and AI, data.
4. **Fix what is safe** (below), then run `./doctor.sh` again to confirm.
5. **Tell the person, in four lines:** what was wrong; what you did; what you checked afterwards;
   what needs them. If you could not find the cause, say so and give the `doctor.sh` output and
   the last log lines with secrets removed.

## Safe without asking

Reading logs, `docker compose restart glassy`, `docker compose up -d`, and
`docker compose pull` for the version already in `.env`.

## Ask first, saying in one sentence what it does

- `docker compose down -v` or removing a volume (erases every note and setting)
- restoring a backup over the current data
- changing `JWT_SECRET` or `API_KEY_ENCRYPTION_KEY`
- resetting a password
- setting `GLASSY_TAG` to an older version

## Know this

- "Glassy couldn't confirm your account" is not a failed install. Glassy works; check the email
  and pairing token with the person.
- A two-step code that is refused though it is right usually means the machine's clock is off,
  not that the person must re-enrol.
- Notes missing after a reinstall usually mean a new folder with a new volume, or a volume that
  was erased. Ask about backups before anything else.
- Never show the password, the token, a key or `.env`.
