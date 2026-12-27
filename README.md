# AIPlayer companion (Fabric 1.20.1 / 1.21.1)

## Build with GitHub Actions (works from a phone)
1. Create a new GitHub repository.
2. Upload aiplayer-src.zip to the repository root (Add file > Upload files).
3. Add file > Create new file, name it .github/workflows/build.yml, paste build.yml, commit.
4. Open the Actions tab, wait for "build" to finish, open the run.
5. Under Artifacts download aiplayer-1.20.1 or aiplayer-1.21.1 and unzip it.
   Use the jar WITHOUT "-sources" in its name.

## Build on a PC
Install JDK 21 and Gradle 8.12, then in this folder:

    gradle build -Pmc=1.20.1
    (copy the jar out of build/libs, the next build may sit beside it)
    gradle build -Pmc=1.21.1

## Install (PojavLauncher / Zalith)
1. Install Fabric Loader (0.16.14 or newer) for your Minecraft version.
2. Put BOTH Fabric API and the aiplayer jar in that instance's mods folder.
3. 4 GB phone: give the game about 1200-1600 MB, render distance 4-6.

## In-game
!ai spawn, follow, mine wood, protect, attack, stop, give, status, remove, reload (cheats/op)
Anything else after !ai goes to the cloud LLM, if enabled.

## Cloud LLM (off by default)
Edit config/aiplayer.json (created on first launch), then !ai reload or restart.

    { "provider": "gemini", "apiKey": "YOUR_KEY", "model": "gemini-3.5-flash-lite", "customUrl": "" }

For your own server use "provider": "custom". It receives
    POST {"message": "...", "state": "IDLE", "health": 20, "logs": 0}
(with "Authorization: Bearer <apiKey>" if set) and must answer
    {"reply": "...", "action": "follow|wood|protect|attack|stop|none"}

The key is stored as plain text: never share that file or commit it.

## Limits
- It is a custom mob with a player model and Steve skin, not a real player:
  it does not load chunks and does not appear in the tab list.
- It chops only trees with natural leaves, within 10 blocks, and holds about 64 logs.
- It ignores creepers. Its chopping ignores the mobGriefing rule and claim mods.
- After changing dimension, use !ai spawn. If the old body was in unloaded
  chunks, the logs it carried are lost.
