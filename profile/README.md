# Hack Dance

**An independent engineering studio for AI products and the systems behind them.**

We work alongside teams to turn messy documents, live data, and complicated workflows into software people can use and verify. We design the product, build the integrations, and stay through rollout.

[Open source](#open-source) · [Studio projects](https://www.hack.dance/projects) · [Studio](https://www.hack.dance/) · [Writing](https://www.hack.dance/writing) · [Contact](https://www.hack.dance/contact)

## What we build

- **AI products for real workflows:** customer-facing assistants, operator tools, and the handoffs between them.
- **Document and data systems:** search, extraction, and reporting that let people trace an answer back to the source.
- **Developer infrastructure:** reproducible project environments and ways for coding agents to improve from real work.

## Open source

### What we're building now

**Hack** runs the whole project from one folder checked into the repo: services, settings, encrypted secrets, and lifecycle helpers. Every branch or worktree can have its own running copy, so developers and coding agents can build and test in parallel.  
[GitHub](https://github.com/hack-dance/hack) · [hack.foo](https://hack.foo/)

**fclt** is a feedback loop for improving how AI agents work. It captures what agents learn, turns recurring problems into reviewable changes to their instructions, skills, and tools, and verifies whether those changes helped.  
[GitHub](https://github.com/hack-dance/fclt) · [Operating guide](https://github.com/hack-dance/fclt/blob/main/docs/operating-guide.md)

### Structured AI libraries

- **Instructor JS** turns model responses into typed, schema-validated data in TypeScript. [GitHub](https://github.com/567-labs/instructor-js) · [Docs](https://js.useinstructor.com/)
- **schema-stream** parses streaming JSON against a schema so an interface can use validated partial results before the response finishes. [GitHub](https://github.com/hack-dance/schema-stream) · [schema.stream](https://schema.stream/)
- **AISX** composes prompts and other structured text with JSX and TypeScript. [GitHub](https://github.com/hack-dance/aisx)
- **llm-polyglot** gives apps one interface across multiple model providers. [Source](https://github.com/hack-dance/island-ai/tree/main/public-packages/llm-client) · [npm](https://www.npmjs.com/package/llm-polyglot)

**Dimitri Kennedy** · [GitHub @roodboi](https://github.com/roodboi) · [X / Twitter @dimitrikennedy](https://x.com/dimitrikennedy)
