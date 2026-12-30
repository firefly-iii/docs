# Third-party apps

There are a lot of interesting tools and apps built around the [Firefly III API](../api/index.md). Here's a list, in no particular order. Is your (favorite) tool not on the list? Submit a PR!

Be sure to also check out [the list of import tools](../../data-importer/third-party-tools.md).

:::info
These are all developed by other people, feel free to contact them if you have support questions.
:::

- 💀: Has not had updates in a long time.
- 🤖: Vibe-coded / LLM-assisted tool.
- 💰: Is paid or has paid features.

## Home Assistant

- The core integration allows you to integrate Firefly III, shipped with Home Assistant since version 2025.11. [Credits](https://github.com/erwindouna), [documentation](https://www.home-assistant.io/integrations/firefly_iii). 
- A custom integration, developed by community, that allows you to integrate Firefly III into Home Assistant. [Credits](https://github.com/soloam), [documentation](https://github.com/soloam/ha-fireflyiii-integration).

## Mobile applications

- 🤖 [iPhone SMS to Firefly III transaction](https://github.com/mrahmadt/smartMoney) is a tool that allows you to create transactions in Firefly III by sending an SMS from your iPhone.
- [Waterfly III](https://github.com/dreautall/waterfly-iii) is an Android app created by @dreautall that connects to your Firefly III installation.
- [Photuris III](https://github.com/emansih/FireflyMobile) is an Android app created by @emansih that connects to your Firefly III installation.
  [Abacus](https://github.com/victorbalssa/abacus) is a mobile app created by @victorbalssa that allows you to use your Firefly III instance from your mobile.
- [FireFlow](https://antonkrall.github.io/fireflow-site/) is a native iPhone and Apple Watch app created by @antonkrall that connects to your Firefly III installation. You can add transactions with Siri, widgets or receipt scanning, including while offline, and they sync when you reconnect. Your data only goes to your own server.
- 🤖 [Lampyris](https://github.com/vymak/lampyris) is a native Android app that connects to your Firefly III installation. It covers the dashboard, transactions (including splits, attachments and CSV export), accounts, budgets, piggy banks, subscriptions, recurring transactions and rules. Optional AI features (receipt scanning, entering a transaction as a sentence, rule suggestions and a read-only chat about your data) use your own Google AI Studio key.
- [Amberfly](https://github.com/landxcape/amberfly) is an unofficial, offline-first Android app created by @landxcape that connects to your Firefly III installation.
- 💀 [Firefly Personal Finance](https://github.com/mconway/firefly-app/) is an Android app created by @mconway that connects to your Firefly III installation.

## Web apps and front-ends
- [Firefly-Pico](https://github.com/cioraneanu/firefly-pico) is a web app, optimized for mobile phones, with a focus on clean UI and fast expense tracking.
- [Lychnos](https://github.com/davidschlachter/lychnos) is a simple web front-end for Firefly III made by @davidschlachter, built around annual budgets for categories. Supports creating and viewing transactions alongside its budgeting features.
- 🤖 [Firefly Ledger PWA](https://github.com/mcardielo/fireflyiii-pwa) is a client-side Progressive Web App for recording and tracking transactions on your Firefly III instance. Works offline, supports multi-currency with auto-conversion, and includes accounts overview with transaction history. Everything runs locally in your browser, no servers, no cloud, no data leaves your device.
- 🤖 [Ledgerly](https://github.com/VCodeRuss/ledgerly) is an open-source, self-hosted web frontend for Firefly III with a redesigned dashboard, responsive desktop and mobile layouts, and light and dark themes. It supports multi-currency transactions, budgets, subscriptions, savings goals and reports. It connects to an existing Firefly III installation through its REST API and is available as a Docker image for AMD64 and ARM64.
- 🤖 [Money](https://github.com/Muffy0906/firefly-money) is a mobile-friendly web app that runs next to your Firefly III server in a small nginx container. It covers most Firefly III features and adds a customizable dashboard, quick add in plain words and a safe-to-spend forecast. Your access token stays on the server.

## AI and LLMs
- 🤖 [A TypeScript MCP server for Firefly III](https://github.com/daften/fireflyiii-mcp) with 140 tools across 14 groups (accounts, transactions, budgets, categories, bills, piggy banks, rules, recurring transactions, attachments, currencies, exports, object groups, transaction links, and reports). Supports full CRUD, Personal Access Token and OAuth 2.0 authentication, and tool filtering via presets or group selection.
- 🤖 [A MCP server by @YakupEmreYerli](https://github.com/YakupEmreYerli/mcp-firefly-iii) that connects AI assistants to Firefly III. Reading, writing and deleting are separate tools, and every write can be previewed before it runs.
- 🤖 [Universal Firefly III AI Bridge](https://github.com/fabianonetto/mcp-server-firefly-iii) is a professional-grade, AI-agnostic Model Context Protocol (MCP) server providing exhaustive 100% API coverage. It allows you to manage your accounts, transactions, budgets, rules, and attachments using natural language via Gemini, Claude, and ChatGPT.
- 🤖 [Firefly III AI Categorizer](https://github.com/ejagombar/FireflyIII-AI-Categorizer) is a tool developed by @ejagombar that allows you to automatically categorize your expenses for free by using OpenAI.
- 🤖 [FFIIITC](https://github.com/akopulko/ffiiitc) is a tool that allows you to automatically categorize your transactions using ML and Naive Bayes classifier.

## CLI, development and automations
- [A TypeScript SDK](https://github.com/Billos/firefly-iii-sdk) for Firefly III, automatically generated from the official OpenAPI specification.
- [Firefly III Command Line Interface](https://github.com/afonsoc12/firefly-cli) is a tool made by @afonsoc12 that allows you to interact with Firefly III over the command line.
- [The PHP API library](https://github.com/StanSoftBG/oauth2-firefly-iii) is a library developed by StanSoft.BG Ltd that allows you to easily authenticate to Firefly III over OAuth2.0 and use the API in your own app.
- 💀 [OCR Firefly Mobile](https://github.com/luifermoron/ocrFireflyMobile) is a little tool to help you enter transactions into the mobile app automatically.

## Bots and connectors

- 🤖 [The Telegram bot](https://github.com/cyxou/firefly-iii-telegram-bot) for Firefly III can create transactions through Telegram.
- [The Firefly Bot](https://github.com/vjFaLk/firefly-bot) can create transactions through Telegram.
- 💀 [iOS Shortcut](https://github.com/dimarei/firefly-ios-shortcuts) to create transactions in Firefly III.

## Visualisation and reporting
- 🤖 [Firefly III - Sankey Diagram Generator](https://github.com/barreeeiroo/Firefly-III-Sankey) is a command-line tool that generates Sankey diagrams from your Firefly III financial data.
- [Toolbox for Firefly III](https://github.com/xenolphthalein/toolbox-for-firefly-iii) is a web automation suite for Firefly III. Includes tools for duplicate detection, subscription analysis, AI-powered categorization, bank imports and transaction enrichment via Amazon/PayPal exports.
- [Summary emails for Firefly III](https://github.com/davidschlachter/firefly-iii-email-summary), david built a tool to send you a monthly overview of your expenses by category.
- Yemzikk forked and enhanced this project with some cool new features in the [enhanced version](https://github.com/yemzikk/firefly-iii-email-summary)
- 🤖 [FF3E, a read-only](https://github.com/4242labs/ff3e) forecast view for Firefly III that flags recurring transactions that were due but never turned up.

## Data export
- 💀 [Prometheus Exporter](https://github.com/kinduff/firefly_iii_exporter) was built by Alejandro

## Import tools

All import related tools are listed [on the page on importing data](../../data-importer/third-party-tools.md).

## Other tools

Other tools developed by the developer of Firefly III are listed on the [other tools](../../../explanation/other-tools.md) page.
