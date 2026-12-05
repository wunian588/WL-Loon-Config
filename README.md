# WL Loon Remote Resources

This public repository contains only non-sensitive resources.

## Published resources

- URL Rewrite plugin: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx
- Custom rule reference copy: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-CustomRules.list

## Installation

Add the URL Rewrite plugin under the local [Plugin] section:

https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx,tag=WL-URLRewrite,enabled=true

The plugin handles the two t.co and t.me rewrite rules. Remove those same two entries from the local [URL Rewrite] section only after the plugin is installed and verified.

The custom rule file is currently published as a reference copy only. Do not subscribe it yet: the current main configuration has several ordered remote rule sets and a local final rule, so moving custom rules remotely requires a deliberate full rule-order redesign. Keep the original [Rule] and [Remote Rule] sections local for now to preserve routing precedence.

## Keep local

- [Remote Proxy]: subscription URLs and credentials
- [Remote Filter]: filters bound to local subscriptions
- [Proxy Group]: policy names referenced by rules
- [Rule] and [Remote Rule]: current precedence and final fallback
- [MITM]: certificate settings and hostname list
- [General]: DNS and network behavior

Never commit node subscription URLs, tokens, passwords, certificates, private keys, or the full main configuration.
