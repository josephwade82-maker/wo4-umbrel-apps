# WO4 Umbrel Community App Store

This repo is an Umbrel community app store with one app: `wo4-ollama`.
It is a copy of the `ollama` app from
https://github.com/getumbrel/umbrel-apps (commit `d2184ab`, Ollama 0.40.26)
changed for the PELADN WO4.

## What changed

The WO4 has an AMD Ryzen 5 5600H with a Vega 7 iGPU. The BIOS splits the
16 GB of RAM into 8 GB system RAM and 8 GB UMA VRAM.

- New app ID `wo4-ollama` (the app ID must start with the store ID `wo4`).
  The folder and the app name are `Ollama (WO4)`.
- The GPU runs through Vulkan: `OLLAMA_VULKAN=1` and `OLLAMA_IGPU_ENABLE=1`.
- Memory limits for the 8 GB / 8 GB split:
  `OLLAMA_CONTEXT_LENGTH=3072`, `OLLAMA_MAX_LOADED_MODELS=1`,
  `OLLAMA_NUM_PARALLEL=1`, `OLLAMA_KEEP_ALIVE=10m`.
- Version `0.40.29` (the WO4 build on Ollama 0.40.26) turns off Umbrel app
  proxy login so API clients can stay connected, and keeps `OLLAMA_ORIGINS`
  limited. Version `0.40.27` lowered the context from 4096 to 3072 tokens
  after the busy-apps stress test.
- `APP_HOST` and `exports.sh` use the new app ID and service name.
- Manifest port `11435` instead of `11434`. The upstream linter rejects two
  apps with the same manifest port, and this leaves room for the official
  Ollama app. Other apps inside Umbrel still use
  `http://wo4-ollama_ollama_1:11434`.
- `PROXY_AUTH_ADD` is `false` in `app_proxy`, so Umbrel login is off for
  port 11435. API clients can keep a connection open. Keep port 11435 on your
  local network only.
- `OLLAMA_ORIGINS` no longer uses `*`. It lists only the Umbrel host URLs
  (`http://umbrel.local:11435` and `http://192.168.100.59:11435`) and
  localhost.
- The entrypoint from the official app is removed; the Vulkan settings are
  always on.

## Hosted copy

GitHub: https://github.com/josephwade82-maker/wo4-umbrel-apps

## Push to Forgejo

1. In Forgejo, create an empty repository named `wo4-umbrel-apps`. Do not add
   a README or a license.
2. On a machine that can reach Forgejo, clone the GitHub repo and push it:

```sh
git clone https://github.com/josephwade82-maker/wo4-umbrel-apps.git
cd wo4-umbrel-apps
git remote add forgejo http://umbrel.local:3000/<your-user>/wo4-umbrel-apps.git
git push forgejo main
```

For a private Forgejo repo, enter your Forgejo user name and a token when Git
asks for a password. Do not save the token in the repo.

After a new commit, run `git push forgejo main` again.

## Add the store to Umbrel

1. Open Umbrel.
2. Go to App Store > Community App Stores (the three dots menu).
3. Add the repository URL:
   - GitHub: `https://github.com/josephwade82-maker/wo4-umbrel-apps`
   - Forgejo: `http://umbrel.local:3000/<your-user>/wo4-umbrel-apps`
4. Open the WO4 App Store and install `Ollama (WO4)`.

The store does not use the official Ollama app data. Download models again
after you install it.

An app update keeps the Ollama (WO4) app data, including models. After the
0.40.27 update, the qwen3:4b file stayed on disk (about 2.3 GiB) and
`ollama pull qwen3:4b` finished in under a second with nothing to download.
The startup log line `total blobs: 0` is from Ollama's unused-blob cleanup.
It does not mean the models are gone. Run `ollama list` to check the models,
and run `ollama pull qwen3:4b` only if the model is missing. Uninstalling the
app, or a reinstall that deletes app data, removes the models.

## Access from other devices

Other apps on Umbrel reach Ollama (WO4) at
`http://wo4-ollama_ollama_1:11434` with no login. This is the URL to use in
n8n and other apps on the same Umbrel.

Port `11435` is for other devices on your network. Umbrel login is off on
port `11435`, so API clients can stay connected and keep Ollama active. Any
device on your network can use the API without a password. Keep port `11435`
on your local network only, and do not forward it on your router. You can
turn login on in the Ollama (WO4) app settings, but some clients may fail to
keep a connection open.

`OLLAMA_ORIGINS` allows browser requests only from the Umbrel host, not from
websites on other devices. If your Umbrel uses a different host name or IP
address, add its URL (for example `http://umbrel.local:11435`) to
`OLLAMA_ORIGINS` in the Ollama (WO4) app settings.

## Test the GPU

In the Umbrel terminal (Settings > Advanced settings > Terminal), select
Ollama (WO4), then run:

