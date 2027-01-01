<h1 align="center">
  <img src="assets/nakafa-office.png" width="92" height="92" alt=""><br>
  Nakafa Office
</h1>

<p align="center">
  A little pixel office for your <a href="https://github.com/pingdotgg/t3code">T3 Code</a> agents.
</p>

<p align="center">
  <a href="#get-started">Get started</a> · <a href="#take-a-look-around">Controls</a> · <a href="#connect-two-computers">Two computers</a>
</p>

![A pixel office with a floor selector, cherry trees and ten agents working in Moon Garden, Cloud Bakery, Paw Post and Star Radio](docs/office.png)

Every occupied desk is a thread. See who's working, who's queued and who needs a reply. Pick a character to read the current step or jump straight to that conversation in the T3 Code desktop app.

## Get started

Nakafa Office runs on Windows and Apple silicon Macs. It uses [Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30), native GPU rendering and the system SQLite library. Keep the T3 Code server running for live updates.

[Build for Windows](docs/setup.md#windows) · [Build for macOS](docs/setup.md#macos)

## Take a look around

| Pick | What happens |
| --- | --- |
| A floor | Visit its rooms. Active threads live downstairs and resting threads upstairs. |
| A desk | See the task, activity, project, device and model. Press **Esc** to close. |
| **Open T3 Code** | Open the exact thread in the desktop app. |
| **EN** or **ID** | Switch between English and Indonesian. Your choice stays on this device. |
| **F** | Toggle full screen. |

Rooms follow projects and parent threads. Each seats six agents. More rooms and floors appear as the team grows. Nicknames and animals are local to the office. The screenshot uses fictional projects.

## Connect two computers

[Set up the optional SSH connection](docs/setup.md#two-computers) to see both teams in one building. The connection shares task metadata, including titles and plan steps. It excludes chat messages and credentials.

## License

[MIT](LICENSE) · [Jersey 10](assets/jersey10/OFL.txt) and [Itim](assets/itim/OFL.txt) use the SIL Open Font License.
