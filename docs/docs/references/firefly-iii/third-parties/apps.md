# Third-party apps

There are a lot of interesting tools and apps built around the [Firefly III API](../api/index.md). Here's a list, in no particular order. Is your (favorite) tool not on the list? Submit a PR!

Be sure to also check out [the list of import tools](../../data-importer/third-party-tools.md).

## Home Assistant

### Firefly III Core integration

A core integration that allows you to integrate Firefly III, shipped with Home Assistant since version 2025.11.

- [Credits](https://github.com/erwindouna)
- [Documentation](https://www.home-assistant.io/integrations/firefly_iii)

### Firefly III HACS integration

A custom integration, developed by community, that allows you to integrate Firefly III into Home Assistant.

- [Credits](https://github.com/soloam)
- [Documentation](https://github.com/soloam/ha-fireflyiii-integration)

## Mobile applications

### iPhone SMS to Firefly III transaction

This is a tool that allows you to create transactions in Firefly III by sending an SMS from your iPhone.

- [Credits](https://github.com/mrahmadt)
- [Receiver](https://github.com/mrahmadt/SMSReceiver-iOS)
- [Backend](https://github.com/mrahmadt/smartMoney)

### Firefly-Pico

Firefly-Pico is a web app, optimized for mobile phones, with a focus on clean UI and fast expense tracking.

- [Credits](https://github.com/cioraneanu)
- [Website and documentation](https://github.com/cioraneanu/firefly-pico)

### Waterfly III

Waterfly III is an android app created by @dreautall that connects to your Firefly III installation.

- [Credits](https://github.com/dreautall)
- [Website and documentation](https://github.com/dreautall/waterfly-iii)
- [Google Play Store](https://play.google.com/store/apps/details?id=com.dreautall.waterflyiii)

### Photuris III

Photuris III is an android app created by @emansih that connects to your Firefly III installation.

- [Credits](https://github.com/emansih)
- [Website and documentation](https://github.com/emansih/FireflyMobile)
- [Google Play Store](https://play.google.com/store/apps/details?id=xyz.hisname.fireflyiii)
- [F-Droid store](https://f-droid.org/packages/xyz.hisname.fireflyiii/)

### OCR Firefly Mobile

OCR Firefly Mobile is a little tool to help you enter transactions into the mobile app automatically.

- [Credits](https://github.com/luifermoron)
- [Website](https://github.com/luifermoron/ocrFireflyMobile)
- [Google Play Store](https://play.google.com/store/apps/details?id=com.opensource.autofill)

### Abacus App

Abacus is a mobile app created by @victorbalssa that allows you to use your Firefly III instance from your mobile.

- [Credits](https://github.com/victorbalssa)
- [GitHub](https://github.com/victorbalssa/abacus)
- [App Store](https://apps.apple.com/us/app/1627093491)
- [Google Play Store](https://play.google.com/store/apps/details?id=abacus.fireflyiii.android.app)

### Lychnos

Lychnos is a simple web front-end for Firefly III made by @davidschlachter, built around annual budgets for categories. Supports creating and viewing transactions alongside its budgeting features.

- [Credits](https://github.com/davidschlachter)
- [Website and documentation](https://github.com/davidschlachter/lychnos)

### Firefly Personal Finance

Firefly Personal Finance is an android app created by @mconway that connects to your Firefly III installation.

:::warning
Development of this tool stopped in January 2020. It may no longer work as expected.
:::

- [Credits](https://github.com/mconway)
- [Website and documentation](https://github.com/mconway/firefly-app/)
- [Google Play Store](https://play.google.com/store/apps/details?id=com.zerobyte.firefly)

### Firefly Ledger PWA

A client-side Progressive Web App for recording and tracking transactions on your Firefly III instance. Works offline, supports multi-currency with auto-conversion, and includes accounts overview with transaction history. Everything runs locally in your browser, no servers, no cloud, no data leaves your device.

- [Credits](https://github.com/mcardielo)
- [Website and documentation](https://github.com/mcardielo/fireflyiii-pwa)

### Money

Money is a mobile-friendly web app that runs next to your Firefly III server in a small nginx container. It covers most Firefly III features and adds a customizable dashboard, quick add in plain words and a safe-to-spend forecast. Your access token stays on the server.

- [Credits](https://github.com/Muffy0906)
- [Website and documentation](https://github.com/Muffy0906/firefly-money)

### Ledgerly

Ledgerly is an open-source, self-hosted web frontend for Firefly III with a redesigned dashboard, responsive desktop and mobile layouts, and light and dark themes. It supports multi-currency transactions, budgets, subscriptions, savings goals and reports. It connects to an existing Firefly III installation through its REST API and is available as a Docker image for AMD64 and ARM64.

- [Credits](https://github.com/VCodeRuss)
- [Website and documentation](https://github.com/VCodeRuss/ledgerly)

### FireFlow
 
FireFlow is a native iPhone and Apple Watch app created by @antonkrall that connects to your Firefly III installation. You can add transactions with Siri, widgets or receipt scanning, including while offline, and they sync when you reconnect. Your data only goes to your own server.
 
- [Credits](https://antonkrall.github.io/fireflow-site/)
- [App Store](https://apps.apple.com/app/id6806560719)

### Lampyris

Lampyris is a native Android app that connects to your Firefly III installation. It covers the dashboard, transactions (including splits, attachments and CSV export), accounts, budgets, piggy banks, subscriptions, recurring transactions and rules. Optional AI features (receipt scanning, entering a transaction as a sentence, rule suggestions and a read-only chat about your data) use your own Google AI Studio key. The app is available in English and Czech and has a demo mode, so you can try it without a server.

- [Credits](https://github.com/vymak)
- [Website](https://www.lampyris.app)
- [GitHub](https://github.com/vymak/lampyris)

### Amberfly

Amberfly is an unofficial, offline-first Android app created by @landxcape that connects to your Firefly III installation.

- [Credits](https://github.com/landxcape)
- [Website and documentation](https://github.com/landxcape/amberfly)
- [GitHub Releases](https://github.com/landxcape/amberfly/releases/latest)

## Bots and tools

### fireflyiii-mcp

A TypeScript MCP server for Firefly III with 140 tools across 14 groups (accounts, transactions, budgets, categories, bills, piggy banks, rules, recurring transactions, attachments, currencies, exports, object groups, transaction links, and reports). Supports full CRUD, Personal Access Token and OAuth 2.0 authentication, and tool filtering via presets or group selection.

- [Credits](https://github.com/daften)
- [Repository](https://github.com/daften/fireflyiii-mcp)
- [npm package](https://www.npmjs.com/package/@daften/fireflyiii-mcp)

### Firefly III MCP Server

An MCP server by @YakupEmreYerli that connects AI assistants to Firefly III. Reading, writing and deleting are separate tools, and every write can be previewed before it runs.

- [Credits](https://github.com/YakupEmreYerli)
- [Repository and documentation](https://github.com/YakupEmreYerli/mcp-firefly-iii)
- [npm package](https://www.npmjs.com/package/@yakupemreyerli/firefly-mcp)

### A TypeScript SDK

A TypeScript SDK for Firefly III, automatically generated from the official OpenAPI specification.

- [Credits](https://github.com/Billos)
- [NPM package](https://www.npmjs.com/package/@billos/firefly-iii-sdk)

### Universal Firefly III AI Bridge (MCP Server)

A professional-grade, AI-agnostic Model Context Protocol (MCP) server providing exhaustive 100% API coverage. It allows you to manage your accounts, transactions, budgets, rules, and attachments using natural language via Gemini, Claude, and ChatGPT.

- [Credits](https://github.com/fabianonetto)
- [Repository and documentation](https://github.com/fabianonetto/mcp-server-firefly-iii)

### Firefly III CLI

Firefly III Command Line Interface is a tool made by @afonsoc12 that allows you to interact with Firefly III over the command line.

- [Credits](https://github.com/afonsoc12)
- [Website and documentation](https://github.com/afonsoc12/firefly-cli)

### PHP API library

The PHP API library is a library developed by StanSoft.BG Ltd that allows you to easily authenticate to Firefly III over OAuth2.0 and use the API in your own app.

- [Credits](https://github.com/StanSoftBG)
- [Website](https://github.com/StanSoftBG/oauth2-firefly-iii)

### AI Categorizer

Firefly III AI Categorizer is a tool developed by @bahuma20 that allows you to automatically categorize your expenses for free by using OpenAI.

- [Credits](https://github.com/bahuma20)
- [Website](https://github.com/bahuma20/firefly-iii-ai-categorize)

### Telegram bot for Firefly III

The Telegram bot for Firefly III can create transactions through Telegram.

- [Credits](https://github.com/cyxou)
- [Website](https://github.com/cyxou/firefly-iii-telegram-bot)

### Firefly Bot

The Firefly Bot can create transactions through Telegram.

- [Credits](https://github.com/vjFaLk)
- [Website](https://github.com/vjFaLk/firefly-bot)

### iOS Shortcut

iOS Shortcut to create transactions in Firefly III.

- [Credits](https://github.com/dimarei)
- [Website](https://github.com/dimarei/firefly-ios-shortcuts)

### FFIIITC

FFIIITC is a tool that allows you to automatically categorize your transactions using ML and Naive Bayes classifier.

- [Credits](https://github.com/akopulko)
- [Website](https://github.com/akopulko/ffiiitc)

### Firefly III - Sankey Diagram Generator

Firefly III - Sankey Diagram Generator is a command-line tool that generates Sankey diagrams from your Firefly III financial data.

- [Credits](https://github.com/barreeeiroo)
- [Website](https://github.com/barreeeiroo/Firefly-III-Sankey)

### Toolbox for Firefly III

Web automation suite for Firefly III. Includes tools for duplicate detection, subscription analysis, AI-powered categorization, bank imports and transaction enrichment via Amazon/PayPal exports.

- [Website](https://github.com/xenolphthalein/toolbox-for-firefly-iii)

## Reporting

### Prometheus Exporter

Alejandro built a Prometheus exporter for Firefly III.

- [Credits](https://github.com/kinduff)
- [Repository](https://github.com/kinduff/firefly_iii_exporter)

### Summary emails

David built a tool to send you a monthly overview of your expenses by category.

- [Credits](https://github.com/davidschlachter)
- [Website and documentation](https://github.com/davidschlachter/firefly-iii-email-summary)

Yemzikk forked and enhanced this project with some cool new features:

- [Enhanced version by Yemzikk](https://github.com/yemzikk/firefly-iii-email-summary)

### Entropy for Firefly III 

A read-only forecast view for Firefly III that flags recurring transactions that were due but never turned up.

- [Credits](https://github.com/4242labs)
- [Source](https://github.com/4242labs/ff3e)
- [Demo](https://ff3e.42labs.io)

## Import tools

All import related tools are listed [on the page on importing data](../../data-importer/third-party-tools.md).

## Other tools

Other tools developed by the developer of Firefly III are listed on the [other tools](../../../explanation/other-tools.md) page.
