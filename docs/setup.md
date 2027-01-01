# Running Nakafa Office

Use [Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) with the matching [native UI prerequisites](https://github.com/anomalyco/blood/blob/v0.0.30/pkg/ui/README.md). Blood pins its UI packages to the toolchain release in [package.lock](../package.lock).

## Windows

Install the Windows SDK, Visual C++ build tools, LLVM and LLD. From the repository root, run

```powershell
$env:OFFICE_ASSETS = (Resolve-Path .\assets).Path
blood pkg fetch
blood build --frozen -o office.exe
.\office.exe --check
.\office.exe
```

## macOS

Install Xcode Command Line Tools. From the repository root, run

```sh
export OFFICE_ASSETS="$PWD/assets"
blood pkg fetch
blood build --frozen -o office
./office --check
./office
```

`--check` prints the number of visible threads. If you use a custom T3 home, set `T3CODE_HOME` to the directory containing `userdata`.

## How the office reads T3 Code

Office reads the local T3 Code v2 SQLite projections in read-only mode every few seconds. The feed depends on T3 Code's internal schema. If `--check` fails, check the T3 home directory and server version. A fresh profile needs a T3 Code session before a database exists.

Office shows unsettled threads and ongoing work. Each badge follows the thread status reported by T3 Code. A newer queued request or cancellation cannot hide an active run. The card reads activity and plan steps from that run.

A thread can still be **Waiting** after a run finishes. Office checks PR watches, awaited monitors, subagents and other pending tasks. A command running independently does not by itself keep a thread waiting. A failed run stays **Failed** while background work is pending. Threads without a project share the General room.

The **Open T3 Code** button uses the registered `t3code` protocol. The desktop app needs access to the selected environment. On Windows, Office clears its inherited `ELECTRON_RUN_AS_NODE` flag before handing off the link.

## Fonts and preferences

Copy the entire [assets directory](../assets), including both font licenses. Set `OFFICE_ASSETS` to its absolute path or install it in the default location.

| Platform | Default asset directory |
| --- | --- |
| Windows | `%LOCALAPPDATA%\Programs\Nakafa Office\assets` |
| macOS | `~/Applications/Nakafa Office.app/Contents/Resources/assets` |

English is the default. The language switch saves your preference in `~/.nakafa-office-language`. Titles and plan steps stay in their original language.

## Two computers

Use this only between accounts you control. The initiating machine needs OpenSSH, a verified host key and an existing non-interactive SSH identity. Install the peer binary at `.local/bin/office` under the remote user's home on macOS. Run the following on the initiating machine, replacing the host and key with your own.

```sh
./office --sync user@host /path/to/identity
./office --watch user@host /path/to/identity
```

The first command exchanges one pair of snapshots. The second keeps the exchange running at 12-second intervals while the connection works. Stop it to end synchronization. Remote data drops out of the view after 45 seconds. Keep both clocks in sync.

The exchange includes task titles, project names and IDs, thread and environment IDs, model, provider, run status, parent thread IDs, activity type, current plan step, step counts and update times. It excludes message bodies and credentials. Treat titles as sensitive. The most recent peer snapshot remains in `~/.office-peer.json` until replaced or deleted. The `--snapshot` diagnostic prints local metadata to standard output. Avoid sharing its output publicly.
