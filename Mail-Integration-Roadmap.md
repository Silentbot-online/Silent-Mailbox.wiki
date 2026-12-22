# Mail Integration Roadmap

The current public documentation and static demo are not a functioning mailbox backend. Real release acceptance requires:

- Verified production source, database schema and tested backup/restore.
- Account signup, verification, login, recovery and per-mailbox access controls.
- Provider-approved authorization for Gmail, Outlook, Yahoo, AOL and eligible webmail, using authorized IMAP for receiving and SMTP for sending where applicable.
- Separately validated own-domain mailbox provisioning and mail routing.
- Encrypted credentials, tenant isolation, rate limits, abuse prevention, audit and consent.
- Real delivery and recovery tests using approved staging accounts.

Never put passwords, tokens, session cookies or private mail in GitHub, Wiki or client-side code. Only claim features that passed actual integration testing.