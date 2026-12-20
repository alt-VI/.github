# Hi there! 👋

## alt:VI Launcher
The alt:VI Launcher is where everything comes together. It handles launching the game and connecting the different parts of the project.
For emulation, it uses [Vodka](https://github.com/skuza-oss/vodka), along with a custom fork of SixM and [VI:MP](https://github.com/VI-MP/VI-MP) for the multiplayer side of things.

## alt:VI Server

The alt:VI Server is based on VI:MP, with some parts of SixM integrated into it. It handles multiplayer connections and lets players join community-hosted servers.
There aren't any official servers at the moment, but you're free to host your own and get it listed on our masterlist:

**masterlist.altvi.dpdns.org**

To add your server, put these lines in your server configuration:

```ini
sv_master = 1
sv_masterUrl = "masterlist.altvi.dpdns.org/heartbeat"
```

That's it. Once the server starts, it will register itself with the masterlist using your network's public IP, making it visible to other players.
