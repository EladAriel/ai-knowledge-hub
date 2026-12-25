# DEVX-115: Self-hosted Agent Proxy for Claude Code (beta)

## Summary

Self-hosted Claude Code sessions can call your internal APIs through a Linux proxy in your network. The proxy checks each request with Anthropic and adds your credentials only to allowed requests, so the session never holds those credentials. Some session data still reaches Anthropic, including details that can contain cookies or API keys. Without network rules that limit runners to the proxy, sessions can connect to other hosts directly. Only if your team runs Claude Code on self-hosted runners. It is in beta for eligible Team and Enterprise organizations and needs Claude Tag set up.

## Details

Reported Dec 19; Claude changelog entry from Dec 18.

## Sources

- [Self-hosted Agent Proxy](https://claude.com/changelog/proxy-for-self-hosted-claude-code)
