# Peakbound

A 2D Unity hill-climb driving game. Drive a red car over rolling hills, rocky underground paths, and tunnels while collecting coins and managing fuel.

**[▶ Watch or download the gameplay demo](https://github.com/shaahinnn/Peakbound/releases/download/demo-v1.0/PeakBound.mp4)**

## Gameplay systems

- Vehicle movement and physics
- Wheel rotation and vehicle balance
- Coin collection and fuel management
- Gameplay UI and pause controls

## Technical breakdown

- **Driving input:** `PlayerController` reads the Unity Input System and drives the car's `Rigidbody2D`; a tyre-ground contact check controls when braking input is applied.
- **Run progression:** `CoinCollect` uses 2D trigger/layer checks to award score and play feedback. `FuelController` drains fuel over time, updates the fuel display and low-fuel warning, then disables driving and opens the game-over panel when fuel runs out.
- **Challenge:** Connect driving, pickups, and fuel pressure to clear feedback. The score and fuel systems update the HUD and audio alongside the run state.

## Screenshots

### Title screen
![Peakbound title screen](Screenshots/title-screen.png)

### Hill-climb gameplay
![Red car driving over a grassy hill with the fuel gauge and coin counter visible](Screenshots/gameplay-hills.png)

### Rocky underground path
![Red car driving along a rocky underground path](Screenshots/gameplay-cave.png)

### Low fuel
![Red car in a tunnel with the low-fuel warning visible](Screenshots/low-fuel.png)

## Open the project

1. Clone or download this repository.
2. Open the project folder in Unity Hub.
3. Use the Unity Editor version listed in `ProjectSettings/ProjectVersion.txt`.