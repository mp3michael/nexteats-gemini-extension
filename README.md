# NextEats for Gemini CLI

Adds the NextEats restaurant, menu, dish, event and date-idea tools to Gemini CLI. No account or API key for NextEats.

## Install

    gemini extensions install https://github.com/mp3michael/nexteats-gemini-extension

Then restart Gemini CLI. If Gemini CLI asks whether to trust the extension, say yes so it can load the NextEats server.

## Or add the server by hand (any Gemini CLI)

Add to `~/.gemini/settings.json`:

    {
      "mcpServers": {
        "nexteats": { "httpUrl": "https://connect.nexteats.cc/mcp" }
      }
    }

(`httpUrl` is the Streamable HTTP transport. `url` would select the older SSE transport, which this server does not use.)

## Try it

    gemini
    > Where can I get great birria in San Diego?
    > /nexteats:dinner cheap family dinner near Austin, TX
    > /nexteats:date 3 date ideas for $150 this coming Friday in Dallas, TX

Privacy: https://connect.nexteats.cc/privacy  Terms: https://connect.nexteats.cc/terms  Support: support@nexteats.cc
