# Cookie Inspector

Paste the Set-Cookie headers a server sent and see how the browser reads them: which attributes count, whether each cookie is stored, whether a given request carries it and why, what JavaScript can see, and the corrected Set-Cookie line.

**Live:** https://thiraphat-ps-dev.github.io/cookie-inspector/

One HTML file. No build step, no dependencies, no network requests. Cookie values are masked by default, also in the copied Markdown.

## What it does

- **Parses every cookie.** Name, value, Domain, Path, Expires and Max-Age resolved to an absolute time (Max-Age wins, lifetimes are capped at 400 days), Secure, HttpOnly, SameSite, Partitioned and Priority, plus every attribute the browser ignores and why.
- **Will the browser store it?** For the response URL and how it was loaded (page load, iframe, subresource, fetch): Domain that does not cover the host or is a public suffix, Secure from http, `__Secure-` and `__Host-` prefix rules, SameSite=None without Secure, Partitioned without Secure, Lax or Strict cookies set from a cross-site iframe or fetch, third-party cookie blocking, and lines that delete instead of store.
- **Will this request send it?** For a request URL, the page that makes it and the request kind (link, form POST, iframe, image, fetch with each credentials mode): host-only versus Domain, path matching, Secure, SameSite with schemeful same-site, Lax by default and the 2-minute "Lax+POST" exception, third-party cookies and CHIPS partitions.
- **What the server and JavaScript see.** The Cookie request header in the order the browser sends it, and `document.cookie` on the page that set them.
- **The fix.** Corrected Set-Cookie lines for what you want: the smallest change that works, a session cookie for this site only, shared with subdomains, sent cross-site, a partitioned embed, readable by JavaScript, or deleted.
- **Input** as raw headers, `curl -i` output, DevTools' copy format or a HAR file.

## How it was checked

The verdicts follow Chromium. A local test server set and read cookies in Microsoft Edge 158 (headless, driven over the DevTools protocol) on `localhost`, `127.0.0.1`, `a.localhost`, `sub.a.localhost`, `b.localhost` and `sub.b.localhost`, over http on two ports and over https with a self-signed certificate. For each case it recorded what was stored and the Cookie header the server received. The tool's own engine gave the same result in all 172 cases with default settings and all 34 cases with third-party cookies blocked.

Things that showed up:

- Chromium treats `http://localhost`, `*.localhost` and `http://127.0.0.1` as secure: Secure, `__Secure-` and `__Host-` cookies are stored there and sent there without https.
- `a.localhost` and `b.localhost` are different sites, and so are `localhost` and `127.0.0.1`.
- Cookie prefixes are matched in any letter case: `__secure-id=1` without Secure is rejected.
- A cookie without SameSite is still sent on a cross-site top-level form POST for 2 minutes after it is set, and not after that.
- A cross-origin `fetch` with the default `credentials: 'same-origin'` ignores the response's Set-Cookie too.
- `Path=/app/` is not sent to `/app`.

Not tested: Firefox and Safari (their third-party cookie and SameSite defaults differ, and the tool says so where it matters), real public domains, and the full Public Suffix List (the page has a built-in subset and treats an unknown suffix by its last label).

## License

MIT
