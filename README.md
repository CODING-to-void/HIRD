![HIRD — Self-hosted messaging and governance](./hird-header.png)

[Releases](https://github.com/CODING-to-void/HIRD/releases) · [Install](#install) · [Configuration](#configuration) · [Security](#security)

HIRD runs on your organisation’s server. Each branch has its own members, administrators and encrypted chat.

Authority can cross branches. An oversight group can review appointments across the organisation without permission to read messages or remove members.

## Install

Download a HIRD ZIP from [Releases](https://github.com/CODING-to-void/HIRD/releases) and extract it on the machine that will host the organisation. The source package requires internet access for the first build. The offline package includes a Linux x86-64 image.

With Docker and Compose v2.20 or later running, open the folder containing `compose.yaml`.

| System | First installation |
| --- | --- |
| Windows | `install.cmd` |
| Linux or macOS | `sh install.sh` |

Open [127.0.0.1:3000](http://127.0.0.1:3000) on the host. Enter the setup code from the terminal within 30 minutes, name the highest power group and create the owner account.

Before inviting members, configure HTTPS on your server and open HIRD at the address your members will use.

## Configuration

| Location | Controls |
| --- | --- |
| Hierarchy | Create branches, appoint administrators and invite members |
| Authority | Grant permissions to a person or group, set an expiry or revoke access |
| Activity | Review requests, run elections and inspect the activity log |
| Settings | Change the app name, logo, registration policy and voting rules |

The ZIP includes the frontend, backend, SQLite schema and tests. See `docs/CUSTOMISE.md` for the code map and `docs/OPERATIONS.md` for deployment, backups and recovery.

## Security

Chat and announcement bodies are end-to-end encrypted for authorised readers. The server can read membership, voting records and delivery metadata. This release has not undergone an independent security audit.

`v1.0.0` · MIT licence · © 2026 HIRD contributors
