```ts
// docteur-turboss/README.ts

export const horus = {
  from: "France",
  selfTaught: true,
  startedAs: "full-stack",
  writesNow: "backend TypeScript",

  building: {
    tradingModel: "8 services, mTLS everywhere, agents trained with a genetic algorithm + Deep Q-Learning",
    babyzaim: "Discord bot: moderation, tickets, anti-raid (private repo)",
    communityBot: "the bot that runs my Discord server",
  },

  stopped: ["Cash Sights, a personal-finance app built as microservices"],
  goal: "a trading model and a risk analyzer for my own money",
  tests: "probably too much",
} as const;
```

The goal hasn't moved since day one. Everything in [trading-model](https://github.com/docteur-turboss/trading-model) serves it: market data pulled from Binance, a discovery server with TTL leases and HMAC tokens, a pub/sub broker, a DLQ with replay, an immutable audit log, and mTLS between every service through SPIRE. Prometheus, Grafana, Jaeger and Loki watch it. Jest and Stryker mutation testing check it, and the architecture decisions are written down as ADRs.

### Repos

- [trading-model](https://github.com/docteur-turboss/trading-model): Bun microservices, MongoDB, MySQL, Redis Sentinel.
- BaByzAim (private): moderation, tickets, giveaways, temp voice channels, anti-raid, anti-spam and anti-nuke. Bun, discord.js, PostgreSQL with Drizzle, Redis with BullMQ, Vitest.
- [discord-horus-bot](https://github.com/docteur-turboss/discord-horus-bot): discord.js v14, config checked with Zod, Jest tests.
- [docteur-turboss.github.io](https://docteur-turboss.github.io): my site, React 19, Vite, Tailwind 4, Motion.
- [goth-mommy](https://github.com/fox3000foxy/goth-mommy): fox3000foxy's zero-dependency genetic algorithm library. I contributed.
- [Cash Sights](https://github.com/Horus-Turboss-Finance): stopped. API gateway, user and finance microservices, a web interface and a Discord bot.

### Reach me

[Discord](https://discord.com/users/489453467639742465) · [Twitch](https://www.twitch.tv/horusturboss) · [Gists](https://gist.github.com/docteur-turboss) · [Questions in this repo's issues](https://github.com/docteur-turboss/docteur-turboss/issues) · [Buy me a coffee](https://buymeacoffee.com/horus.turboss)

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/docteur-turboss/docteur-turboss/output/pacman-contribution-graph-dark.svg">
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/docteur-turboss/docteur-turboss/output/pacman-contribution-graph.svg">
	<img alt="My contribution graph, eaten by PacMan" src="https://raw.githubusercontent.com/docteur-turboss/docteur-turboss/output/pacman-contribution-graph.svg">
</picture>
