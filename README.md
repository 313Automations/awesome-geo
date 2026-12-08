# Awesome GEO (Generative Engine Optimization)

A curated list of **official guidance, crawler documentation, standards, research, tools and data** for getting a website found, understood and cited by AI assistants and AI search: ChatGPT search, Google AI Overviews and AI Mode, Microsoft Copilot, Perplexity, Claude and others.

Every link points to a primary source where one exists (the platform's own documentation, the standard itself or the original paper). Links were checked on 2026-10-20.

Maintained by [313 Automations](https://313automations.com/?utm_source=github&utm_medium=repo&utm_campaign=awesome-geo). Contributions welcome, see [Contributing](#contributing).

## Contents

- [What GEO is (and is not)](#what-geo-is-and-is-not)
- [Official guidance from search and AI platforms](#official-guidance-from-search-and-ai-platforms)
- [AI crawler documentation](#ai-crawler-documentation)
- [Standards and specifications](#standards-and-specifications)
- [Research](#research)
- [Tools](#tools)
- [Data, checklists and templates](#data-checklists-and-templates)
- [Entity and local presence](#entity-and-local-presence)
- [Measurement](#measurement)

## What GEO is (and is not)

GEO is the work of making content **eligible and easy to use** as a source in AI-generated answers: crawlable by the right bots, clearly written, factually specific and backed by a consistent identity across the web. Platform guidance is consistent on two points:

- Classic SEO fundamentals still apply. Google states that no special markup, AI-specific text file or schema is required to appear in AI Overviews or AI Mode.
- Nothing guarantees a citation. Bing's guidelines describe GEO as eligibility for grounding and reference, in the same way SEO does not guarantee rankings.

## Official guidance from search and AI platforms

- [Google: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features) - How AI Overviews and AI Mode use pages, which controls apply (`nosnippet`, `max-snippet`, `noindex`, Google-Extended) and where the data appears in Search Console.
- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) - Includes a GEO section covering Copilot and grounding eligibility, and how `NOARCHIVE` and `NOCACHE` affect AI answers.
- [Bing: options to control content use in chat answers](https://blogs.bing.com/webmaster/september-2023/Announcing-new-options-for-webmasters-to-control-usage-of-their-content-in-Bing-Chat) - The original announcement of the `NOCACHE` and `NOARCHIVE` controls.
- [OpenAI: Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq) - How sites appear in ChatGPT search, why not to block OAI-SearchBot, and the `utm_source=chatgpt.com` referral parameter.

## AI crawler documentation

Training crawlers, AI search crawlers and user-triggered fetchers do different jobs. Read the operator's own page before blocking anything.

- [OpenAI crawlers](https://developers.openai.com/docs/gptbot) - GPTBot (training), OAI-SearchBot (ChatGPT search), ChatGPT-User (user requests), with IP lists.
- [Anthropic crawlers](https://support.claude.com/en/articles/8896518-what-is-claude-bot) - ClaudeBot, Claude-SearchBot and Claude-User.
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) - PerplexityBot and Perplexity-User.
- [Google common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Googlebot, the Google-Extended control token, GoogleOther and Google-CloudVertexBot.
- [About Applebot](https://support.apple.com/en-us/119829) - Applebot and the Applebot-Extended control token.
- [Meta web crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers) - meta-externalagent, meta-webindexer, meta-externalfetcher and facebookexternalhit.
- [Amazonbot](https://developer.amazon.com/amazonbot) - Amazonbot, Amzn-SearchBot and Amzn-User.
- [DuckAssistBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) - DuckDuckGo's crawler for DuckAssist answers.
- [Mistral AI crawlers](https://docs.mistral.ai/robots) - MistralAI-User, MistralAI-Index and MistralAI-Training.
- [Common Crawl FAQ](https://commoncrawl.org/faq) - CCBot, whose open web archive is widely reused by third parties.
- [AI crawler robots.txt kit](https://github.com/313Automations/ai-crawler-robots-txt) - Sourced list of 27 crawlers, ready-made policies and a JS/Python checker.

## Standards and specifications

- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) - How robots.txt groups and rules are matched.
- [llms.txt proposal](https://llmstxt.org/) - A Markdown file at `/llms.txt` that summarises a site and links its key pages for AI agents. A proposal, not a confirmed ranking or citation signal.
- [Schema.org](https://schema.org/) - The shared vocabulary behind JSON-LD structured data, for example [Organization](https://schema.org/Organization), [LocalBusiness](https://schema.org/LocalBusiness) and [FAQPage](https://schema.org/FAQPage).
- [IndexNow](https://www.indexnow.org/) - Notify participating search engines (Microsoft Bing, Naver, Seznam.cz, Yandex, Yep) when URLs change.
- [Cloudflare Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/) - Adds a `Content-Signal` line to robots.txt for three uses: `search`, `ai-input` (grounding and AI answers) and `ai-train`. A stated preference, not a technical block.
- [IETF AI Preferences vocabulary (draft)](https://datatracker.ietf.org/doc/draft-ietf-aipref-vocab/) - Work-in-progress standard for declaring whether content may be used for AI training and search. Not final; expect changes.

## Research

- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - Aggarwal et al. Introduces the term, a black-box optimisation framework and the GEO-bench benchmark; reports visibility gains of up to 40% that vary by domain.
- [GEO-optim/GEO](https://github.com/GEO-optim/GEO) - Code for the paper, with a GEO-Bench folder.

## Tools

Free, browser-based:

- [AI Crawler robots.txt Checker](https://huggingface.co/spaces/313Automations/ai-crawler-robots-checker) - Paste a robots.txt and see which of 27 AI crawlers can read your site.
- [llms.txt Generator](https://huggingface.co/spaces/313Automations/llms-txt-generator) - Build a valid llms.txt with checks.
- [GEO Readiness Checklist](https://huggingface.co/spaces/313Automations/geo-readiness-checklist) - 20 checks for AI search readiness.
- [Local Business Schema Generator](https://huggingface.co/spaces/313Automations/local-business-schema-generator) - LocalBusiness JSON-LD with hours, coordinates and sameAs.
- [Rich Results Test](https://search.google.com/test/rich-results) - Google's tester for structured data that can produce rich results.
- [Schema Markup Validator](https://validator.schema.org/) - Validate any schema.org markup, not only Google-supported types.

Infrastructure:

- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) - Allow, block or charge individual AI crawlers at the CDN level.

## Data, checklists and templates

- [AI Crawler User Agents](https://huggingface.co/datasets/313Automations/ai-crawler-user-agents) - 27 crawlers with token, purpose, training use and effect of blocking, sourced per row.
- [GEO Checklist for AI Search](https://huggingface.co/datasets/313Automations/geo-checklist-ai-search) - 20 checks with priority and effort.
- [GEO Prompt Library by Industry](https://huggingface.co/datasets/313Automations/geo-prompt-library-by-industry) - 125 buyer questions across 25 industries for testing AI visibility.
- [FAQ and FAQPage Schema Examples](https://huggingface.co/datasets/313Automations/faq-schema-examples-service-businesses) - 45 answer templates with JSON-LD.
- [Local SEO Checklist for Service Businesses](https://huggingface.co/datasets/313Automations/local-seo-checklist-service-businesses) - Business profiles, reviews, NAP and tracking.
- [llms.txt examples](https://github.com/313Automations/llms-txt-examples) - Example files for 10 business types and a validator.
- [Akii AI Visibility skill](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer/blob/main/skills/ai-visibility/SKILL.md) - Open-source Claude Code workflow for mapping public AI-search signals by engine and labeling the resulting proxy estimates.

## Entity and local presence

AI answers about businesses lean on consistent facts across trusted profiles.

- [Google Business Profile](https://business.google.com/) - Business details used across Google Search and Maps.
- [Bing Places for Business](https://www.bing.com/forbusiness) - Business listings for Bing and Microsoft services.
- [Apple Business](https://business.apple.com/) - Place cards in Apple Maps, Siri and Spotlight. Replaced Apple Business Connect.
- [Wikidata](https://www.wikidata.org/) - Open knowledge base of entities, used widely as a reference for organisations and people.

## Measurement

- **Google Search Console**: AI Overviews and AI Mode appearances are included in the Performance report under the Web search type ([source](https://developers.google.com/search/docs/appearance/ai-features)).
- **ChatGPT referrals**: ChatGPT adds `utm_source=chatgpt.com` to referral links, so they can be segmented in analytics ([source](https://help.openai.com/en/articles/12627856-publishers-and-developers-faq)).
- **Bing AI Performance**: Bing Webmaster Tools reports citations in Microsoft Copilot, AI summaries in Bing and select partners, with cited pages and sampled grounding queries. It does not show clicks ([source](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)).
- **Prompt testing**: Run the same buyer questions in each assistant monthly and record whether you are mentioned, cited with a link or missing. The [GEO Prompt Library](https://huggingface.co/datasets/313Automations/geo-prompt-library-by-industry) is a starting set.

## Contributing

Pull requests are welcome. Please:

- Prefer primary sources (the platform's own docs, the standard, the original paper) over blog posts.
- Add one line of plain description and keep the alphabetical or logical order of the section.
- No paid placements, affiliate links or tools that require signup to see any value.

## License

[CC0 1.0](LICENSE): to the extent possible under law, the maintainers have waived copyright to this list.
