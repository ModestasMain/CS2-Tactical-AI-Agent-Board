# CS2 Tactical AI Agent Board

A dashboard for AI agents that looks like a Counter-Strike 2 spectator overlay. Eight agents work around a live radar, each with its own task, model, confidence and bomb-timer fuse. It is one HTML file with no dependencies, and every agent is simulated in your browser.

![Eight agent cards around a radar map during a round](board.jpg)

[Open the live version](https://claude.ai/artifact/AKUPCoirSNk8xnFhPiYApD)

## Run it

Download `index.html` and open it in a browser. There is nothing to install or build.

## What you can do

- Press **Deploy Round** to start all eight agents, one after another. Every call has a time limit, shown as a burning fuse.
- Click a card, or its marker on the radar, to see the agent's task, reports, confidence over time and the exact request it sends.
- Drag cards into a new order.
- Switch one agent to Claude, GPT, Grok or Gemini, or move the whole squad at once.
- Choose the call for the next round, or write your own.

Keys: 1 to 8 open an agent, D deploys, Esc closes. The board remembers your order, models and call in your browser.

## Connect real models

All model calls go through one function, `fetchCompletion()`, near the top of the script. Set `ENDPOINT` to a route on your own server:

```js
const ENDPOINT = "/api/agent";
```

The board sends a POST for every call and expects the same answer shape for every provider:

```
request    { provider, agent, system, prompt, seconds }
response   { "text": "one short sentence", "confidence": 0 to 100 }
```

Keep API keys on your server, never in this file: anyone who opens the page can read it. The live version above blocks outside calls, so host the file yourself for this.

## Credits

The text font is a subset of [Saira](https://github.com/Omnibus-Type/Saira), used under the [SIL Open Font License 1.1](licenses/Saira-OFL.txt). The icons, map and timer font were drawn for this project.

Fan-made. Not affiliated with Valve or the model providers.
