# Roll-a-Ball

A 3D physics-based game built in Unity where you control a rolling ball to collect all rotating pickups in the arena.

<img width="1450" height="706" alt="Win" src="https://github.com/user-attachments/assets/9c586515-6f4c-4820-ad72-75e255b0c33d" />
<img width="1448" height="712" alt="Play" src="https://github.com/user-attachments/assets/c76c82ff-5993-407c-886f-7c66dae43f55" />
<img width="1448" height="704" alt="Lose" src="https://github.com/user-attachments/assets/0a4c8e09-ec71-4664-993c-1b3c46c4fdbb" />

## Features
- **Physics-based movement** using Unity's `Rigidbody` component
- **Dynamic camera tracking** via a custom `CameraController` script
- **Rotating collectibles** with trigger-based pickup detection
- **Live score UI** and win-state message when all objects are collected

## Controls
| Key | Action |
| :--- | :--- |
| `W` / `Up Arrow` | Move Forward |
| `S` / `Down Arrow` | Move Backward |
| `A` / `Left Arrow` | Move Left |
| `D` / `Right Arrow` | Move Right |

## Built With
- **Engine:** Unity 6
- **Language:** C#

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/ShrushtiBenke/Roll-a-Ball.git
   ```
2. Open **Unity Hub**, click **Add**, and select the cloned project folder.
3. Open the main scene inside `Assets/Scenes/`.
4. Press the **Play** button in the Unity Editor.
