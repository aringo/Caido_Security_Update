# Caido 0.60.0: cross-origin WebSocket project modification

**[Open the public proof of concept](https://aringo.github.io/Caido_Security_Update/)** · [View the page source](docs/index.html)

## What happened

Caido 0.60.0 accepted GraphQL queries and mutations over a WebSocket opened by an unrelated website. On the tested Linux setup, guest-token creation was available by default. The public page minted its own guest token, selected an existing local project, added an empty Environment entry, and read the entry back. No new browser profile or manual guest sign-in was needed. The entry also appeared in Caido's Environment view.

This demonstrates a website making an unauthorized change to local project data when the affected API is reachable from the browser. The demonstration makes only an empty Environment entry. It does not establish that every Caido installation has guest login enabled, or that the page can access host files. Caido 0.60.1 rejected the cross-origin WebSocket in our comparison test.

### Screenshots

![The public PoC reporting an Environment entry created and read back](docs/images/poc-success.png)

*The PoC result on Linux. The project name is redacted. The screenshot shows an earlier page version that called the selected project a “guest project”; that label came from the PoC, not from a check of the user's account type.*

![The patchnow entries in Caido's Environment view](docs/images/environment-entries.png)

*The resulting entries in Caido.*

## Evidence and scope

| Check | 0.60.0 | 0.60.1 |
| --- | --- | --- |
| WebSocket handshake with an unrelated `Origin` | Accepted | Rejected with HTTP 400 |
| GraphQL query over a same-origin WebSocket | Executed | Rejected: `Only subscriptions are supported on this transport.` |

The 0.60.1 binary adds a `proxy-api/src/helpers/cors.rs` path. Its async-graphql fork includes [a change that rejects queries and mutations on subscription-only WebSockets](https://github.com/caido/dependency-async-graphql/commit/870e988f). Caido's application source is not public, so the binary comparison and live tests establish the behavior rather than its exact internal implementation. [Caido's 0.60.1 release note](https://github.com/caido/caido/releases/tag/v0.60.1) does not describe the issue or confirm its full impact.

On one Mac setup, guest-token creation was unavailable until a separate profile was run as guest. On the Linux setup, it was available without that step. This difference matters: the PoC explicitly calls `loginAsGuest`, even when nobody has manually signed in as a guest. The site was tested in Caido's preconfigured browser. A separate Chrome test with Caido's proxy settings connected while Chrome's loopback permission read `prompt`; ordinary Chrome without that proxy denied the public page's localhost request.

On a disposable 0.60.0 guest setup, the API also installed and enabled a benign backend plugin from a URL. [Caido's security policy](https://github.com/caido/caido/blob/main/SECURITY.md) says installed plugins can access the host user's files, network, and processes. This shows why permission to install plugins would raise the impact substantially. A guest-token attempt to install the same no-op package on the user's active setup returned `PERMISSION_DENIED`; none of their plugins was removed or changed. We did not demonstrate plugin installation on that active setup or establish that plugin installation was part of the issue fixed in 0.60.1.

## Run the PoC

The [public page](https://aringo.github.io/Caido_Security_Update/) is static. It starts no backend and makes no change until you click the button. It asks the local API for a guest token and keeps the token in browser memory; the page server does not receive the token or project data.

1. Start Caido 0.60.0, open an existing project, and open Caido's preconfigured browser. If guest login is unavailable in your setup, create a separate profile and run it as guest.
2. Open the [PoC page](https://aringo.github.io/Caido_Security_Update/) in that browser.
3. Set **Local API port** to the port used by Caido's local GraphQL API, then click **Add patchnow environment**. The default is `8080`; check Caido's browser/proxy settings if needed. On an affected setup, the page should report success. Check **Environment** in Caido for `patchnow`.
4. Update Caido to 0.60.1, reopen Caido's browser, and repeat the test. The cross-origin WebSocket should fail and no new Environment entry should appear.

Each successful click uses `patchnow`, `patchnow-2`, and so on, so the result stays visible without creating another project.