```sh
ollama pull qwen3:4b
ollama run qwen3:4b "Say hello in exactly five words."
ollama ps
```

`ollama ps` should show `100% GPU` in the PROCESSOR column. The app logs should
show these lines:

- `using device Vulkan0 (AMD Radeon Graphics (RADV RENOIR))`
- `offloaded 37/37 layers to GPU`

If the logs show CPU use instead, check that `OLLAMA_VULKAN=1` is set and that
the app has the GPU permission.

## Connect n8n

n8n runs in a container and cannot find `umbrel.local`. In n8n, open the
Ollama credential and set the Base URL to:

```
http://wo4-ollama_ollama_1:11434
```

Use port `11434`, not `11435`. Port `11434` is Ollama's port inside
Umbrel's container network. Port `11435` is only the browser port.
`wo4-ollama_ollama_1` is the Ollama (WO4) container name.

## Use MCP tools in n8n

Ollama does not connect to MCP servers itself. n8n connects to the MCP server,
and Ollama runs the model.

1. Add an AI Agent node to the workflow.
2. Connect the Ollama Chat Model node to the Agent, and pick `qwen3:4b`.
3. Connect the MCP Client Tool node to the Agent. Set the MCP server address
   or command there.
4. Tell the Agent in its instructions when to use each tool.

The app uses a 3072 token context. Tool descriptions and tool results use
that space, so keep tool output small:

- Return only the fields or lines the model needs.
- Limit lists to a few items and shorten long text to a summary.
- Add one or two tools per Agent. More tools use more tokens.
- For large results, keep the data in n8n and give the Agent a short
  reference or summary.

## Tested on the WO4

Ollama (WO4) 0.40.26 and 0.40.27 were tested on the PELADN WO4 (Ryzen 5
5600H, Vega 7, 8 GB system RAM and 8 GB UMA VRAM). qwen3:4b (Q4_K_M) loaded
all 37/37 layers on Vulkan0 (AMD Radeon Graphics, RADV RENOIR) with about
3 GB of GPU memory. Version 0.40.27 uses a 3072 token context. The tests in
"Live memory snapshot" and "Busy-apps stress test" ran at 4096 context before
the change to 3072.

### 0.40.27 at 3072 context

Tested on Ollama (WO4) 0.40.27 with qwen3:4b:

- A near-limit run sent 2934 prompt tokens and generated 64 tokens.
- Ollama reported 3000 of 3072 tokens used. `truncated = 0`.
- About 3.48 GiB of system RAM stayed free after the run.
- GPU memory in use was about 2.9 GB (2.38 GB model + 432 MiB KV cache +
  buffers). All 37/37 layers stayed on Vulkan0.
- No out-of-memory errors and no CPU fallback in the logs.
- Generation ran at 6.65 tokens per second, and the request finished in 34.8 s.

### Live memory snapshot

Snapshot taken while qwen3:4b was loaded at 4096 context (before the change
to 3072):

- System RAM: 7.65 GiB total, 5.26 GiB used, 2.39 GiB free (31%).
- Ollama (WO4) RAM: 1.78 GiB.
- CPU temperature: 57.6 C.
- GPU memory in use: about 3.0 GB (2.38 GB model + 576 MiB KV cache + buffers).
  In an 8 GB UMA this leaves about 5 GB free.
- No out-of-memory errors and no CPU fallback in the logs.

A longer prompt test generated 3372 tokens (3610 tokens total, not truncated) in
7m40s on the GPU at about 7.3 tokens per second. Two requests returned HTTP 500
because the client closed the connection; they were not memory or GPU errors.

The 4096 context had enough headroom. System RAM is the tighter side, so the
app now uses 3072 to keep more RAM free. Lower `OLLAMA_CONTEXT_LENGTH` to 2048
if free RAM drops below about 1 GB.

### Busy-apps stress test

A 3076-token run finished with no truncation and no out-of-memory error while
an extra 1.5 GiB of RAM was held busy on the WO4. About 0.93 GiB of system RAM
stayed free, and about 5 GB of GPU memory stayed free. Generation stayed at
about 6.9 tokens per second.

With other apps busy, system RAM is the tight side. Because of this test, the
app now sets `OLLAMA_CONTEXT_LENGTH=3072`.

If other apps run and free RAM drops below about 1 GB, set a smaller context.
In the app settings for Ollama (WO4), add the environment variable
`OLLAMA_CONTEXT_LENGTH` with value `2048`, then restart the app. A smaller
context uses less RAM and GPU memory. It also shortens the longest prompt the
model can take.

## Check

The upstream linter passes for this app:

```sh
# from a clone of getumbrel/umbrel-apps with npm ci done:
node .tools/lint-apps.mjs wo4-ollama
```
