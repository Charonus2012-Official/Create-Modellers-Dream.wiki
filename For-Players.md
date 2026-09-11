## Blocks

#### Track Connector
Marks a station or connection point on your rail network. Place it on or adjacent to a rail block.

**Placing (Two-Click System):**
1. **First click** — click on a rail block (the connection point)
2. **Second click** — click on an adjacent block (any block, defines connection orientation)
3. A connection icon appears on the rail to show the link is active

**How it Works:**
- All Track Connectors sharing the same frequency form a **network**
- The network's frequency defines which Dispatcher Table can control it
- When you dispatch from a Dispatcher Table, it queries all stations reachable from that network's graph
- Create's signal system automatically handles collision avoidance

#### Dispatcher Table
The control center for train routing. Place it anywhere (not on track). Right-click to open a GUI where you can:
- **Select a train** from a dropdown of all loaded trains in the world
- **Direct Route** — wipe the train's schedule and send it to a single station
- **Append Route** — add a station to the end of the train's current schedule (if running)

**Placing & Linking**
- Craft with crafting recipe or find in creative tab
- Right-click with it the Track Connector to link to a network and place
- Wrench to rotate facing direction (cosmetic)

## Workflow

1. **Build track** — standard Create railway with signals (optional but recommended for safety)
2. **Place stations** — use Create's Station blocks at key locations
3. **Place Track Connectors** — click on a rail at each station
4. **Place Dispatcher Table** — anywhere in your base
5. **Link Dispatcher to network** — right-click with Track Communicator
6. **Dispatch trains** — select train, choose destination, press "Direct Route" or "Append Route"

## Tips

- **Trains need conductors** — seat a conductor with an empty schedule in forward or backward position before dispatching
- **Multiple trains at once** — each Dispatcher Table can send different trains to different places simultaneously
- **Append vs Direct** — use Append to chain destinations; Direct Route resets and starts fresh
- **Signal blocks are your friend** — use them to prevent collisions on shared single-track sections
- **Frequency matching** — all Track Connectors on the same frequency form one network; use different frequencies to split networks

