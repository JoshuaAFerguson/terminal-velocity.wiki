# Getting Started with Terminal Velocity

Welcome, pilot! This guide will help you get Terminal Velocity up and running and teach you the basics of gameplay.

## Table of Contents
- [Installation](#installation)
- [Connecting to a Server](#connecting-to-a-server)
- [First Time Setup](#first-time-setup)
- [Basic Controls](#basic-controls)
- [Your First Steps](#your-first-steps)
- [Next Steps](#next-steps)

---

## Installation

### Quick Start (Docker - Recommended)

The easiest way to get started is with Docker:

```bash
# Clone repository
git clone https://github.com/JoshuaAFerguson/terminal-velocity.git
cd terminal-velocity

# Configure environment
cp .env.example .env
# Edit .env and set DB_PASSWORD

# Start the stack
docker compose up -d

# Connect to game
ssh -p 2222 username@localhost
```

### Manual Installation

#### Prerequisites
- **Go 1.23+** - [Install Go](https://golang.org/doc/install)
- **PostgreSQL 14+** - For persistent universe (optional for testing)
- **Git** - For cloning the repository
- **Make** - For using Makefile commands (optional)

#### Step 1: Install Go

**On Ubuntu/Debian:**
```bash
wget https://go.dev/dl/go1.23.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.23.0.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
```

**On macOS (with Homebrew):**
```bash
brew install go
```

**Verify installation:**
```bash
go version
```

#### Step 2: Clone Repository

```bash
git clone https://github.com/JoshuaAFerguson/terminal-velocity.git
cd terminal-velocity
```

#### Step 3: Install Dependencies

```bash
go mod download
```

#### Step 4: Set Up Database (Optional)

For full features, set up PostgreSQL:

```bash
# Install PostgreSQL
sudo apt update && sudo apt install postgresql postgresql-contrib

# Create database
sudo -u postgres psql
CREATE DATABASE terminal_velocity;
CREATE USER terminal_velocity WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE terminal_velocity TO terminal_velocity;
\q

# Initialize schema
psql -U postgres -d terminal_velocity -f scripts/schema.sql
```

#### Step 5: Configure Server

```bash
cp configs/config.example.yaml configs/config.yaml
# Edit configs/config.yaml with your settings
```

Key configuration options:
```yaml
server:
  port: 2222              # SSH port
  max_players: 100        # Max concurrent players

game:
  starting_credits: 10000 # Starting money
  num_systems: 100        # Universe size
  enable_pvp: true        # Enable player combat

database:
  url: "postgres://terminal_velocity:password@localhost:5432/terminal_velocity?sslmode=disable"
```

#### Step 6: Run Server

```bash
# Using Make
make run

# Or directly
go run cmd/server/main.go
```

The server will start on port 2222.

---

## Connecting to a Server

### Using SSH Client

Connect to any Terminal Velocity server using SSH:

```bash
ssh -p 2222 username@server-address
```

**Examples:**
```bash
# Local server
ssh -p 2222 player@localhost

# Remote server
ssh -p 2222 player@game.example.com

# With specific username
ssh -p 2222 john@localhost
```

### First Connection

When connecting for the first time:
1. You'll see a welcome screen
2. Choose "Register New Account" if you don't have one
3. Or "Login" if you already have an account

---

## First Time Setup

### Account Registration

When you first connect, you'll go through the registration process:

1. **Welcome Screen**: Shows game information and options
2. **Username**: Choose a unique username (3-20 characters)
3. **Password**: Set a secure password (minimum 8 characters)
4. **Email** (optional): For account recovery
5. **Starting System**: Choose your starting location

**Tips for registration:**
- Choose a memorable username (you can't change it later)
- Use a strong password
- Starting system doesn't matter much - you can travel anywhere

### Interactive Tutorial

After registration, you'll be guided through an interactive tutorial covering:

1. **Basic Navigation** - Moving around the UI
2. **Trading Fundamentals** - Your first trade
3. **Ship Management** - Understanding your ship
4. **Combat Basics** - How to fight
5. **Mission System** - Accepting missions
6. **Multiplayer Features** - Chat and social
7. **Advanced Features** - Settings, quests, events

**You can skip the tutorial anytime**, but we recommend completing it for the best experience.

---

## Basic Controls

### Navigation

Terminal Velocity uses keyboard navigation:

| Key | Action |
|-----|--------|
| **Arrow Keys** | Navigate menus |
| **Enter** | Select/Confirm |
| **Esc** | Go back/Cancel |
| **Tab** | Switch between sections |
| **?** | Help (context-sensitive) |
| **q** | Quit current screen |

### Main Menu Options

After logging in, you'll see the main menu with these options:

1. **Navigation** - Travel between star systems
2. **Market** - Buy and sell commodities
3. **Shipyard** - Purchase and upgrade ships
4. **Outfitter** - Install weapons and equipment
5. **Missions** - Accept and track missions
6. **Quests** - View active quests and storylines
7. **Events** - Participate in server-wide events
8. **Chat** - Multiplayer communication
9. **Faction** - Player faction management
10. **Stats** - View your statistics and achievements
11. **Settings** - Configure preferences
12. **Help** - In-game help system
13. **Logout** - Exit the game

### Common Commands

While playing:
- **`/help`** - Show help
- **`/chat [message]`** - Send global chat
- **`/whisper [player] [message]`** - Private message
- **`/status`** - Show your status
- **`/location`** - Show your current location

---

## Your First Steps

### Step 1: Explore the Main Menu

Take a moment to explore the main menu. Press Enter on different options to see what they do. Don't worry - you can always go back with Esc.

### Step 2: Check Your Ship

Select **Ship Info** from the main menu to see your starting ship:

**Your Starting Ship:**
- **Type**: Shuttle
- **Value**: 25,000 credits
- **Cargo Space**: 20 units
- **Hull**: 100 HP
- **Shields**: 50 HP
- **Fuel**: 100 units

**Starting Credits**: 10,000 credits

This is enough to start trading!

### Step 3: Make Your First Trade

Let's make some money! See our detailed [Trading Guide](Trading-Guide) for strategies, but here's a quick start:

1. **Go to Market** - Select "Market" from main menu
2. **Check Prices** - Look for cheap commodities (Food, Water, Textiles)
3. **Buy Cargo** - Purchase what you can afford (leave room for profit!)
4. **Navigate to Another System** - Select "Navigation" from main menu
5. **Jump to High-Tech System** - Look for tech level 6+ systems
6. **Sell Cargo** - Go to Market and sell for profit!

**Example First Trade:**
- Buy 20 units of Food at 50 cr/unit = 1,000 cr
- Travel to high-tech system (500 cr fuel cost)
- Sell Food at 100 cr/unit = 2,000 cr
- **Profit**: 500 cr (50% ROI)

### Step 4: Upgrade Your Ship

After a few successful trades:

1. Save up 50,000 credits
2. Visit the **Shipyard**
3. Upgrade to a **Courier** (40 cargo space)
4. Trade-in your Shuttle for 70% value discount
5. Now you can haul more cargo = more profit!

### Step 5: Try Combat (Optional)

When you're ready for action:

1. Accept a combat mission from the **Mission Board**
2. Navigate to the target system
3. Engage the enemy
4. Use turn-based tactical combat
5. Collect loot and bounties!

See the [Combat Guide](Combat-Guide) for detailed tactics.

### Step 6: Join the Community

Terminal Velocity is multiplayer! Connect with other players:

1. Open **Chat** menu
2. Say hello in global chat
3. Join or create a **Faction**
4. Participate in **Dynamic Events**
5. Trade with other players
6. Compete on **Leaderboards**

---

## Next Steps

Now that you're set up, explore these guides:

### Essential Guides
- **[Gameplay Guide](Gameplay-Guide)** - Core mechanics and systems
- **[Trading Guide](Trading-Guide)** - Master the economy
- **[Combat Guide](Combat-Guide)** - Tactical combat strategies
- **[Ship Guide](Ship-Guide)** - Ship types and progression

### Advanced Topics
- **[Quests & Missions](Quests-and-Missions)** - Story content
- **[Multiplayer Guide](Multiplayer-Guide)** - Factions, PvP, trading
- **[Server Administration](Server-Administration)** - Run your own server

### Reference
- **[Commands Reference](Commands-Reference)** - All commands
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** - UI navigation
- **[FAQ](FAQ)** - Common questions
- **[Troubleshooting](Troubleshooting)** - Problem solving

---

## Quick Tips for New Players

### Economy Tips
- **Start small**: Don't invest all your credits in one trade
- **Tech level matters**: High-tech systems pay more for low-tech goods
- **Leave fuel money**: Always keep 500-1000 cr for fuel
- **Diversify**: Don't rely on one commodity

### Combat Tips
- **Start easy**: Accept Easy difficulty missions first
- **Upgrade weapons**: Visit Outfitter before major combat
- **Use tactics**: Position matters in turn-based combat
- **Retreat option**: You can always run away if outmatched

### Progression Tips
- **Follow quests**: Main quests teach mechanics and give rewards
- **Join events**: Dynamic events give bonus rewards
- **Join a faction**: Multiplayer factions provide support
- **Track achievements**: Achievements give direction and rewards

### Social Tips
- **Be friendly**: The community is helpful
- **Ask questions**: Use global chat for help
- **Join a faction**: Team play is more fun
- **Trade fairly**: Build a good reputation

---

## Troubleshooting

### Can't Connect
- **Check port**: Server runs on port 2222 by default
- **Check firewall**: Ensure port 2222 is open
- **Check server status**: Is the server running?

### Game Crashed
- **Auto-save**: Game auto-saves every 30 seconds
- **Reconnect**: Just reconnect - your progress is saved
- **Report bugs**: Use GitHub Issues

### Performance Issues
- **Terminal size**: Ensure terminal is at least 80x24
- **SSH quality**: Poor connection may cause lag
- **Server load**: High player count may slow server

For more help, see [Troubleshooting](Troubleshooting) or ask in the community!

---

## Getting Help

### In-Game Help
- Press **`?`** for context-sensitive help
- Select **Help** from main menu
- Use tutorial system (can be restarted anytime)

### Community Help
- **Global Chat**: Ask other players
- **GitHub Discussions**: https://github.com/JoshuaAFerguson/terminal-velocity/discussions
- **GitHub Issues**: For bugs and problems

### Documentation
- **[FAQ](FAQ)** - Common questions
- **[Gameplay Guide](Gameplay-Guide)** - Detailed mechanics
- **[Commands Reference](Commands-Reference)** - All commands

---

**Welcome aboard, Commander! The galaxy awaits!** 🚀

*Next: [Gameplay Guide](Gameplay-Guide) - Learn the core mechanics*
