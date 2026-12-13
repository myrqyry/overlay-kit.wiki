# Feature guide

### Design each overlay
Emote Wall separates materials and movement: try float, bounce, orbit or custom depth motion, then tune size, density and lifetime. Chat offers stack, strip, latest-only and measured Danmaku lanes. Avatars react to chat and optional bounded commands. Events support per-kind alert designs, chimes, queues and supported persistent widgets.

### Test animation performance
Use the synthetic traffic simulator in Studio, starting with a modest rate, to compare settings at the intended source size. Long animations can use optional browser-side half-frame atlas preparation; duration is retained, fewer visual frames are stored. Test the actual browser source separately; preview samples never enter ordinary source pages.

### Choose a connection path
Use hosted direct chat where supported, or local relay: Node 24 and pnpm 11, then `pnpm install --frozen-lockfile` and `pnpm live` from the repository. Open http://127.0.0.1:5219. Optional native Chatterino discovery requires explicitly shared rooms and local-network access; richer provider events need documented read-only authorization. Keep token-bearing URLs and paired downloads private.

## Detailed references

- [README](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/README.md)
- [index](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/index.md)
- [motion](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/motion.md)
- [wall materials](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/wall-materials.md)
- [overlay triggers](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/overlay-triggers.md)
- [native public chat](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/native-public-chat.md)
- [portable html](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/docs/portable-html.md)
- [TECHNICAL](https://github.com/myrqyry/overlay-kit/blob/2dc93c1700a32764882b47c59c55400d8c711d26/TECHNICAL.md)

---

Documented against [public source 2dc93c1](https://github.com/myrqyry/overlay-kit/tree/2dc93c1700a32764882b47c59c55400d8c711d26) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/overlay-kit/blob/main/README.md).
