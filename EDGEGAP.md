# Megacity Metro on Edgegap dedicated servers and matchmaking

A fork of Unity's [Megacity Metro](https://github.com/Unity-Technologies/megacity-metro) (Netcode for Entities, up to 150 players) set up as an Edgegap sample. **Find Match** goes through the Edgegap matchmaker, which starts a dedicated server on Edgegap near the players. Players who search later join running servers through backfill, up to 150 per server. The server stops its own deployment when nobody is playing. Desktop clients can also connect to a server directly.

An Android APK builds with the same Find Match flow.

The game's netcode is unchanged. The Edgegap pieces are a few new files, plus small hooks in two upstream files:

| File | What it does |
|---|---|
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapEnvironment.cs` | Reads what Edgegap injects into a deployment, and the client's direct-connect target (`-edgegapConnect` / `EDGEGAP_CONNECT`) |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapServerLifecycleSystem.cs` | Server world, Edgegap only: stops the deployment when nobody joins or everyone has left |
| `Packages/manifest.json` | The [Edgegap Unity plugin](https://github.com/edgegap/buildtool-unity-plugin) (`com.edgegap.unity-servers-plugin`, `#3.2.2`, Editor only): builds, containerizes, uploads and deploys the server from **Tools → Edgegap Server Hosting**, with its own Dockerfile |
| `Assets/Edgegap/Editor/EdgegapPluginBuild.cs` | Runs the plugin's **Build server** from the command line |
| `Assets/Edgegap/Editor/EdgegapClientBuild.cs` | Command-line test clients (Windows, Android) |
| `.dockerignore` | Keeps the plugin's Docker context (the project root) to the server build, without debug symbols |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/SDK/Server/ServerManager.cs` | On Edgegap, skips Unity Gaming Services (UGS) sessions |
| `Assets/Scripts/Gameplay/Mix/UI/MonoBehaviours/Matchmaker/MatchMakingConnector.cs` | Find Match uses the Edgegap matchmaker; with a direct-connect target, connects straight to the server. Either way, skips UGS sign-in |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapMatchmakerSettings.cs`, `Assets/Resources/EdgegapMatchmakerSettings.asset` | Matchmaker URL, auth token, profile and backfill settings, shared by client and server |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapMatchmakerClient.cs` | Client: queues a solo ticket and returns the server's IP and port |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapBackfillSystem.cs` | Server world, matchmaker deployments only: keeps backfills open while seats are free |
| `Assets/Scripts/Gameplay/Mix/Multiplayer/Edgegap/EdgegapTicketRpc.cs` | Client sends its matchmaker ticket ID after connecting, so the server can track seats |
| `matchmaker-config.json` | Matchmaker configuration, created by the setup script through the API |
| `scripts/edgegap-setup.ps1`, `scripts/edgegap-setup.sh` | Registry push with short-lived credentials, app version, matchmaker and its URL + token, all through the Edgegap API |

The matchmaker client and server backfill use the [Edgegap Unity SDK](https://github.com/edgegap/edgegap-unity-sdk) (`com.edgegap.unity-sdk` 3.5.5, in `Packages/manifest.json`).

With an empty matchmaker URL in `EdgegapMatchmakerSettings`, outside an Edgegap deployment (no `ARBITRIUM_REQUEST_ID`), and without a direct-connect target, the game behaves exactly like upstream.

## Prerequisites

- Unity `6000.1.0f1` with the **Linux Build Support (IL2CPP)**, **Linux Build Support (Mono)** and **Linux Dedicated Server Build Support** modules, plus the module for your client platform (Windows Build Support (IL2CPP) for the tested client).
- Docker Desktop, running, and an [Edgegap account](https://app.edgegap.com).
- Git LFS: the project is about 415 MB of LFS content.

## 1. Build the server

**In the Editor:** **Tools → Edgegap Server Hosting** → **Sign in with Edgegap** (or paste a token, then **Validate**) → **Build server**. The plugin switches to Linux with the Dedicated Server subtarget before building.

**From the command line** (project closed in the Editor), from the project root:

```bash
Unity -batchmode -buildTarget Linux64 -standaloneBuildSubtarget Server -projectPath . -executeMethod EdgegapPluginBuild.BuildServer -logFile build.log
```

Keep `-buildTarget Linux64 -standaloneBuildSubtarget Server`. Without them the Entities content build fails with `Unable to build with the current configuration`.

The output goes to `Builds/EdgegapServer/` (`ServerBuild`, `ServerBuild_Data`, `UnityPlayer.so`). The folder is about 3.4 GB, mostly Burst debug information and the IL2CPP backup folder. `.dockerignore` leaves out `*_BurstDebugInformation_DoNotShip` and `*_BackUpThisFolder_ButDontShipItWithYourGame`, so the image is about 537 MB.

## 2. Build the image and test it

In the plugin window:

1. **Containerize with Docker**: **Image Name** `megacity-metro`, **Image Tag** empty (the plugin uses the current UTC time), default Dockerfile.
2. **Test Your Server Locally**: **Optional Docker Run Parameters** `-p 7979:7979/udp -e UNITY_COMMANDLINE_ARGS="-port 7979"`, then **Deploy local container**. **Terminate** when done.

The server needs `-port 7979`: without it Megacity binds to `127.0.0.1`, which nothing outside the container can reach. The plugin's Dockerfile passes `$UNITY_COMMANDLINE_ARGS` to the server, so the port goes in that variable, here and on the app version.

## 3. Upload and create the app version (Edgegap API)

`scripts/edgegap-setup.ps1` (Windows) or `scripts/edgegap-setup.sh` (needs `jq`) pushes the image from step 2 and creates the app version through the Edgegap API:

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"   # dashboard: User Settings > Tokens
./scripts/edgegap-setup.ps1 -Image megacity-metro:<tag the plugin printed> -Only registry
```

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
./scripts/edgegap-setup.sh --image megacity-metro:<tag> --only registry
```

It creates your registry project (`POST /v3/container-registry`, idempotent), issues short-lived credentials, runs `docker login` + `docker push`, deletes the credentials, then creates the app `megacity-metro` and a version named after the UTC time (`YYYYMMDD-HHMM`, or `-Tag`) with:

- port `gameport` `7979` **UDP**,
- environment variable `UNITY_COMMANDLINE_ARGS` = `-port 7979`,
- 1 vCPU / 2 GB (tested; an idle server used about 18% CPU and 323 MB).

The same calls with curl, after `docker build` and with `$AUTH` set to your `token ...` value:

```bash
REG=$(curl -s -X POST https://api.edgegap.com/v3/container-registry -H "authorization: $AUTH")      # registry_host, project
CRED=$(curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "authorization: $AUTH" -H 'content-type: application/json' -d '{"label":"megacity"}')   # id, username, secret
echo "$CRED" | jq -r .secret | docker login registry.edgegap.com --username "$(echo "$CRED" | jq -r .username)" --password-stdin
docker tag megacity-metro:<tag> registry.edgegap.com/<project>/megacity-metro:<tag> && docker push registry.edgegap.com/<project>/megacity-metro:<tag>
curl -s -X DELETE "https://api.edgegap.com/v3/container-registry/short-lived-credentials/$(echo "$CRED" | jq -r .id)" -H "authorization: $AUTH"
curl -s -X POST https://api.edgegap.com/v1/app -H "authorization: $AUTH" -H 'content-type: application/json' -d '{"name":"megacity-metro","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/megacity-metro/version -H "authorization: $AUTH" -H 'content-type: application/json' -d '{"name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap","docker_image":"<project>/megacity-metro","docker_tag":"<tag>","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,"ports":[{"port":7979,"protocol":"UDP","to_check":true,"tls_upgrade":false,"name":"gameport"}],"envs":[{"key":"UNITY_COMMANDLINE_ARGS","value":"-port 7979","is_hidden":false}]}'
```

The plugin's **Upload to Edgegap** button and the dashboard's version form do the same from the Editor.

For later builds, **Rebuild from Source** builds and containerizes in one click; run the script again with the new image.

## 4. Deploy and connect a desktop client

Deploy the version with **Deploy to cloud** in the plugin, or with `POST /v2/deployments` (`app_name`, `version_name`, `ip_list`). The server log shows `Running on Edgegap ... skipping UGS sessions`.

Start a desktop client with the deployment's host and **external** port (shown on the deployment page, it is not 7979):

```bash
<client executable> -edgegapConnect <host>:<external port>
```

or set `EDGEGAP_CONNECT=<host>:<external port>` before launching it. The host can be the deployment's IP or its FQDN (`<id>.pr.edgegap.net`); the client resolves it to IPv4. With a direct-connect target the client skips UGS sign-in, so it needs no UGS project. The Find Match button and the batch-mode auto-matchmake flow both connect to that target.

The server logs `[Edgegap] Connected players: 1` when the client joins.

## 5. Create the matchmaker (Edgegap API)

`matchmaker-config.json` holds profile `metro`: one team of 2 to 150 players. Two players searching together get one server as soon as they are matched, and a lone player gets one after about 20 s (tickets expire after 30 s). That suits testing; raise the minimum for real matches.

The setup script creates a free matchmaker from that file (`POST /v3/managed-services/matchmaking/instances`, `tier: free`), points its profile at your app version, starts it, reads its URL and token (`GET .../{id}/access`), and sets them as `EDGEGAP_MM_URL`, `EDGEGAP_MM_TOKEN` and `EDGEGAP_MM_PROFILE` on the app version so the server can open backfills. Run it after step 3 with the version you pushed:

```powershell
./scripts/edgegap-setup.ps1 -Only matchmaker -Tag <version>
```

```bash
./scripts/edgegap-setup.sh --only matchmaker --tag <version>
```

(Without `-Only`, one run does steps 3 and 5 together.) It prints the matchmaker URL and token, and writes them nowhere. The script reuses an instance with the same name (`-Name`); `-Delete` stops and deletes it.

The curl calls behind it:

```bash
jq 'del(.version)|.profiles.metro.application.version="<version>"' matchmaker-config.json > /tmp/config.json
curl -s -X POST https://api.edgegap.com/v3/managed-services/matchmaking/instances -H "authorization: $AUTH" -H 'content-type: application/json' \
  -d "$(jq -n --slurpfile c /tmp/config.json '{name:"megacity-metro",config:$c[0],tier:"free",location:null,service_version:"3.3.3"}')"   # returns the instance id
curl -s -X POST  https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/start  -H "authorization: $AUTH"
curl -s          https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/access -H "authorization: $AUTH"   # url + token
```

Give the clients the URL and token: put them in `Assets/Resources/EdgegapMatchmakerSettings.asset` before building, or pass them at launch. The auth token belongs to the matchmaker and grants no access to your Edgegap account, so it is safe to ship in clients. (The dashboard's **Matchmaker → Create Matchmaker** does the same with `matchmaker-config.json` uploaded by hand.)

`-edgegapMatchmakerUrl`, `-edgegapMatchmakerToken` and `-edgegapMatchmakerProfile` (or `EDGEGAP_MM_URL`, `EDGEGAP_MM_TOKEN`, `EDGEGAP_MM_PROFILE`) override the asset at launch. On the free tier, the matchmaker shuts down 3 hours after each start; run the script again (or `POST .../{id}/start`) to start it again. Its URL and token stay the same.

Click **Find Match** in a client. Batch-mode clients (`-batchmode -nographics`) matchmake on their own. The status goes `Searching...`, `Match found, starting server...`, then the client connects.

## 6. Build the clients

Close the project in the Editor first, then run one of these from the project root:

| Client | Command | Output |
|---|---|---|
| Windows, quick test build (Mono, minutes) | `<Unity> -batchmode -quit -buildTarget Win64 -standaloneBuildSubtarget Player -projectPath . -executeMethod EdgegapClientBuild.Build -edgegapClientTarget win64 -edgegapClientMono -logFile client.log` | `Builds/Client/win64-mono/Game.exe` |
| Windows, project settings (IL2CPP Master, ~40 min, ~12 GB RAM at link) | same, without `-edgegapClientMono` | `Builds/Client/win64/Game.exe` |
| Android (IL2CPP, ARM64) | `<Unity> -batchmode -quit -buildTarget Android -projectPath . -executeMethod EdgegapClientBuild.Build -edgegapClientTarget android -logFile android.log` | `Builds/Client/android/MegacityMetro.apk` |
| Android for the emulator (ARM64 + x86_64) | same, plus `-edgegapAndroidX86_64` | `Builds/Client/android/MegacityMetro-arm64-x86_64.apk` |

Android needs the **Android Build Support** module with its SDK, NDK and OpenJDK. The APK is signed with Unity's debug key, so it installs by sideloading (`adb install`, or copying it to the phone and allowing installs from unknown sources); use your own keystore and an App Bundle for a store build. Mobile release builds hide the Connect option, so phones always use Find Match.

The Android build uses Vulkan, with OpenGL ES 3.1 as a fallback (Player settings, **Require ES3.1**). Entities Graphics needs compute shaders, so devices with only OpenGL ES 3.0 can't run it.

### Run it in the Android Emulator

The emulator can stand in for a phone on a PC with a dedicated GPU. Use an x86_64 system image and the `-edgegapAndroidX86_64` APK, which runs natively there instead of through ARM translation.

1. Install the emulator and an image, for example with the SDK manager from Unity's Android module (it asks you to accept the Android SDK licences): `sdkmanager --sdk_root=<sdk> emulator platform-tools "system-images;android-34;google_apis;x86_64"`, then create a virtual device (Android Studio's Device Manager, or `avdmanager`). 4 GB of RAM is enough.
2. Start it on the host GPU **with its Vulkan support turned off**: `emulator -avd <name> -gpu host -feature -Vulkan`. With software graphics, Unity can't start its graphics API; with the emulator's Vulkan, the emulator crashes ("bad color buffer handle") as soon as the game renders. With Vulkan off, the game uses the OpenGL ES fallback.
3. `adb install -r MegacityMetro-arm64-x86_64.apk`, open **Megacity Metro**, and decline the microphone prompt (Vivox voice chat, which the Edgegap path doesn't use). Then **Multiplayer → Find Match**.

## Test it yourself

1. Make sure the matchmaker is running (`GET /v3/managed-services/matchmaking/instances/<id>`; free tier: run the setup script again if it stopped).
2. Start a Windows client and click **Multiplayer**, then **Find Match**. A lone player gets a server after about 20 s; the first deployment needs about a minute more to load before the client connects.
3. On an Android phone (or the [emulator](#run-it-in-the-android-emulator)), install the APK, open it and click **Multiplayer → Find Match**. While the first match is running, the phone joins the same server through backfill.
4. The deployment (dashboard, or `GET /v1/deployments`) is tagged with the ticket IDs. Its log shows `[Edgegap] Connected players: N` and `Matched player connected` for each player.
5. Quit every client. The deployment stops itself about 60 s after the last player leaves.

## Backfill (join in progress)

A backfill is a ticket owned by a running server. When a newly queued player matches it, the matchmaker sends that player to this server instead of starting a new one. Every ticket carries a `backfill_group_size` attribute: clients send `["new", "1"]` ("a new match, or one seat on a running server"), and the server sends `["1"]`.

On matchmaker deployments, `EdgegapBackfillSystem`:

- reads the match from the `MM_*` variables and gives each matched player 60 s to connect,
- keeps up to 3 backfills open while seats are free (150 minus connected players minus players on the way). `EDGEGAP_MAX_PLAYERS` and `EDGEGAP_MAX_OPEN_BACKFILLS` on the app version change these limits,
- turns a matched backfill into a seat for the new player, then opens another backfill,
- matches connections to tickets with `EdgegapTicketRpc`, and frees a seat when its player leaves or never arrives,
- closes all backfills before the server stops itself.

Players who are matched but still connecting keep the server from self-stopping.

One known gap: if a deployment is stopped from outside (dashboard or API stop, or the max duration), the Unity player exits on SIGTERM without closing its backfills. Until they expire (`ticket_expiration_period`, 30 s), they can send a player to the stopped server. That player's connection times out, and the next Find Match works.

## Self-stop

Inside an Edgegap deployment, `EdgegapServerLifecycleSystem` stops the deployment through `ARBITRIUM_DELETE_URL`:

- 300 s after start if no player ever connected (`EDGEGAP_FIRST_PLAYER_TIMEOUT_S`),
- 60 s after the last player left (`EDGEGAP_EMPTY_TIMEOUT_S`).

Set either variable on the app version to change the timeout. If the stop request fails, or the URL or token is missing, the server quits instead. Server log lines start with `[Edgegap]`.

## Tested

2026-10-20, Unity 6000.1.0f1, app version with 1 vCPU / 2 GB and 7979/UDP:

- A Windows IL2CPP client started with `-batchmode -nographics -edgegapConnect <ip>:<port>` connected to the Edgegap deployment, and the server logged the player joining.
- Self-stop with no player: the deployment stopped at 1502 s with the timeout set to 1500 s.
- Self-stop when empty: the deployment stopped about 60 s after the client quit.

The Windows client is an IL2CPP Master build: it took about 40 minutes and the linker used about 12 GB of RAM.

2026-10-21, matchmaker (free tier) with the `metro` profile, app version with 1 vCPU / 2 GB:

- Two Windows clients (Mono test builds, `-batchmode -nographics`) queued together, got `MATCH_FOUND` then `HOST_ASSIGNED` for the same deployment, and both connected. The server matched both tickets to their connections.
- A third client queued while that match was running. It went from `SEARCHING` straight to `HOST_ASSIGNED` on the same deployment through a backfill, and joined (3 players).
- After all three quit, the deployment stopped itself.
- Locally (server in Docker, mocked Edgegap variables, real matchmaker): when no matched player connected within the 60 s grace, the seats were released and the backfills closed.

For quick test clients, `-executeMethod EdgegapClientBuild.Build -edgegapClientTarget win64 -edgegapClientMono -buildTarget Win64 -standaloneBuildSubtarget Player` builds with Mono into `Builds/Client/win64-mono/`. Pass `-standaloneBuildSubtarget Player` after a server build, or the build fails with "script class layout is incompatible".

2026-10-22, matchmaker restarted, app version v2: two Windows Mono clients (`-batchmode -nographics`) matched together onto one deployment, connected, and the server logged both tickets with backfills open. The Android APK builds (IL2CPP, ARM64, API 23 to 35).

2026-10-22, Android Emulator (Android 14 x86_64 image, `-gpu host -feature -Vulkan`, NVIDIA RTX 3050 laptop GPU): the ARM64 + x86_64 APK with the OpenGL ES fallback reached the main menu, and its matchmaker client reported the matchmaker healthy.

## Good to know

- **Ticket validation.** The server logs a connection whose ticket it was not given, but still lets it in.
- Vivox and UGS sign-in are untouched. The Edgegap matchmaker and direct-connect paths don't use them, and the Connect mode's session browser still lists UGS sessions.
