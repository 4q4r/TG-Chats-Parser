<div align="center">

# 📡 TG-Chats-Parser

**A 100-line Pyrogram script that walks every dialog on a Telegram account and writes supergroups, groups, channels, bots, and private chats to five plain-text files.**

![Python](https://img.shields.io/badge/Python-3.7%E2%80%933.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pyrogram](https://img.shields.io/badge/Pyrogram-2.x-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-GPL%20v3-2C6E49?style=for-the-badge)
![Output](https://img.shields.io/badge/Output-5%20TXT%20files-555555?style=for-the-badge)
![Interface](https://img.shields.io/badge/Interface-single%20script-6E6E6E?style=for-the-badge)

[Usage](#-usage) · [How it works](#-how-it-works) · [Project Structure](#-project-structure) · [Limitations](#-limitations-and-notes) · [License](#-license)

</div>

## 📑 Table of Contents

- [✨ Features](#-features)
- [🔍 How it works](#-how-it-works)
- [📂 Project Structure](#-project-structure)
- [⚙️ Requirements and Installation](#-requirements-and-installation)
- [🚀 Usage](#-usage)
- [📄 Output Format](#-output-format)
- [⚠️ Limitations and Notes](#-limitations-and-notes)
- [📜 License](#-license)

## ✨ Features

| Capability | What the script actually does |
| :-- | :-- |
| **Dialog inventory** | Calls `app.get_dialogs()` once and iterates every dialog of the logged-in account. |
| **Type split** | Routes each dialog by `dialog.chat.type` into five buckets: `SUPERGROUP`, `GROUP`, `CHANNEL`, `BOT`, `PRIVATE`. |
| **Text export** | Writes `supergroups.txt`, `groups.txt`, `channels.txt`, `bots.txt`, and `users.txt` to the current working directory, UTF-8 encoded. |
| **Console preview** | Prints every collected entry while the files are being written. |
| **Credential cache** | On the first run, asks for `api_id` and `api_hash` and stores them in a local DBM file (`api.dbm`) so later runs do not prompt again. |
| **Session reuse** | Uses the Pyrogram session name `my_account`; after the first interactive Telegram login, the saved session is reused. |

> **Scope:** this is a dialog **list** exporter, not a message scraper. It reads no message history, no members, no media, and no fields beyond chat title, first/last name, and username.

## 🔍 How it works

```mermaid
flowchart TD
    A["First run: input() &#40;api_id, api_hash&#41;"] --> B["api.dbm<br/>credential cache"]
    B --> C["Pyrogram Client<br/>session name: my_account"]
    C --> D["app.get_dialogs&#40;&#41;<br/>one pass over the account"]
    D --> E{"dialog.chat.type"}
    E -->|SUPERGROUP| F1["supergroups.txt"]
    E -->|GROUP| F2["groups.txt"]
    E -->|CHANNEL| F3["channels.txt"]
    E -->|BOT| F4["bots.txt"]
    E -->|PRIVATE| F5["users.txt"]
```

1. `dbm_base()` opens `api.dbm` in the current directory. If the `api_id` key is missing, it prompts for `api_id` and `api_hash` and saves both.
2. `Client("my_account", api_id, api_hash)` starts Pyrogram. On the very first run, Telegram asks for the phone number, the login code, and the 2FA password if one is set.
3. `app.get_dialogs()` yields every dialog of the account.
4. Each dialog is classified by its `ChatType` and appended to the matching list as a `name:username` string.
5. Five `.txt` files are opened with `"w"` mode in the current working directory, so every run **replaces** the previous export.

## 📂 Project Structure

```text
TG-Chats-Parser/
├── LICENSE    # GNU General Public License v3.0
├── README.md  # this file
└── main.py    # the whole tool: credential cache, dialog walk, five text exports
```

## ⚙️ Requirements and Installation

| Requirement | Why it is needed |
| :-- | :-- |
| **Python 3.7–3.11** | The range Pyrogram 2.x targets. The script itself uses only the standard library plus the packages below. |
| **Telegram API credentials** | An `api_id` and `api_hash` from [my.telegram.org](https://my.telegram.org) → *API development tools*. A user account, not a bot token. |
| **`pyrogram`** | The MTProto client used for login and `get_dialogs()`. |
| **`tgcrypto`** | Imported directly by `main.py`; Pyrogram's fast AES backend. |
| **`colorama`** | Imported directly by `main.py` for terminal colors. |
| **`dbm`** | Standard-library module used for the `api.dbm` credential store — no installation needed. |

The repository has no `requirements.txt` or `pyproject.toml`; install the three packages manually:

```bash
git clone https://github.com/4q4r/TG-Chats-Parser.git
cd TG-Chats-Parser
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pyrogram tgcrypto colorama
```

## 🚀 Usage

Run the script:

```bash
python3 main.py
```

**First run.** The script prompts in Russian for the API credentials, then Pyrogram performs the Telegram login:

```text
Введите api_id:<your api_id>
Введите api_hash:<your api_hash>
```

After that Pyrogram asks for the phone number, the code Telegram sends you, and the 2FA password if the account has one. The credentials are stored in `api.dbm`, the authorized session in `my_account.session` (both in the current directory).

**Later runs.** No prompts: the script reads `api.dbm`, reuses the session, and rewrites the five export files.

Because every path is relative to the working directory, run the script from a dedicated folder if you do not want the credential/session files and the export next to the source:

```bash
mkdir -p ~/tg-export && cd ~/tg-export
python3 /path/to/TG-Chats-Parser/main.py
```

There are **no command-line flags** and no configuration file beyond `api.dbm`; output names and paths are hard-coded in `main.py`.

## 📄 Output Format

| File | Source dialogs | Line format |
| :-- | :-- | :-- |
| `supergroups.txt` | `ChatType.SUPERGROUP` | `title:username` |
| `groups.txt` | `ChatType.GROUP` | `title:username` |
| `channels.txt` | `ChatType.CHANNEL` | `title:username` |
| `bots.txt` | `ChatType.BOT` | `First Last:@username`, `name:@username` |
| `users.txt` | `ChatType.PRIVATE` | `First Last:@username`, `name:@username`, `name:None` |

Notes on the format:

- A missing username is written as the literal string `None` (the script formats the Pyrogram object directly).
- A dialog with neither a name nor a username is skipped.
- Fields are joined with `:` and never escaped, so a colon inside a chat title is indistinguishable from the separator.
- The console headings are Russian (`Супергруппы:`, `Группы:`, `Каналы:`, `Боты:`, `Юзеры:`); the exported files themselves are plain UTF-8 text.

## ⚠️ Limitations and Notes

| Limitation | Detail |
| :-- | :-- |
| **Dialogs only** | No message history, no participants, no media, no chat IDs. Just the five name/username lists. |
| **Hard-coded everything** | `api.dbm`, session name `my_account`, the five output filenames, and the working directory are fixed in `main.py`. No flags, no config, no output path option. |
| **Credentials at rest** | `api.dbm` stores `api_id` and `api_hash` unencrypted, and `my_account.session` grants full access to the account. Treat both as secrets: never commit, upload, or share them. Revoke the session in Telegram → *Devices* if the folder leaks. |
| **Overwrites output** | The five `.txt` files are opened in `"w"` mode, so each run replaces the previous export. |
| **No FloodWait handling** | `FloodWait` is imported but never caught; on a large account Telegram may throttle `get_dialogs()`, and the run will wait or fail depending on the error. |
| **No error handling** | Network or authorization errors abort the script with a traceback. |
| **Russian console UI** | Prompts and section headings are Russian; there is no localization switch. |
| **No `.gitignore`** | Run inside the clone and `api.dbm`, `my_account.session`, and the five `.txt` files land next to `main.py` — easy to commit by accident. |

## 📜 License

Distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for the full text.
