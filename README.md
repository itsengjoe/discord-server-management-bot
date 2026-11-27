# Discord Server Management Bot

A multifunctional Discord bot designed to help communities manage their servers, moderate members, organize staff activities, provide utility features, and improve the overall server experience. The bot combines moderation tools, server configuration, community utilities, an economy system, application management, and customizable features into a single platform.

## Features

### 🛡️ Moderation System
Provides staff with tools to manage server members and maintain order, including:
- Warning members and managing their warning history.
- Removing individual warnings using unique warning IDs.
- Temporarily restricting members through timeouts.
- Banning and unbanning members.
- Clearing messages to help manage spam and clutter.
- Locking and unlocking channels.
- Tracking moderation actions and recording reasons.
- Automatically handling the expiration of timed moderation actions.
- Logging moderation actions for staff review.

### ⚙️ Server Configuration
Server administrators can configure the bot through an interactive settings interface, allowing them to:
- Change the server's bot language.
- Select a dedicated moderation/logging channel.
- Assign staff roles.
- Assign roles authorized to perform ban-related actions.
- Customize server-specific bot behavior.

### 🌍 Multilingual Support
The bot includes a localization system designed to support multiple languages, currently configured around English and Arabic.

Server-specific language settings allow communities to choose their preferred language, while the localization system includes fallback handling for missing translations.

### 🔎 Community Search Tools
Includes utilities for discovering and sharing community resources:

- **Tag Search:** Find servers using registered tags and retrieve their associated invite links.
- **Project Search:** Search for registered projects and retrieve their associated links and additional information.

Results can be delivered privately through Discord DMs to keep the experience organized.

### 💰 Vexa Coin Economy
A built-in virtual currency system designed to encourage community engagement.

Users can:
- Check their own balance or another user's balance.
- Claim daily rewards.
- Transfer coins to other users.
- View transaction history.
- Explore the server's currency leaderboard.
- Use convenient aliases for common economy commands.

The system also includes transfer confirmation mechanisms, cooldowns, transaction tracking, and restrictions designed to help reduce abuse.

### 🎫 Application System
Designed to support server applications and recruitment workflows, allowing communities to manage application-related interactions and responses.

### 🎭 Role Management
Includes an auto-role system designed to automate role assignment and simplify member onboarding.

### ⌨️ Custom Staff Shortcuts
Server administrators can create custom text shortcuts for moderation commands, making frequently used staff actions quicker and easier to access.

Shortcuts can be added, removed, and viewed through dedicated commands.

### 📢 Advertisement System
Includes a configurable advertisement system with features such as:
- Managing advertisements through bot-owner commands.
- Setting the number of times an advertisement can be displayed.
- Tracking advertisement views.
- Removing advertisements.
- Configuring advertisement display timing.
- Randomly selecting eligible advertisements for display.

### 👑 Bot Owner Management
Includes dedicated owner-only tools for managing the bot's global configuration and community resources, including:
- Setting or removing the support server link.
- Adding, updating, and removing searchable server tags.
- Adding, updating, and removing project links.
- Managing advertisement campaigns.
- Adjusting economy balances.
- Configuring restrictions for newly created Discord accounts.

### 📋 Help & Command Organization
Provides an organized help interface that groups commands into categories, helping users and staff quickly discover the bot's available functionality.

## Technical Overview

- **Language:** Python
- **Framework:** discord.py
- **Command System:** Discord Slash Commands and custom text-based commands/aliases
- **Data Storage:** JSON files
- **Localization:** JSON-based translation system
- **Interactive UI:** Discord buttons, dropdown menus, and interactive views
- **Asynchronous Processing:** asyncio-based tasks for scheduled actions and background functionality

The bot uses persistent JSON storage for server settings, moderation records, economy balances, transactions, tags, projects, advertisements, shortcuts, and timed actions.

---

⚠️ **Disclaimer:** This project is provided as-is. Although it has been developed as a complete project, some features may contain bugs, unexpected behavior, or compatibility issues depending on the Discord server configuration, permissions, or environment. It is not guaranteed to be 100% error-free or reliable, and users should test it carefully before deploying it in a production server.
