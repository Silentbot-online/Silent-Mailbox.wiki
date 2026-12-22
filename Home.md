# Silent MailBox Documentation

**Official website:** [mail.silentbot.online](https://mail.silentbot.online/) · [Agent guide](https://mail.silentbot.online/agents/) · [GitHub Actions](https://github.com/Silentbot-online/Silent-Mailbox/actions)

Silent MailBox is a personal mail-client project. The public website provides product information, provider guidance and a read-only agent service. It is not a released inbox or mail-sending service.

## Source and release status
- Public discovery v1.1.1 source: [public-site](https://github.com/Silentbot-online/Silent-Mailbox/tree/main/public-site), merged through [PR #2](https://github.com/Silentbot-online/Silent-Mailbox/pull/2); [CI passed](https://github.com/Silentbot-online/Silent-Mailbox/actions/runs/51118709712).
- Static mailbox demo repair: [PR #1](https://github.com/Silentbot-online/Silent-Mailbox/pull/1); [Node 22/24 CI passed](https://github.com/Silentbot-online/Silent-Mailbox/actions/runs/51116565681). The demo uses fictional data and does not send real email.
- Repository CI is not a live deployment. Authenticated mailbox, provider OAuth, SMTP and database recovery must be verified separately.

## Public agent service
The [MCP endpoint](https://mail.silentbot.online/mcp/) exposes read-only public-information tools: site_info, list_public_pages and connection_help. They do not access private inboxes, account data or credentials. See [LLMs guidance](https://mail.silentbot.online/llms.txt) and [sitemap](https://mail.silentbot.online/sitemap.xml).

## Developer resources
- [Public-site source and setup](https://github.com/Silentbot-online/Silent-Mailbox/tree/main/public-site)
- [Security policy](https://github.com/Silentbot-online/Silent-Mailbox/blob/main/SECURITY.md)
- [Pull requests](https://github.com/Silentbot-online/Silent-Mailbox/pulls)

For real mailbox use, the roadmap requires consented provider integrations, authenticated signup/login, account isolation, verified mail delivery and tested backup/restore. No credentials or private customer data belong in GitHub or the Wiki.