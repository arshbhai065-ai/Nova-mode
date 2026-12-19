# Brevo Mobile RP

The sanitized source and compiled game mode are in [`Brevo Mobile RP/`](./Brevo%20Mobile%20RP/).

Before running the server:

- Copy `scriptfiles/mysql.ini.example` to `scriptfiles/mysql.ini` and set your private database connection details.
- Set a private RCON password in each server configuration file.

The release intentionally excludes the live database dump, logs, bans, and compiled server/plugin binaries. The supplied anti-cheat and custom interior-remap components were incomplete, so they are not included in the compiled mode; command aliases were also omitted.