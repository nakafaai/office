# Nakafa Office

Explore a pixel-art office populated by your T3 Code threads. Each character represents a real thread. Read the task on each desk, select any storey and open the underlying conversation on Windows or macOS.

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

Point `OFFICE_ASSETS` at the absolute path of this checkout's `assets` directory when running a development build. Packaged installations look under `%LOCALAPPDATA%/Programs/Nakafa Office/assets` or `~/Applications/Nakafa Office.app/Contents/Resources/assets`. Copy the whole directory, including both font licenses.

On Windows use `-o office.exe` and run `.\office.exe`. The app uses Blood's GPU UI and the system SQLite library. The Windows UI package is experimental.

## Working in Office

The first floor shows active work, including child threads. Each desk shows its thread title, a status label and an icon. A green triangle marks a running task, a gold hourglass marks queued or starting work, and a check marks a completed run. The card names the current tool activity when T3 reports one. Working is the fallback for a running task with no more specific activity. The tower shows all floors at once, starting at ground level. Each floor holds up to 24 desks. Active and waiting threads occupy the lower floors. The quieter floors above hold other unsettled threads. The green sign and arrow mark the selected floor. Rooms are created from T3 project IDs and parent threads. Each room has six seats. Overflow creates additional rooms and floors automatically. Up to four rooms fit on each floor. Threads without a project use General.

| Control | Action |
| --- | --- |
| Click a character or name | Show the current task and run state |
| Click a floor on the tower | Go directly to that floor |
| EN or ID | Use English or Indonesian on this device |
| Escape | Close the task note |
| F | Toggle full screen |

English is the default. Choose **ID** for Indonesian and **EN** to switch back. The local preference is stored in `~/.nakafa-office-language`. Thread titles, project names and plan text stay in their original language.

**Open T3 Code** sends the selected environment and thread ID to the installed T3 Code desktop app through its registered `t3code` protocol. The app must have access to that environment. The button shows an opening indicator during handoff and ignores repeated clicks. On Windows, Office clears its inherited `ELECTRON_RUN_AS_NODE` flag before invoking the desktop protocol. Office never falls back to a hosted page. Tasks with a structured T3 plan show completed and total steps. Other tasks show their most recent recorded activity. All status indicators come from T3 and cannot be manually overridden. Nicknames and animal appearances distinguish people on the same floor.

Office reads the local T3 Code v2 SQLite projections in read-only mode every few seconds. Set `T3CODE_HOME` to select a custom T3 home. This integration depends on T3's internal schema. It was tested against the January 1 nightly build 0.1.19-nightly.20270101.7111. A schema change can make the feed unavailable. The displayed run state is the latest recorded by T3. Keep the T3 server running to receive updates.

## Optional two-device view

Use this only between accounts you control. The initiating machine needs OpenSSH, a verified host key and an existing non-interactive SSH identity. Install the peer binary at `.local/bin/office` under the remote user's home on macOS. Run the following on the initiating machine, replacing the host and key with your own.

```sh
./office --sync user@host /path/to/identity
./office --watch user@host /path/to/identity
```

The first command exchanges one pair of snapshots. The second keeps the exchange running at 12-second intervals while the connection works. Stop it to end synchronization. Remote data drops out of the view after 45 seconds. Keep both clocks in sync.

The exchange includes task titles, project names and IDs, thread and environment IDs, model, provider, run status, parent thread IDs, activity type, current plan step, step counts and update times. It excludes message bodies and credentials. Treat titles as sensitive. The most recent peer snapshot remains in `~/.office-peer.json` until replaced or deleted. The `--snapshot` diagnostic prints local metadata to standard output. Avoid sharing its output publicly.

## License

[MIT](LICENSE) covers the application. [Jersey 10](assets/jersey10/OFL.txt) and [Itim](assets/itim/OFL.txt) are distributed under their respective SIL Open Font Licenses.
