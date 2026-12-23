<img src="assets/hero.webp" width="100%" alt="Oskar Östlind. I design, build and run products, from the database to the App Store. Screens from Healthagent, NextWatch and AvyraCards.">

I'm a full-stack developer in Luleå, Sweden. I work mostly in TypeScript, with Next.js and Postgres on the web and Swift or Capacitor on mobile. The four products in the grid are live, and I build them end to end: interface, backend, payments and app store releases.

**[Portfolio](https://oskarostlind.se/en)** · **[LinkedIn](https://www.linkedin.com/in/oskar-%C3%B6stlind-8a5b59234/)** · **[info@oskarostlind.se](mailto:info@oskarostlind.se)**

## Live products

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.nextwatch.se"><img src="assets/nextwatch.webp" width="100%" alt="NextWatch: swiping through films on iPhone"></a>
<p>Swipe on films and series, alone or as a group, and get a match everyone can stream on the services they already pay for.</p>
<p><sub>Next.js 15, React 19, Prisma, Capacitor, Stripe, Apple and Google in-app purchases</sub></p>
<p><a href="https://apps.apple.com/se/app/id6778179190">App Store</a> · <a href="https://play.google.com/store/apps/details?id=com.nextwatch.app">Google Play</a> · <a href="https://github.com/oskarostlind/nextwatch">Code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://apps.apple.com/se/app/id6828576345"><img src="assets/healthagent.webp" width="100%" alt="Healthagent: sync status for Apple Health data on iPhone"></a>
<p>Connects Apple Health to Claude and ChatGPT, so you can ask questions about your own sleep, training and heart rate.</p>
<p><sub>SwiftUI, HealthKit, Next.js 16, Postgres, MCP server, OAuth with PKCE, Sign in with Apple</sub></p>
<p><a href="https://apps.apple.com/se/app/id6828576345">App Store</a> · <a href="https://github.com/oskarostlind/healthagent">Code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://sitecms.se/en"><img src="assets/sitecms.webp" width="100%" alt="sitecms: the English landing page"></a>
<p>A multi-tenant headless CMS. Developers connect a site with one command, and their customers edit the content themselves.</p>
<p><sub>Next.js 15, Drizzle, Neon Postgres, QStash, Stripe, five npm packages</sub></p>
<p><a href="https://sitecms.se/en">Website</a> · <a href="https://www.npmjs.com/package/sitecms-next">npm</a> · <a href="https://github.com/oskarostlind/sitecms">Code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://avyracards.se"><img src="assets/avyracards.webp" width="100%" alt="AvyraCards: a public profile and its statistics on iPhone"></a>
<p>Digital business cards tied to a physical NFC card. I'm a co-founder. First built in Flask, then rewritten in Next.js with an iOS app.</p>
<p><sub>Next.js 14, Prisma, NextAuth, Stripe, Apple Wallet passes, Firebase push, Capacitor</sub></p>
<p><a href="https://apps.apple.com/se/app/id6760271330">App Store</a> · <a href="https://avyracards.se">Website</a> · <a href="https://github.com/oskarostlind/Avyracards">Code</a></p>
</td>
</tr>
</table>

## Code worth opening

The comments are mostly in Swedish, the code is in English.

- **[A recommendation engine](https://github.com/oskarostlind/nextwatch/blob/HEAD/lib/unifiedRecs.ts)** that scores titles against a [taste model](https://github.com/oskarostlind/nextwatch/blob/HEAD/lib/tasteModel.ts) built from swipes and ratings, then diversifies the deck with MMR so it doesn't show ten similar films in a row.
- **[A permission matrix](https://github.com/oskarostlind/sitecms/blob/HEAD/lib/permissions/matrix.ts)** listing every server action in the CMS. [One test](https://github.com/oskarostlind/sitecms/blob/HEAD/scripts/permissions-test.ts) fails if an action is missing from it, and [another](https://github.com/oskarostlind/sitecms/blob/HEAD/scripts/permissions-db-test.ts) calls each write action as every role against a real Postgres.
- **[Scheduled publishing without polling](https://github.com/oskarostlind/sitecms/blob/HEAD/lib/qstash.ts).** A cron job every five minutes kept the serverless database awake around the clock, so each scheduled post now books its own wake-up call.

## Also built

- **[Kundnytt](https://www.kundnytt.se)**: emails salespeople each morning when one of their accounts appears in Swedish news, local press or job ads ([code](https://github.com/oskarostlind/kundnytt))
- **[ReceptAPI](https://receptapi.se)**: Swedish recipes as structured data, through a REST API and a public recipe site ([code](https://github.com/oskarostlind/receptapi-public))
- **[Freerider watcher](https://github.com/oskarostlind/freerider-bevakning)**: watches for one-way rental car trips and emails when one matches
- **Client sites**: [JJ Bygg](https://www.jjbyggboden.se), a construction company, and [Timringskurs](https://timringskurs.nu), log-building courses

## How I work

I ship early and keep improving what people actually use. I build with Claude Code every day, which is visible in my commit history. The architecture, the trade-offs and what goes to production are my responsibility.
