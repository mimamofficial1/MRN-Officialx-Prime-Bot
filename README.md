<p align="center"><b>🚩 जय श्री राम 🚩</b></p>
<h1 align="center">💝 MRN Officialx Prime Bot 💝</h1>
<p align="center">Telegram auto filter and file indexing bot · Python 3.12 · Kurigram · MongoDB</p>

<p align="center">
  <a href="https://t.me/Mrn_Officialx">📢 Updates</a> ·
  <a href="https://t.me/+T5B4zp8-Wjg5MTU9">♻️ Movie Search Group</a> ·
  <a href="https://t.me/+lTO1v9u3v4FhODNl">🥀 Support</a> ·
  <a href="https://t.me/mimam_officialx">📨 Owner</a>
</p>

> [!WARNING]
> `info.py` contains private API keys. Keep this repository **private**. If it was ever public, change the keys.

## 📌 Features

- Auto filter search in groups and PM, with spell check and language, quality and season filters
- Automatic indexing from file channels, plus manual indexing
- Force subscribe, including join-request channels
- 2-step shortener verification: a new verification every 12 hours, alternating between the two shorteners
- Premium plans (UPI, QR, Telegram Stars), redeem codes and referrals
- Premium (animated) emoji in bot messages
- Stream and download links, movie update posts, broadcast and group settings

## ⚙️ Configuration

Defaults live in `info.py`. An environment variable with the same name **overrides** the value in `info.py`.

| What | Where |
| :--- | :--- |
| `BOT_TOKEN`, `DATABASE_URI` | Hosting environment variables (**required, no default**) |
| API ID and hash, admins, channels, links | `info.py` |
| Shortener and TMDB keys | `info.py` |
| Images, UPI ID, QR code, Stars plans | `info.py` |
| Messages, captions, premium offer text | `Script.py` |

`DATABASE_URI` format (replace the password, without `< >`):

```
mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/
```

In MongoDB Atlas, allow your hosting IP under **Network Access**. `.env.example` is a template; `bot.py` does not read a `.env` file by itself.

## 🚀 Deployment

### Docker
```bash
cp .env.example .env      # fill BOT_TOKEN and DATABASE_URI
docker build -t mrn-prime-bot .
docker run --env-file .env -p 8080:8080 mrn-prime-bot
```

### Koyeb / Render
1. Push the code to a **private** GitHub repository.
2. Create a Web Service using the `Dockerfile`.
3. Add `BOT_TOKEN` and `DATABASE_URI`. Set `FQDN` to your app domain (without `https://`).
4. Expose port `8080` and deploy.

### Local / VPS
```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export BOT_TOKEN="your_bot_token"
export DATABASE_URI="your_mongodb_uri"
python3 bot.py
```

## ✅ After the first start

1. Make the bot an **admin** in the file, log, force subscribe and update channels, and in your groups.
2. Send `/start`, post a file in a file channel, then search for it.
3. For premium emoji, the bot owner account (in BotFather) needs Telegram Premium. Forward a post containing your premium emoji to the bot from an admin account, then check `/emoji`.

## 🎮 Commands

### Users
| Command | Use |
| :--- | :--- |
| `/start` | Open the main menu |
| `/plan`, `/myplan` | See plans or your active plan |
| `/redeem <code>` | Redeem a premium code |
| `/id`, `/info` | Get IDs and user info |

### Group admins
| Command | Use |
| :--- | :--- |
| `/settings`, `/details` | Change or view group settings |
| `/set_shortner`, `/set_shortner_2` | Set 1st and 2nd shortener |
| `/set_tutorial`, `/set_tutorial_2` | Set verification tutorial links |
| `/set_time <seconds>` | Verification gap (default `43200` = 12 hours) |
| `/set_log_channel` | Set verification log channel |
| `/set_fsub`, `/remove_fsub` | Manage group force subscribe |

### Bot admins
| Command | Use |
| :--- | :--- |
| `/stats`, `/users`, `/chats` | Statistics and lists |
| `/broadcast`, `/grp_broadcast` | Broadcast messages |
| `/ban`, `/unban` | Manage users |
| `/add_premium`, `/remove_premium`, `/premium_users` | Manage premium |
| `/maintenance`, `/restart`, `/logs` | Bot control |
| `/delete`, `/deleteall` | Delete indexed files (`/deleteall` removes everything) |
| `/emoji`, `/emojion`, `/emojioff`, `/emojibtn on\|off` | Premium emoji status and switches |
| `/setemoji`, `/delemoji`, `/emojipack` | Manage premium emoji |

## 📜 License and credits

Licensed under the [GNU AGPL v3](LICENSE). Based on [DreamXBotz Auto Filter Bot](https://github.com/DreamXBotz/Auto_Filter_Bot).

Thanks to the original project's contributors: [Anonymous](https://t.me/BeingXAnonymous), [Zishan](https://t.me/IM_JISSHU), [Bharath](https://t.me/Bharath_boy), the [DreamXBotz](https://t.me/dreamxbotz) community and its [support group](https://t.me/Deendayal_Support_Group).
