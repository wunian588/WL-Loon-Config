# WL Loon Config Repository

This repository hosts remote-managed Loon modules. It does not publish a replacement main configuration.

## Remote core plugin

- `Plugins/WL-Remote-URLRewrite.lpx` manages the Turrit redirects for `t.co` and `t.me`, plus the MITM hostname list.
- Raw URL: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/Plugins/WL-Remote-URLRewrite.lpx

Add the raw URL as an enabled entry under the local `[Plugin]` section. After confirming the plugin is enabled, remove the matching two local rewrite lines and the local `hostname = ...` line from `[MITM]` to avoid duplicate management. Keep `ca-p12` and `ca-passphrase` local. Keep the node subscription and required policy groups local; the main configuration still needs those references.

Never upload a complete main configuration or any node subscription URLs, tokens, passwords, certificates, or private keys.
