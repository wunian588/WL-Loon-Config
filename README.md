# WL Loon Remote Resources

This repository is public and must contain only non-sensitive resources.

## Remote resources

- Custom routing rules: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-CustomRules.list
- URL Rewrite plugin: https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx

## One-time local configuration

Keep these sections in the local main configuration:
- [Remote Proxy] (node subscription URLs and credentials)
- [Remote Filter] (filters that depend on the local subscription name)
- [Proxy Group] (policy groups referenced by routing rules)
- [MITM] (local certificate settings and hostname list)
- [General] (current local network and DNS behavior)

Keep the existing [Remote Rule] subscriptions and add this entry to that section:

https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-CustomRules.list,policy=DIRECT,tag=WL-CustomRules,enabled=true

IMPORTANT: This is a custom rule file whose rules carry their own policy names. Do not add a policy= override to the subscription line, because that would override the individual rule policies. Confirm the local [Proxy Group] contains every referenced policy name before enabling.

Add this line under the local [Plugin] section:

https://raw.githubusercontent.com/wunian588/WL-Loon-Config/main/WL-URLRewrite.lpx,tag=WL-URLRewrite,enabled=true

After the remote plugin is enabled, remove the two matching t.co and t.me rules from the local [URL Rewrite] section to avoid duplicate handling.

## Update workflow

1. Make rule or rewrite changes in ChatGPT.
2. Validate the changes against the local policy-group names and Loon syntax.
3. Commit the updated .list or .lpx file here.
4. In Loon, update subscriptions/plugins. No full main-configuration replacement is required.

## Security

- Never commit node subscription URLs, tokens, passwords, certificates, private keys, or account-specific configuration.
- Never upload the full .lcf main configuration.
- Keep node subscriptions, proxy groups, filters, General and MITM local.
