# Discord Bot

A well-structured Discord bot built with TypeScript and discord.js v14.

## Project Structure

```
discord-bot/
├── src/
│   ├── commands/          # Slash commands
│   │   ├── ping.ts
│   │   ├── server.ts
│   │   └── user.ts
│   ├── events/            # Event handlers
│   │   ├── ready.ts
│   │   └── interactionCreate.ts
│   ├── utils/             # Utility functions
│   ├── index.ts           # Main bot file
│   └── deploy-commands.ts # Command deployment script
├── config/
│   └── config.ts          # Configuration file
├── .env.example           # Environment variables template
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

## Setup

1. Clone the repository and navigate to the project directory:
   ```bash
   cd discord-bot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```

4. Fill in your Discord bot credentials in the `.env` file:
   - `DISCORD_TOKEN`: Your bot token from Discord Developer Portal
   - `CLIENT_ID`: Your application's client ID
   - `GUILD_ID`: Your Discord server ID (for testing)

## Getting Bot Credentials

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application or select an existing one
3. Go to the "Bot" section and create a bot
4. Copy the bot token for `DISCORD_TOKEN`
5. Go to the "OAuth2" section and copy the Client ID for `CLIENT_ID`
6. Enable these Privileged Gateway Intents in the Bot section:
   - Server Members Intent
   - Message Content Intent

## Running the Bot

1. Build the TypeScript code:
   ```bash
   npm run build
   ```

2. Deploy slash commands to your server:
   ```bash
   npm run deploy
   ```

3. Start the bot:
   ```bash
   npm start
   ```

For development with auto-reload:
```bash
npm run dev
```

## Adding New Commands

1. Create a new file in `src/commands/` (e.g., `mycommand.ts`)
2. Use this template:

```typescript
import { ChatInputCommandInteraction, SlashCommandBuilder } from 'discord.js';

export default {
    data: new SlashCommandBuilder()
        .setName('mycommand')
        .setDescription('Description of my command'),

    async execute(interaction: ChatInputCommandInteraction) {
        await interaction.reply('Response here!');
    },
};
```

3. Run `npm run deploy` to register the new command
4. Restart the bot

## Adding New Events

1. Create a new file in `src/events/` (e.g., `messageCreate.ts`)
2. Use this template:

```typescript
import { Events, Message } from 'discord.js';

export default {
    name: Events.MessageCreate,
    once: false,

    async execute(message: Message) {
        // Event handler logic
    },
};
```

3. Restart the bot

## Available Scripts

- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Run the compiled bot
- `npm run dev` - Run the bot in development mode with ts-node
- `npm run deploy` - Deploy slash commands to Discord
- `npm run watch` - Watch for TypeScript changes and recompile

## Features

- TypeScript for type safety
- Slash command handler
- Event handler system
- Environment-based configuration
- Example commands (ping, server, user)
- Error handling

## License

ISC
