# PortSwigger Web Security Academy — Lab Writeups

Personal write-ups and notes from labs I've completed on [PortSwigger's Web Security Academy](https://portswigger.net/web-security). Each folder documents the vulnerability class, the steps I took to solve the lab, and what I learned along the way.

> ⚠️ **Disclaimer:** These write-ups are for educational purposes only, based on PortSwigger's own intentionally vulnerable training labs. No real-world systems are targeted. Do not use these techniques against applications you don't own or have explicit permission to test.

## Progress

| # | Category | Lab | Status | Writeup |
|---|----------|-----|--------|---------|
| 1 | Web Cache Poisoning | Web cache poisoning via an unkeyed cache discrepancy (URL path) | ✅ Solved | [View](./web-cache-poisoning/01-web-cache-poisoning-via-url-discrepancy) |
| 2 | Web Cache Poisoning | Web cache poisoning via a path delimiter discrepancy | ✅ Solved | [View](./web-cache-poisoning/02-web-cache-poisoning-via-path-delimiter) |

More labs will be added as I complete them.

## Structure

```
portswigger-labs/
├── README.md                          # this file — index of all labs
├── web-cache-poisoning/
│   ├── 01-web-cache-poisoning-via-url-discrepancy/
│   │   └── README.md                  # full writeup for this lab
│   └── 02-web-cache-poisoning-via-path-delimiter/
│       └── README.md
├── sql-injection/
├── xss/
├── csrf/
├── authentication/
├── access-control/
├── request-smuggling/
└── ...
```

Each lab folder follows the same format:
- **Lab link** — direct link to the lab on PortSwigger
- **Difficulty / Category**
- **Summary** — one-line description of the vulnerability
- **Steps to reproduce** — numbered walkthrough
- **Root cause**
- **Impact**
- **Remediation**

## About

I'm working through PortSwigger's Web Security Academy to build a solid foundation in web application security — this repo is my running log of completed labs, used both as personal reference and to track progress publicly.

## License

Writeups are shared under [MIT License](./LICENSE) — feel free to reference them, but please attempt labs yourself before reading solutions.
