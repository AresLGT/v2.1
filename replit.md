# Telegram Taxi Bot

## Overview
This is a Telegram bot-based taxi/service ordering application built with Node.js, Express, and the Telegram Bot API. The application provides a complete ecosystem for managing taxi and delivery services with real-time order matching between clients and drivers.

## Project Structure
- `server.js` - Main Express server with Telegram bot integration
- `client.html` - Client interface for ordering services
- `driver.html` - Driver interface for accepting orders
- `db.json` - JSON-based user database
- `alert.mp3` - Sound notification for new orders (drivers)
- `success.mp3` - Sound notification for successful order (clients)

## Features
- **Multiple Service Types**: Taxi, Cargo/Freight, Courier, Tow Truck
- **Role-based System**: Admin, Approved Drivers, Pending Drivers, Clients
- **Real-time Order Management**: Live order feed for drivers
- **In-app Chat**: Direct messaging between clients and drivers
- **Driver Approval System**: Admin can approve/reject driver applications
- **Telegram Web App**: Embedded web interfaces within Telegram

## Technology Stack
- Node.js with Express
- Telegram Bot API (node-telegram-bot-api)
- Vanilla JavaScript (client-side)
- JSON file-based database
- CORS enabled for cross-origin requests

## Configuration
The application uses environment variables for configuration:
- `TELEGRAM_BOT_TOKEN` - **Required** Your Telegram bot token from BotFather (bot features disabled without this)
- `ADMIN_ID` - Telegram user ID of the admin (defaults to 7677921905)
- `REPLIT_DEV_DOMAIN` - Automatically set by Replit for the web app URL

**Note**: The application will start successfully without a bot token, but Telegram bot features will be disabled. The web interfaces (client and driver portals) will still work for testing purposes.

## Setup Instructions
1. Get a Telegram bot token from [@BotFather](https://t.me/botfather)
2. Add your bot token to Replit Secrets as `TELEGRAM_BOT_TOKEN`
3. (Optional) Add your Telegram user ID as `ADMIN_ID` in Replit Secrets
4. The application will automatically run on port 5000
5. Start chatting with your bot in Telegram using `/start`

## Bot Commands
- `/start` - Initialize the bot and show available options
- `/app` - Open the web app interface
- `/register_driver` - Apply to become a driver
- `/drivers` - (Admin only) List all approved drivers
- `/setname ID NAME` - (Admin only) Set custom name for a driver

## User Roles
- **Client**: Default role, can order services
- **Driver (Pending)**: Applied to be a driver, awaiting approval
- **Driver (Approved)**: Can accept and fulfill orders
- **Admin**: Full access, can approve drivers and manage users

## Recent Changes (November 18, 2025)
- Configured for Replit environment
- Updated to use environment variables for configuration
- Set port to 5000 for Replit frontend
- Added cache control headers for proper iframe preview
- Converted to Unix line endings
- Removed duplicate bot.js file
- Added .gitignore for Node.js project

## Architecture Notes
- The application uses a JSON file for data persistence (db.json)
- Orders are stored in-memory and reset on server restart
- Telegram bot polling is used for receiving updates
- Static files are served from the root directory
- CORS is enabled to allow cross-origin requests
