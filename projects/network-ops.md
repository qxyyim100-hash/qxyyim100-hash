[← Muhammad Qayyim](../README.md)

# Network Ops · Restoring the Accounts floor uplink

**Independent project** · Unity 6.3 · C# · Blender · Python

I built this scenario to teach a habit I picked up during my NOC internship. After a repair, test the same path that failed and record exactly what the result proves.

## Sample incident report

**Simulation only** · All devices, events and test results below come from the game.

| Incident field | Engineer’s notes |
| --- | --- |
| Impact | The simulated Accounts client could not reach the distribution gateway over the F04 uplink. |
| Initial check | The gateway returned **0 of 4** ICMP echo replies, with **100% packet loss**. |
| Fault and repair | Traced F04 to patch panel **PP03**. The lead was disconnected at **port 4**. Reconnected it and left the incident open for testing. |
| Verification | Repeated the client path test. The gateway returned **4 of 4** replies, with **0% packet loss**. |
| Resolution | Closed the F04 uplink incident. The active work ticket stayed unchanged. |
| Follow-up | Gateway reachability is confirmed. Internet access and the user’s application still need separate checks. |

### Example customer update

> We reconnected a loose cable serving the Accounts floor. Your workstation can now reach the local gateway. Could you try the application again? If it still fails, please send us the error message and the time it appeared so we can investigate further.

### Evidence from the simulation

![The F04 uplink is disconnected at port 4 of patch panel PP03](../assets/patch-panel.png)

| Before the repair | After the retest |
| --- | --- |
| ![F04 shows 100 percent packet loss from four attempts](../assets/no-reply.png) | ![Four gateway replies close the F04 incident and leave the current work ticket unchanged](../assets/verified.png) |

## How the simulation handles a repair

| State | What the player sees | What happens next |
| --- | --- | --- |
| `OPEN` | A loose cable at PP03, port 4 | The player reconnects the F04 uplink. |
| `TEST` | The cable is connected and the incident is still open | The player runs a fresh test from the simulated phone. |
| `UP` | The gateway has returned four replies | The floor incident closes. The active work ticket stays unchanged. |

In `CampusLinks.cs`, I track cable state and test results separately. Each of four successful replies sets a bit in a four-bit mask. Only `1111` passes the test. If the player changes the cabling during a test, the game discards that result and requires a fresh test on the new path.

## What I tested

| In-game action | Expected result |
| --- | --- |
| Close the phone after three replies | The partial test cannot close the incident. |
| Disconnect and reconnect the lead during the test | The previous result becomes invalid. |
| Receive four replies without another cabling change | The floor link is verified. |

I modelled the equipment in Blender and used Python to export reusable meshes for Unity. The diagnostic tools operate inside the simulation.

## Try the mission

Open **Beginner → Work** in the desktop beta. Press **K** to open the field kit and disconnect the F04 uplink. Use **P** to inspect the incident. After reconnecting the cable, choose **Test client path** and watch the incident status.

[Download for Windows, macOS or Linux](https://muhammad-qayyim.itch.io/network-ops) · [Game repository](https://github.com/qxyyim100-hash/network-ops) · [Panduan Bahasa Melayu](https://github.com/qxyyim100-hash/network-ops/blob/main/PANDUAN.md)
