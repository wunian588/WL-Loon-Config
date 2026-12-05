# WL Loon Config Repository

This repository hosts optional remote-managed Loon modules. It does not publish a replacement main configuration.

## Remote plugin

- `Plugins/WL-Remote-URLRewrite.lpx`: redirects `t.co` and `t.me` links to Turrit.
- Raw URL: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/Plugins/WL-Remote-URLRewrite.lpx

To enable it, add the raw URL as an enabled entry under the local `[Plugin]` section. Remove the two matching local rewrite entries for `t.co` and `t.me` from `[URL Rewrite]` to avoid keeping duplicate copies. Keep node subscriptions, policy groups, and MITM certificate settings local.

Never upload a complete main configuration or any node subscription URLs, tokens, passwords, certificates, or private keys.
