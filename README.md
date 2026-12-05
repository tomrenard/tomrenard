# Tom Renard

**Senior Product Engineer, Berlin.** I build products end to end and own what happens after they ship. At work that is Aroundhome. On my own time it is Deparly, a quote tool for travel agencies that I built, launched and run alone, AI assistant included.

## Deparly

[deparly.com](https://deparly.com) · [the full story](https://tomrenard.site/deparly) · [a sample quote](https://deparly.com/d/sample-quote)

The agency I built it with wrote its quotes in Word, with a spreadsheet for the margin: about ten hours for a tailor-made trip. With Deparly the agency pastes the client's request and gets a drafted quote, with the stops, hotels with their photos, and the texts. The client gets a link and a PDF in the agency's colours, and after the yes, a travel pack on their phone.

- **Alone, end to end.** Discovery, product and design, the AI assistant, and the business side: the name, the terms, prices, billing and support.
- **AI a professional can trust.** Models scored field by field on written requests before launch, dates and distances computed by code, every guess marked for review, no hotel text from a name alone, zero data retention.
- **Built with coding agents.** 294 pull requests merged since September. Since December every step runs through the factory: one pull request per step with its done-when checks proved in a table, a reviewer with a fresh context on each diff, and repeat review findings queued as fixes to the rules.

Next.js 16, TypeScript, Postgres (Neon), Drizzle, Vercel AI SDK, Mistral, Stripe, Playwright. The repository is private. I am happy to walk through it.

## At work

**Aroundhome** is a marketplace for home improvement: homeowners describe a project, we match them with vetted local trade companies, and the partner pays for the introduction. I take features from the first conversation to the number they move, and build them where they need to be built: React and Astro in front, Go and Ruby behind, infrastructure around.

## How I work with coding agents

I use Claude Code all day, inside a setup I keep in version control: hooks that block what I never want, reviews from a context that did not write the code, and progress files that end in evidence. The setup and the factory are on [tomrenard.site/harness](https://tomrenard.site/harness).

## Other things I build

- **[merk](https://github.com/tomrenard/merk).** A German and Moroccan Darija course with spaced repetition. The AI teacher has daily limits, a cache and a monthly budget, and a fallback when it is off.
- **[vo2](https://github.com/tomrenard/vo2).** Endurance sports science, one question at a time. No AI in the app, and a check fails if a cited DOI does not exist.
- **[EuroLens](https://github.com/tomrenard/eurolens).** European Parliament votes in plain English. I took the language model out: a tool that claims to be non partisan cannot invent a fact.
- **pulse, Repères 2027, Wattson and Sparfuchs** (private). A training app for one athlete, a voting advice app whose build fails on an unsourced claim, and a personal coach and tax advisor where scripts do the maths.

**Stack:** TypeScript, React, Next.js, Astro, Tailwind, Go, Ruby, GraphQL, Postgres, Drizzle, Vercel AI SDK, Stripe, Terraform, Playwright, Vitest.

[tomrenard.site](https://tomrenard.site) · [LinkedIn](https://www.linkedin.com/in/tom-renard-2021/)
