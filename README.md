# lokalise skills

A collection of Agent Skills for the [Lokalise CLI v2](https://github.com/lokalise/lokalise-cli-2-go) (`lokalise2`), covering file sync, key management, project administration, and language/contributor workflows for iOS, Android, and generic projects.

> Community-maintained. Not affiliated with or endorsed by Lokalise.

## Available Skills

### lokalise

A comprehensive skill for managing localization workflows via the `lokalise2` CLI.

**Use when:**
- You need to download translation files from Lokalise into your project
- You want to upload updated source strings or translations to Lokalise
- You need to manage translation keys (create, update, delete, list)
- You want to add or remove languages in a Lokalise project
- You need to manage contributors and their permissions
- You're working on an iOS project and need to sync `.strings` or XLIFF files
- You're working on an Android project and need to sync `strings.xml` resources
- You want to work with Lokalise branches for feature-isolated translation workflows

## Installation

```bash
npx skills add cbarbera80/lokalise-skills
```

Or install a specific skill:

```bash
npx skills add cbarbera80/lokalise-skills --skill lokalise
```

## Prerequisites

- A [Lokalise](https://lokalise.com) account with an API token
- `$LOKALISE_TOKEN` environment variable set (the skill will remind you if missing)
- `lokalise2` CLI — the skill installs it automatically if not found

```bash
export LOKALISE_TOKEN=your_api_token_here
```

## Usage

Once installed, describe your localization task in natural language and the agent will use the skill automatically. Examples:

- *"Download all translations from my Lokalise project abc123 as JSON into ./locales"*
- *"Upload the English strings file to Lokalise for my iOS project"*
- *"Add Italian and Spanish to my Lokalise project"*
- *"List all keys in my Lokalise project and show which ones are missing translations"*
- *"Upload Android strings.xml for Italian on the feature/v2 branch"*
- *"Add a new contributor to my Lokalise project with write access for French"*

## Skill Structure

```
skills/
└── lokalise/
    └── SKILL.md    # Agent instructions
```

## License

MIT
