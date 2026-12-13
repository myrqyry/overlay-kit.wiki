# Troubleshooting

- No live messages: confirm the channel, feed, provider capability and whether you enabled Studio Live chat preview.
- Source looks wrong: set Browser Source width/height to the intended output; Studio test backdrops do not change the output.
- Lag or missing animation: reduce capacity, density or animation cost, and retest with representative traffic. Browser decode and provider access vary.
- Local relay links require the relay to remain running. Hosted browser-only builds do not include the local relay. No universal provider or OBS/CEF performance guarantee.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/overlay-kit/issues)

---

Documented against [public source 2dc93c1](https://github.com/myrqyry/overlay-kit/tree/2dc93c1700a32764882b47c59c55400d8c711d26) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/overlay-kit/blob/main/README.md).
