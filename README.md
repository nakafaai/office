# Office

Office is a native pixel-art workspace for T3 Code on Windows and macOS. Find an active agent, inspect its task and jump to its thread. Switch to Kanban to organize work independently of the current run.

## Build and run

Use [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) and the [native UI prerequisites](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/ui/README.md) for your platform. On Windows install the Windows SDK, Visual C++ build tools, LLVM and LLD. On Apple silicon install Xcode Command Line Tools.

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
blood build --frozen -o office
./office --check
./office
```

On Windows use `-o office.exe` and run `.\office.exe`. The app uses Blood's GPU UI and the system SQLite library. The Windows UI package is experimental.

## Working in Office

- **Office** shows unsettled threads and current runs, including child threads. Each desk has a nickname and a character generated from the thread ID. The name stays with the thread across devices.
- **Working** filters for queued, starting, preparing and running tasks. PC and Mac filter by device.
- **Kanban** shows five lanes. Select a card and choose a lane in the inspector. Use **Follow run status** to clear a manual classification. Changes stay on this device and never pause, cancel or complete a T3 run.
- **Open in T3** sends the selected environment and thread IDs to the T3 web app. Use an account with access to that environment.

Office reads the local T3 Code v2 SQLite projections in read-only mode every few seconds. Set `T3CODE_HOME` to select a custom T3 home. This integration depends on T3's internal schema. It was tested against the January 1 nightly build 0.1.19-nightly.20270101.7111. A schema change can make the feed unavailable. The displayed run state is the latest recorded by T3. Keep the T3 server running to receive updates.

## Optional two-device view

Use this only between accounts you control. The initiating machine needs OpenSSH, a verified host key and an existing non-interactive SSH identity. Install the peer binary at `.local/bin/office` under the remote user's home on macOS. Run the following on the initiating machine, replacing the host and key with your own.

```sh
./office --sync user@host /path/to/identity
./office --watch user@host /path/to/identity
```

The first command exchanges one pair of snapshots. The second keeps the exchange running at 12-second intervals while the connection works. Stop it to end synchronization. Remote data drops out of the view after 45 seconds. Keep both clocks in sync.

The exchange includes task titles, project names, thread and environment IDs, model, provider, run status, parent thread IDs and update times. It excludes message bodies and credentials. Treat titles as sensitive. The most recent peer snapshot remains in `~/.office-peer.json` until replaced or deleted. Manual labels live in `~/.office-labels.json`. The `--snapshot` diagnostic prints local metadata to standard output. Avoid sharing its output publicly.

## License

[MIT](LICENSE)
