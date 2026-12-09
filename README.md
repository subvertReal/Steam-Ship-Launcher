# Please Note
This project is a WIP. At this time, there isn't even a runnable build.
# Project Goal
- Launcher on desktop mode of SteamOs (or it's forks) that fully navigable using a controller
- Run an app either on desktop mode or use a systemd service to launch gamescope mode and immediately run the previously selected app (maybe go back to desktop mode once app has closed?)
- UI to be customizable via community css plugins?

# FAQ
## Why not use Decky?
Decky loader, while bringing pretty much exactly what I want from SteamOS's Gamescope mode, can easily break and has tended to break a lot with Gamescope UI updates, due to the nature of it being a UI hack. It can also take some time to fix when it breaks. Since version 3.3.0, Decky loader also updated some of its bundled runtime versions which now utilize newer CPU instructions, causing it to crash instantly on CPUs that don't support said CPU instructions (ie; my i7-4820k 😔).
## Why not use an Existing Launcher?
Existing launchers like Pegasus Frontend and ES-DE are cool, but I've found them have a lot more manual setup, and more so exist as desktop only launchers. You could add it to Steam as a shortcut, but I want more 🤷.
## Why not use Vanilla SteamOS Gamescope as is?
Vanilla SteamOS Gamescope is nice, but I wish that it could feel *more* at home, which Decky Loader was succeeding in before 3.3.0 :(
## LLM contributions?
ATM not accepted, but might in the future. If they are allowed in the future, AI slop contributions will be rejected. I'm trying to make a launcher, I myself will also use while also at the same time polish on my C++ knowledge, learn QT and system. Accepting AI slop contributions will make understanding and maintaining the project a lot more annoying.
# Planned Tech Stack (Mostly for my own reference)
C++20, Qt 6.12.1, CMake, systemd service. Though, its been a hot moment since I've done C++, and I've never used QT or messed with systemd services much. While I will be developing this with a Bazzite first focus, it should still run normally on other Distros that have gamescope compositor. Feel free to open an issue if theres issues.
# Disclaimer
Steam Ship Launcher is not affiliated with, endorsed by, or sponsored by Valve Corporation/Valve Software. All trademarks such as Steam, SteamOS, Steam Deck, Steam Machine, etc; belong to their respective owners. Neither I nor any contributors to this project assume responsibility for any damages or issues for using this software. Please use at your own risk.
