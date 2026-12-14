# emacs-dsh-host-bridge

A DSH Host bundle that lets agent-dash discover and authenticate to an already running local DSH Desktop Host. With the default `auto` connection mode, agent-dash uses the bridge when its file is present; otherwise, it starts a separate `dsh web` Host. Install and update the Host bundle and agent-dash independently.

agent-dash: https://github.com/wowhxj/agent-dash

## Install

1. On macOS, ensure the DSH home directory is private: `chmod 700 "${DSH_HOME:-$HOME/.dsh}"`. The bridge writes a bearer launch URL there with `0600` file permissions. On Windows, the URL is protected with DPAPI for the current user.
2. In **DSH Desktop → Plugins → Install**, enter `github:wowhxj/emacs-dsh-host-bridge` and enable the bundle. Restart the App and Host if the plugin manager requests it. Desktop owns its profile; install through its Plugins page.
3. For an independent `dsh web` Host, run `dsh plugin --profile web add github:wowhxj/emacs-dsh-host-bridge`, then restart that Host.
4. agent-dash's default `auto` mode discovers the bridge file without extra configuration. To require the bridge instead of starting a separate Host, set `(setq agent-dash-dsh-connection 'desktop)` in Emacs.
5. Check that `~/.dsh/emacs-dsh-bridge.json` exists on macOS, or `%USERPROFILE%\.dsh\emacs-dsh-bridge.json` on Windows. Never print or share this file: it contains an authentication credential.

agent-dash reads this file automatically, without an extra username or password prompt. The Host must remain running while Emacs connects. A custom `DSH_HOME` must point to the same directory for the Host and Emacs.

## Development

Run `node --test tests.mjs`. The POSIX permission checks and Windows DPAPI behavior should be tested on their respective platforms.
