# WL Loon Config Repository

This repository hosts remotely managed Loon rules and plugins. Sensitive node subscription URLs and MITM certificate/private-key credentials must remain in the local Loon configuration and must never be committed here.

## Remote custom rules

- `WL-CustomRules.list` contains the custom routing rules extracted from the user's local configuration. It excludes the local `FINAL` fallback.
- Raw URL: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-CustomRules.list

Add this entry under the local `[Remote Rule]` section:

```ini
https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-CustomRules.list, policy=选择, tag=WL-CustomRules, enabled=true
```

Keep the local `[Rule]` section's `FINAL,🌐 兜底策略` line. Keep the existing local strategy groups and the single active node subscription.

## Remote URL rewrite and MITM hostnames

- Plugin: `Plugins/WL-Remote-URLRewrite.lpx`
- Raw URL: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/Plugins/WL-Remote-URLRewrite.lpx

Add the raw URL as an enabled entry under the local `[Plugin]` section. After confirming the plugin is enabled, remove the two matching local rewrite lines and the local `hostname = ...` line from `[MITM]` to avoid duplicate management. Keep `ca-p12` and `ca-passphrase` local.

## Security

Never upload a complete main configuration, node subscription URLs or tokens, passwords, certificates, private keys, or MITM passphrases. The repository is public, so every committed file must be safe for public access.
