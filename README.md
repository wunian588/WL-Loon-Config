# WL Loon Remote Resources

This public repository hosts only non-sensitive Loon remote resources.

## Published resource

- URL Rewrite plugin: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx

To enable it, add the following line under the main configuration's [Plugin] section:

```ini
https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx,tag=WL URL Rewrite,enabled=true
```

After adding the plugin, remove the two matching t.co and t.me entries from the local [URL Rewrite] section to avoid duplicate handling. This migration does not require changing [Remote Proxy], [Remote Filter], or [Proxy Group].

## Rules and precedence

The existing main configuration contains custom local rules and separately subscribed [Remote Rule] resources. Loon gives local rules higher priority than plugin and subscribed rules. For that reason, custom local rules are not automatically moved into a remote rule resource: doing so without a deliberate migration could change rule precedence and routing behavior.

## Security

- Never commit node subscription URLs, tokens, passwords, certificates, private keys, or account-specific configuration.
- Do not upload a complete Loon main configuration file.
- Keep node subscriptions and proxy groups in the local Loon configuration.
