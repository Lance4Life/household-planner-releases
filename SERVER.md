# Household Planner on your own server

Run the planner on something that is always on, and everyone who runs your household can use it from their own phone or computer. Each person signs in, sees the others' changes as they happen, and has their name on what they change. Your numbers stay on your server. There is no cloud service and no subscription.

You don't need any of this to use the planner alone. The desktop app works by itself, on one computer, with no accounts.

## What you need

- A computer that stays on: a NAS, a small home server, or a Linux machine.
- A way for your devices to reach it over an encrypted connection. This guide uses [Tailscale](https://tailscale.com/), a private network between your own devices. Any HTTPS reverse proxy you already run works too.

The planner refuses to run on a plain `http://` address in your home network, because passwords and numbers would cross it readable.

**Never use Tailscale Funnel for it.** Funnel puts a site on the public internet. The planner turns such visitors away.

## On Unraid

For Unraid 7, which can put a single container on your Tailscale network.

**1. Prepare Tailscale** (once, in its [admin console](https://login.tailscale.com/admin/dns), under DNS):
- Turn on **MagicDNS** and **HTTPS Certificates**.
- Note your tailnet's name. It looks like `tail1234.ts.net` or `two-words.ts.net`.
- Tailscale and Unraid both warn that the machine's name appears in a public list of certificates. `planner` gives nothing away; your family name would.

**2. Add the container.**
- Put [the template](unraid-template.xml) on your flash drive as `config/plugins/dockerMan/templates-user/my-household-planner.xml`.
- In Unraid, open **Docker → Add Container** and choose **household-planner** under Template.
- Set **Address** to what you'll open: `https://planner.` and your tailnet's name.
- Look at the three folders. **Data** belongs on your cache pool if you have one. **Daily copies** belongs on a share that uses other disks.
- Leave **Use Tailscale** on, with **Serve** (not Funnel).
- Apply.

Without the template, add the same things by hand: the repository `ghcr.io/lance4life/household-planner:latest`; paths for `/data`, `/backups` and `/state`; variables `PLANNER_URL`, `PLANNER_BACKUP_DIR` = `/backups`, `PUID` = `99`, `PGID` = `100`; Tailscale on, Serve, port `4870`, state directory `/state`. Don't map a port: the planner is reached through Tailscale only.

**3. Let it onto your network.** Open the container's log. The first time, Tailscale prints a link: open it and approve the machine.

**4. Make your account.** The log also shows a setup code. Open your address, enter the code, and choose a name and password.

Updates: Unraid shows them like any other container's. The planner keeps a copy of your data before a new version first touches it. Pages that are open reload themselves.

## With Docker on another machine

Save [compose.yml](compose.yml), set `PLANNER_URL` in it, then:

```sh
docker compose up -d
docker compose logs planner     # shows the setup code
sudo tailscale serve --bg 4870  # gives it its https address
```

The port is published on the machine itself only (`127.0.0.1`), so nothing but Tailscale on that machine reaches it.

## On Linux without Docker

Needs Node 22.12 or newer. Unpack `household-planner_<version>_server.tar.gz` from the [releases](https://github.com/Lance4Life/household-planner-releases/releases) and run it as an ordinary user:

```sh
node dist/server/main.js --household-server \
  --data-dir /srv/planner/data \
  --backup-dir /mnt/other-disk/planner \
  --url https://planner.your-tailnet.ts.net
```

[household-planner.service](household-planner.service) starts it with the machine. Then `sudo tailscale serve --bg 4870`.

A desktop computer can do this too. It has to stay awake whenever anyone wants the planner.

## Bring in what you already have

1. In the desktop app: **Backup → Download backup file**.
2. On the server's page: sign in, then **Restore from a backup** and choose that file.
3. In the desktop app: **Sharing → Connect this app to your server**, and sign in with your account there.

From then on the desktop app opens your household on the server, already signed in. It also keeps a copy of everything on that computer, looking every hour while it's open. The numbers it had before stay on the computer, out of the way.

On another computer with the app, choose **Connect to our household's server** on its first page. Any browser works too, without the app.

## Invite the other person

**Sharing → Invite someone** makes a link that works once, for three days. Send it privately. Their device needs Tailscale too, on your tailnet (Tailscale admin console → Users → Invite) or with the planner's machine shared to them.

On a phone, open the address and use **Add to Home Screen**. It then opens like an app.

## What happens when you both edit

- What one of you saves shows on the other's screen a moment later.
- Different things changed at the same time are all kept, down to different fields of the same bill.
- When you both change the very same figure, the one saved first stays. The other person is told, and can put theirs back with one click.
- With no connection, what you typed waits in the open page and is saved when the server answers. Keep the page open until it says **Saved**.

## Backups

| | How often | Where |
|---|---|---|
| Earlier versions of your numbers and transactions | Before anything is replaced, and at most every 15 minutes while you edit | the data folder, under `backups` |
| A whole copy, read back and checked | Once a day, when something changed | the second folder |

Everything from the last two days is kept, then one a day for two months, then one a month for three years. **Backup → Copies on the server** shows when the last whole copy was made, warns when one is overdue, and restores any of them.

Keep a copy outside your home as well: include both folders in whatever you already use for that, or download a backup file now and then.

**If the server is lost:** a connected desktop app says it can't be reached and offers the newest copy on that computer, so you can carry on there at once. To set the server up again, install it on any machine, make your accounts, and restore the newest `planner-copy-….json.gz` under **Restore from a backup**.

## Forgotten passwords and lost devices

- **A lost phone:** sign in elsewhere, **Sharing → Your devices**, and sign it out. Remove it from your tailnet too.
- **A forgotten password:** the other person makes a reset under **Sharing**.
- **Nobody can sign in:** set `PLANNER_RECOVER` to `1` (or start with `--recover`) and restart. The log shows a one-time code. Open your address followed by `/#/join`, enter it, and use your existing name with a new password. Then set it back to `0`.

## What protects your numbers

- Only devices on your Tailscale network can reach the server, over an encrypted connection, and then only people with an account can sign in.
- Passwords need 15 characters and are stored only as scrypt hashes. Wrong guesses have to wait longer and longer.
- A sign-in lasts 30 days without use, and 180 days at most.
- The server records who changed what. A page can't claim to be someone else.
- **What it doesn't do:** the files on the server aren't encrypted by the planner, so whoever administers the server can read them. Use an encrypted pool or disk. And everyone with an account sees the whole household; there are no private corners.

## Settings

| Option | In a container | Meaning |
|---|---|---|
| `--url` | `PLANNER_URL` | The address people open. Required. |
| `--data-dir` | `/data` | The household's folder. Only one server may use it; a second one refuses to start. |
| `--backup-dir` | `PLANNER_BACKUP_DIR` | The folder for daily copies. |
| `--port` | `PORT` | Default 4870. |
| `--listen` | `PLANNER_LISTEN` | Default `127.0.0.1`; in a container `0.0.0.0`. |
| `--recover` | `PLANNER_RECOVER=1` | Print a one-time code for a new password or account. |
| | `PUID`, `PGID` | Who the files belong to. On Unraid 99 and 100. |

## If something is wrong

- **"This planner is set up to be opened at …"**: the address you typed isn't the one in `PLANNER_URL`. They have to match exactly.
- **"This connection isn't encrypted"**: you reached the port directly, or your proxy doesn't send `X-Forwarded-Proto`. Tailscale Serve does.
- **"Another household server is already using this folder"**: stop the other one first. After a crash, wait a few seconds and it starts by itself.
- **"… is inside the container"**: the folder isn't mapped to your server's disk, so an update would delete it.
