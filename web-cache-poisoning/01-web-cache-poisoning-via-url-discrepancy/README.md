# Web Cache Poisoning via an Unkeyed Cache (URL Path Discrepancy)

- **Category:** Web Cache Poisoning
- **Difficulty:** Practitioner
- **Lab link:** [PortSwigger — Web cache poisoning via an unkeyed cache](https://portswigger.net/web-security/web-cache-poisoning/exploiting-cache-design-flaws/lab-cache-poisoning-url-discrepancy)
- **Status:** ✅ Solved
- **Date completed:** December 2026

## Summary

This lab exploits a **discrepancy between how the cache and the origin server parse the URL path**. The cache normalizes/keys responses based on static file extensions (like `.js`), while the origin server ignores any extra path segments after `/my-account` and treats the request as a normal, authenticated request to that endpoint. This mismatch lets an attacker get a victim's sensitive, personalized response (containing their API key) cached at a predictable URL, which the attacker can then simply visit to steal it.

## Vulnerability Overview

Web caches decide what to cache (and how to key/identify a cached entry) based on parts of the request — usually the URL path and a subset of headers, **not the full request**. When the cache's view of "what defines this resource" differs from the origin server's view of "what this request means," an attacker can poison the cache with another user's private response.

Here, the root cause is:
- The **origin server** treats `/my-account/anything` as equivalent to `/my-account` (it ignores the trailing path segment and routes it to the account page).
- The **cache** treats `/my-account/anything.js` as a **static resource** worth caching, keying the cache entry on the full path including the fake `.js` extension.

Because the origin server includes the user's personal data (their API key) in the `/my-account` response regardless of the extra path segment, and the cache doesn't realize this is a dynamic, per-user page, it caches that private response under a path the attacker chose — and anyone (including the attacker) who requests that exact path afterward gets served the cached, victim-specific response.

## Steps to Reproduce

### 1. Identify a target endpoint
- Log in to the application with `wiener:peter`.
- Observe that the `GET /my-account` response contains the logged-in user's **API key**.

### 2. Identify the path mapping discrepancy
- In Burp Suite, send the `GET /my-account` request to **Repeater**.
- Append an arbitrary path segment, e.g. `/my-account/abc`, and resend. The response still contains the API key — proving the **origin server** strips/ignores the extra segment and treats it as `/my-account`.
- Append a static file extension instead, e.g. `/my-account/abc.js`, and resend.
  - Response includes `X-Cache: miss` and `Cache-Control: max-age=30`, meaning the **cache** is willing to store this response because it looks like a static `.js` file.
- Resend the same request (`/my-account/abc.js`) within 30 seconds.
  - `X-Cache` changes to `hit` — confirming the cache is keying its entry on the **full path including the fake extension**, while the origin server resolves it as `/my-account`.

This is the core discrepancy: **cache key ≠ origin server's routing logic.**

### 3. Craft the exploit
Using the lab's exploit server, deliver an HTML payload that forces the victim (`carlos`) to visit a cache-busting variant of the malicious path:

```html
<script>
  document.location = "https://YOUR-LAB-ID.web-security-academy.net/my-account/wcd.js"
</script>
```

- The path segment (`wcd.js`) must be changed from whatever was used during testing, so the victim doesn't just receive the tester's own previously cached response.
- Deliver the exploit to the victim via **Deliver exploit to victim**.
- When `carlos` loads the page, the origin server returns *his* `/my-account` response (containing his API key) to that exact URL — and the cache stores it under the path `/my-account/wcd.js`.

### 4. Retrieve the poisoned response
- Visit `https://YOUR-LAB-ID.web-security-academy.net/my-account/wcd.js` directly.
- The cached response — belonging to `carlos` — is served, exposing his API key.
- Submit that API key as the lab solution.

## Root Cause

**Inconsistent interpretation of the URL path between two systems in the request chain:**
- Origin server: path-based routing that ignores trailing segments for `/my-account`.
- Cache: path-based cache key that treats a recognized static extension (`.js`, `.css`, etc.) as cacheable, regardless of the actual content being dynamic/personalized.

This is a classic example of an **unkeyed input** (the extra path segment / extension) influencing the origin server's behavior (which page is served) without being part of what the cache considers when deciding whether/how to reuse a response.

## Impact

- Full account takeover is possible if the cached data includes session tokens, API keys, or other credentials (as in this lab).
- Any victim who visits the crafted link has their private data cached at a public, guessable URL that the attacker (or anyone) can then retrieve.
- Because the poisoned URL is static and doesn't require re-triggering the victim's session, the exposure persists until the cache entry expires or is purged.

## Remediation

- **Cache keys should reflect exactly what the origin server uses to generate the response.** If the origin ignores path segments beyond `/my-account`, the cache should normalize the path the same way before using it as part of the cache key — or not cache it as a static asset at all.
- Avoid routing logic that silently ignores extra path segments; return a `404` for unrecognized paths instead of falling back to a default handler.
- Mark personalized/authenticated responses as `Cache-Control: no-store` or `private` so they're never cached by a shared/CDN cache.
- Regularly audit cache configuration rules (e.g., "cache anything ending in `.js`/`.css`") against actual application routing behavior.

## Key Takeaway

Cache poisoning via URL discrepancies doesn't require a classic "unkeyed header" like `X-Forwarded-Host` — it can come purely from **mismatched path parsing** between the cache and the origin server. Always test:
1. Does the origin server ignore/normalize extra path segments?
2. Does the cache key on the literal path (including fake extensions)?

If both are true, you likely have a path-based cache poisoning primitive.
