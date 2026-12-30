# Third-party tools

There are various scripts and tools you can use, if the Firefly III Data Importer does not fit your use case.

:::info
These are all developed by other users, feel free to contact them if you have support questions.
:::

- 💀: Has not had updates in a long time.
- 🤖: Vibe-coded / LLM-assisted tool.
- 💰: Is paid or has paid features.

### Transaction classification and pre-processing

- 💰 [QuorumProof Spreadsheet Compare](https://quorumproof.com/tools/spreadsheet-compare/) compares two CSV or Excel ledger exports by key locally in your browser (files are not uploaded) to spot missing rows, duplicate IDs, and changed amounts before importing into Firefly III Data Importer.
- 💀 [TransCat](https://github.com/Hapyr/trans-cat) can pre-process your CSV file and automatically assign your transactions to a category based on previous assignments.


### Data import tools from data providers

- [TrueLayer to Firefly III](https://erwindouna.github.io/truelayer2firefly/) can import transactions from the TrueLayer-platform into Firefly III. TrueLayer is comparable to Salt Edge and GoCardless.
- 🤖 [FF3-OFX](https://github.com/pelaxa/ff3-ofx) is a React application that can be used to import transactions using your financial institution's OFX (Money format) exports.
- 💰 [StatementDrop](https://statementdrop.com/) (PDF / OFX / QFX / QIF to CSV) converts text-based bank statement PDFs, OFX, QFX, and QIF files into clean CSV locally in your browser (files are never uploaded) with balance verification before importing into Firefly III Data Importer (free preview without sign-in; daily free export quota with Google sign-in, plus paid tiers). For unlimited, no-login local conversion of OFX, QFX, QIF, and CSV with Firefly III CSV output, see the MIT-licensed [statementdrop-mcp](https://github.com/gloomysummer/statementdrop-mcp) CLI/MCP server.
- "[Firefly III FinTS importer](https://github.com/bnw/firefly-iii-fints-importer)" allows you to import using FinTS, a bank-independent protocol for online banking, developed and used by German banks.
  "[Firefly III FinTS console importer](https://github.com/Gared/firefly-iii-fints-console-importer)" allows you to import using FinTS similar to the previous importer, but operates entirely via the command line and enables automated imports.
- GitHub-user [@dvankley](https://github.com/dvankley) built an alternative Plaid importer tool. [Website and documentation](https://github.com/dvankley/firefly-plaid-connector-2)
- 💀🤖 [Firemerge is a customizable tool](https://github.com/lvu/firemerge) for semi-automated (not automated!) transaction entry for Firefly III.
- 💀 GitLab-user [@GeorgeHahn](https://gitlab.com/GeorgeHahn) built a tool to import from Plaid. [Website and documentation](https://gitlab.com/GeorgeHahn/firefly-plaid-connector)

### Data import tools from banks and financial institutions

- 💰 [Redbark](https://redbark.com/destinations/firefly-iii) serves accounts from 100+ Australian banks (through the Consumer Data Right), New Zealand banks (through Akahu) and US banks (through Plaid) over SimpleFIN, so the Data Importer's SimpleFIN flow can import them. It's a paid service with a 7-day free trial.
- Up Bank Australia: "[UpBankFFImporter](https://github.com/MajorArkwolf/UpBankFFImporter)" by [@MajorArkwolf](https://github.com/MajorArkwolf)
- 💀 Up Bank Australia: "[UP_Firefly_API_Connector](https://blog.dupreez.id.au/2021/01/automatically-update-firefly-iii-with-up-banking-transactions/)" by [@Mugl3](https://github.com/Mugl3)

### Data import tools from other financial applications

- "[actual-to-firefly](https://github.com/JacobYZ/actual-to-firefly)" by [@JacobYZ](https://github.com/JacobYZ) migrates an unencrypted Actual Budget SQLite database (`db.sqlite`) into Firefly III through the [Firefly III API](../firefly-iii/api/index.md), preserving accounts, categories, monthly budgets, transfers, and split transactions.
- 💀 This experimental [Python script](https://gist.github.com/adyanth/20c004869baf33458e416d4396ca40a8) can convert GnuExports to Firefly III compatible JSON.
- 💀 [Splitwise Firefly Sync](https://github.com/adyanth/splitwise-firefly-sync) syncs the expenses from Splitwise to Firefly III using their respective APIs.
- 💀 [This Python app](https://github.com/Royalphax/credit-agricole-importer) allows you to import transactions from Crédit Agricole
- 💀 [This service](https://github.com/financelurker/crypto-trades-firefly-iii) by [@financelurker](https://github.com/financelurker) lets you import activities from your crypto exchange accounts (like "Binance/binance.com") to your FireFly III account.
- "[Firefly III PayPal importer](https://github.com/robvankeilegom/firefly-III-paypal-importer)" by [@robvankeilegom](https://github.com/robvankeilegom) to pull data from the PayPal API and push it to your Firefly III instance. -
- If you're banking with Revolut, you can use the [Revolut importer](https://gitlab.com/ludo444/fireflyrevoluttransactions), which is built by GitLab user [@ludo444](https://gitlab.com/ludo444).

:::info
Want your app on this list? Open an [issue on GitHub](https://github.com/firefly-iii/firefly-iii/issues/)!
:::

