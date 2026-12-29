# Web Cache Poisoning via a Path Delimiter Discrepancy

- **Category:** Web Cache Poisoning
- **Difficulty:** Practitioner
- **Lab link:** [PortSwigger — Web cache poisoning via a path delimiter](https://portswigger.net/web-security/web-cache-poisoning/exploiting-cache-design-flaws/lab-cache-poisoning-path-delimiter)
- **Status:** ✅ Solved

## What this lab is about

This one is a continuation of the previous cache poisoning lab I did, but it took me a bit longer to crack because the bug is hidden a little deeper. In the last lab, the server just ignored anything extra I stuck after `/my-account` — so `/my-account/abc` and `/my-account` were treated exactly the same by the backend. That made it pretty easy to find.

This time, I tried the same trick and it didn't work. So I had to actually think about *why*, and dig a bit to find what was different.

## The problem

Same goal as before: the `/my-account` page shows your API key after you log in, and the cache in front of the app sometimes stores pages it shouldn't. If I can trick the cache into storing a response that contains someone else's API key, and then request that same cached URL myself, I get their key back.

The question is always: can I find a URL that the **real server** treats as `/my-account` (so it gives back the private, logged-in response), but that the **cache** treats as something else — specifically, something it thinks is a harmless static file worth saving and serving to anyone who asks for it later.

## How I figured it out

### Step 1 — Confirm the API key shows up

First thing, same as always — I logged into the app with `wiener:peter` and checked the `/my-account` response. Yep, my API key was sitting right there in the page. That's the thing I need to steal from someone else.

### Step 2 — Try the old trick, see it fail

I sent the `GET /my-account` request to Repeater and tried adding a random path segment, like I did last time:

```
/my-account/abc
```

This time it just gave me a clean `404 Not Found`. So unlike the last lab, this server does **not** treat `/` as something to ignore after `/my-account`. Okay, different mechanism — back to the drawing board.

I also tried just jamming a random string directly onto the path with no separator at all:

```
/my-accountabc
```

Also a 404. Good — now I have a baseline. I know what a "this path doesn't exist" response looks like, so I can compare everything else against it.

### Step 3 — Hunt for the actual delimiter character

Here's the thing that clicked for me: maybe the server doesn't ignore *every* character after `/my-account` — maybe it only ignores specific ones. Like, maybe if I put a `?` or a `;` or a `#` right after it, the server recognizes that character as "okay, path ends here" and cuts everything off after it, routing me to `/my-account` anyway.

Rather than testing each character one by one by hand, I sent the request over to Burp Intruder. I put a payload position right after `/my-account`, like this:

```
/my-account§§abc
```

And loaded up a list of candidate delimiter characters — things like `/ ; ? # & = ' " , . ~ !` — basically every weird character I could think of that a URL parser might treat specially. One important thing: I made sure to turn **off URL-encoding** in the payload settings, because I wanted Burp to send these characters raw, exactly as typed, not as `%3B` or `%3F`.

Ran the attack, sorted the results by status code, and there it was: two characters — `;` and `?` — came back with a `200 OK` and my API key in the response. Every other character gave the `404` I'd already seen as my baseline.

So now I knew: the real server treats both `;` and `?` as path delimiters. Put either one right after `/my-account` and it strips off whatever comes next, routing you to the account page like normal.

### Step 4 — Check if the cache agrees with the server

This is the actual interesting part of the lab. Just because the *server* treats `;` and `?` as delimiters doesn't mean the *cache* does. If they both agreed, there'd be nothing to exploit — the cache would never store anything under these paths as a static file. I needed to find a mismatch.

First I tried with `?`:

```
/my-account?abc.js
```

Sent it, checked the response headers — no real sign of caching kicking in for the `.js` part. Made sense: `?` usually marks the start of a query string, and most caches are smart enough to not treat a query string as part of a static filename.

Then I tried the exact same thing but with `;` instead:

```
/my-account;abc.js
```

Sent it — and this time the response came back with `X-Cache: miss`. That's a good sign. It means the cache looked at this request and decided it *was* a cacheable thing (because it ends in `.js`), it just hadn't stored it yet.

So I sent the exact same request again. This time: `X-Cache: hit`. Confirmed — the cache had stored this response and served it back from storage instead of hitting the real server again.

And that's the mismatch, right there:
- The **real server** sees `;abc.js` and goes "oh, semicolon, ignore everything after it" → serves the normal, logged-in `/my-account` page.
- The **cache** sees `;abc.js` and goes "huh, ends in `.js`, that's a static file, I'll cache this" → stores the whole personalized response under that exact URL.

Neither side is "wrong" on its own — they're just parsing the same URL completely differently, and that gap is the vulnerability.

### Step 5 — Build the actual attack

Now that I had a working payload, it was time to use it against the victim, `carlos`.

I went to the exploit server and wrote a tiny bit of HTML that would make carlos's browser automatically go to my crafted URL:

```html
<script>
  document.location = "https://YOUR-LAB-ID.web-security-academy.net/my-account;wcd.js"
</script>
```

One important detail here — I changed the filename part (`wcd.js`) to something I hadn't used before. If I'd reused the exact same `;abc.js` path I'd been testing with, carlos would've just gotten served the copy that was already cached from *my own* testing, which wouldn't help me at all. I needed a completely fresh, unused URL so that when carlos visits it, his own request is what gets cached — with his API key in it, not mine.

Then I hit "Deliver exploit to victim." Carlos's browser loads the page, runs the script, gets redirected to my crafted link, the real server serves him his own `/my-account` page (because it strips the `;wcd.js` part), and the cache — thinking this is a static `.js` file — saves his personalized response and files it under that exact URL.

### Step 6 — Grab the stolen API key

Last step was just going to that same URL myself:

```
https://YOUR-LAB-ID.web-security-academy.net/my-account;wcd.js
```

Since it was now sitting in the cache, I got served the exact same response carlos got — except this one had *his* API key in it, not mine. Copied it out, pasted it into the solution box, and the lab marked itself solved.

## Why this actually happens (the root cause)

Put simply: the cache and the real application server don't agree on what counts as the "end" of the path. The server has its own rules about which characters it treats as separators (here, `;` and `?`), and the cache has a completely separate set of rules for deciding what's cacheable (mainly "does this look like it ends in a static file extension"). Nobody designed these two systems to agree with each other, so when their rules don't line up, you get a request that means one thing to the server and a different thing to the cache.

The `;` character specifically is interesting because it's part of an old, rarely-used URL feature called a "matrix parameter" (stuff like `/page;param=value`). Most modern caches and CDNs don't really know what to do with it, so they just leave it alone and treat it as literal path text — which is exactly the gap that gets exploited here.

## Why this matters

This isn't just a theoretical bug — if a real attacker pulls this off, they can silently steal session tokens, API keys, or any other private data that shows up on a logged-in page, from any user who simply clicks a link. The victim doesn't have to type anything or approve anything, they just have to load a page, and their private data ends up sitting in a public cache for the attacker to fetch at their leisure.

It's also a good reminder that fixing *one* version of this bug (like blocking extra `/segments`) doesn't mean you're safe — there can be other characters (`;`, `?`, and who knows what else depending on the tech stack) that cause the exact same kind of confusion.

## How I'd fix this if it were my app

- Make sure the cache and the backend are parsing URLs the exact same way — if the server treats `;` as "end of path," the cache needs to know that too, instead of relying on its own separate assumptions.
- Don't trust a file extension at the end of a URL as proof that something is a safe, static, cacheable file. Check that the actual response doesn't contain session/user-specific data before caching it.
- Any page that's personalized per logged-in user (like an account page showing an API key) should really just be sent with `Cache-Control: no-store` so it's never eligible for caching in the first place, no matter how clever someone gets with the URL.

## Quick recap

1. Found that the server shows my API key on `/my-account`.
2. Tried the "extra path segment" trick from the last lab — didn't work, got a 404.
3. Used Burp Intruder to brute-force which special characters the server treats as delimiters — found `;` and `?`.
4. Tested both against the cache — `?` didn't trigger caching, but `;` did (confirmed by `X-Cache: miss` → `hit`).
5. Built an exploit page that sends the victim to `/my-account;wcd.js` (a fresh, unused filename).
6. Delivered it to carlos — his private response got cached under that URL.
7. Visited the same URL myself and pulled his API key straight out of the cache.
