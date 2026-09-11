**Create: Modellers Dream** is a NeoForge addon for the Create mod that adds smart train dispatch and control. Instead of manually programming complex schedules, players can use the **Dispatcher Table** and **Track Connectors** to wirelessly select trains and route them between named stations.

### Core Design Philosophy

- **No custom pathfinding** — reuses Create's native signal system for collision avoidance
- **No mixins required** — pure event-based integration with Create's schedule API
- **Wireless routing** — frequency-based network linking (Train Connector network IDs)
- **Live schedule mutation** — append destinations to active trains without resetting progress

### Requirements

- Minecraft 1.21.1
- NeoForge 54.2.0+
- Create mod 6.0.10 or later
