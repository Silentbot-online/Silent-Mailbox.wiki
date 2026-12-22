# Safe Deployment and Rollback

GitHub CI is not permission to replace an existing production application. Before deployment:

1. Match the exact source commit, hosting target and reviewed release.
2. Preserve existing design, accounts, MailBox backend and database. Make a private backup outside public_html and test isolated restoration.
3. Stage the public-site/public_html files separately; do not expose tests, configuration, private backups or credentials.
4. Verify exact public manifest checksums, HTTPS, links, HTML/Markdown negotiation, discovery metadata, and read-only MCP responses.
5. Use a maintenance window, a validated rollback plan and post-deploy acceptance.

Automatic production deployment is not established by the current GitHub PRs. Private production restore and live source correspondence are separate gates.