# Local Development and Testing

Public discovery source (v1.1.1) is in [public-site/](https://github.com/Silentbot-online/Silent-Mailbox/tree/main/public-site) on main. Requirements: PHP 8.1+, Python 3.8+, Node.js 22+. Use fictional test data only.

```sh
cd public-site
python3 tests/check_manifest.py
python3 tests/test_public_content.py
npm ci --ignore-scripts
npm test
php -S 127.0.0.1:8765 -t public_html tests/router.php
```

In a second terminal run `python3 tests/test_mcp.py http://127.0.0.1:8765`. Stop the loopback server when finished. PHP syntax, public manifest, HTTP and simulated browser tests passed. [GitHub CI results](https://github.com/Silentbot-online/Silent-Mailbox/actions/runs/51118709712). The development router is not production software.

The [static demo repair PR #1](https://github.com/Silentbot-online/Silent-Mailbox/pull/1) was tested with Node.js 22 and 24, using npm ci --ignore-scripts, npm run build, npm test, npm start. Demo changes are separate from real mail integration.