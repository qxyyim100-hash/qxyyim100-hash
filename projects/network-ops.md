[← Muhammad Qayyim](../README.md)

# Network Ops · The Accounts floor outage

**Independent project** · Unity 6.3 · C# · Blender · Python

During my internship, I learned to leave the next engineer a record of what I’d checked and what still needed attention. In Network Ops, I designed a mission around the gap between reconnecting a cable and confirming that the affected user can reach the gateway.

![The F04 uplink is disconnected at port 4 of patch panel PP03](../assets/patch-panel.png)

## How the simulation handles a repair

| State | What the player sees | What happens next |
| --- | --- | --- |
| `OPEN` | A loose cable at PP03, port 4 | The player reconnects the F04 uplink. |
| `TEST` | The cable is connected and the incident is still open | The player runs a fresh test from the simulated phone. |
| `UP` | The gateway has returned four replies | The floor incident closes. Unrelated tickets stay open. |

The C# logic tracks the physical connection and the test result separately. If a player changes the cabling during a test, the result no longer describes the current path. The game discards it and requires another test.

## What I tested

| In-game action | Expected result |
| --- | --- |
| Close the phone after three replies | The partial test cannot close the incident. |
| Disconnect and reconnect the lead during the test | The previous result becomes invalid. |
| Receive four replies without another cabling change | The floor link is verified. |

I modelled the equipment in Blender and used Python to export reusable meshes for Unity. The diagnostic tools operate inside the simulation.

## Try the mission

Open **Beginner → Work** in the desktop beta. Press **K** to open the field kit and disconnect the F04 uplink. Use **P** to inspect the incident. After reconnecting the cable, choose **Test client path** and watch the incident status.

[Download for Windows, macOS or Linux](https://muhammad-qayyim.itch.io/network-ops) · [Release notes](https://github.com/qxyyim100-hash/network-ops/releases) · [Panduan Bahasa Melayu](https://github.com/qxyyim100-hash/network-ops/blob/main/PANDUAN.md)
