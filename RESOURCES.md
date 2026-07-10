# AI-Ready Codebase Architecture Resources

## Knowledge

- [Book: _A Philosophy of Software Design_ — John Ousterhout](https://www.goodreads.com/book/show/39996759-a-philosophy-of-software-design)
  The origin of the deep modules concept. Chapters 4–6 are the core. Use for: deep vs shallow modules, information hiding, interface design. **Primary source for this entire topic.**

- [Video: Matt Pocock — "Improve Codebase Architecture" skill for Claude](https://youtu.be/3MP8D-mdheA)
  Practical demo applying deep modules, seams, and adapters inside a real React Router + effect.ts codebase. Use for: seeing the concepts in action, understanding the general/sergeant mental model.

- [Video: Matt (AI Hero) — Deep modules and AI coding output](https://www.youtube.com/@aiheronewsletter)
  Explains why codebase architecture outweighs prompts for AI output quality. Use for: the mental model of AI-as-new-starter, progressive disclosure, cognitive load.

- [Article: Hexagonal Architecture (Ports & Adapters) — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
  The origin of the adapter pattern used at seams. Use for: understanding why adapters exist and how they decouple implementation from interface.

- [TanStack Query source](https://github.com/TanStack/query)
  Cited as an exemplary deep module in the wild. Use for: studying what a deep module looks like from the caller's perspective.

## Wisdom (Communities)

- [r/ExperiencedDevs](https://reddit.com/r/ExperiencedDevs)
  High-signal discussion from working engineers. Good for architecture critique and real-world trade-off discussions.

- [AI Hero Newsletter — Matt](https://aiheronewsletter.com)
  Practical AI coding guidance aimed at real engineers, not vibe coders.

## Gaps

- No high-trust resource yet on TypeScript-specific patterns for module boundaries without Effect library
- No community specifically focused on AI-agent-friendly codebase design
