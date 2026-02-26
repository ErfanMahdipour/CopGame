🎮 Cup Game (Shell Game) – Unity / C#
A simple 3D shell game developed using Unity and C#.
The objective is to track the hidden ball under moving cups and select the correct one after shuffling.
⚠️ This repository contains only the Assets folder of the Unity project.
🧠 Game Concept
The game is based on the classic Shell Game mechanic:
A ball is placed under one of three cups.
The cups are shuffled using scripted movement logic.
The player selects a cup.
The game checks whether the selected cup contains the ball.
Difficulty increases after each successful guess.
🛠 Technologies Used
Unity 2022
C#
Coroutines (IEnumerator)
PlayerPrefs (data persistence)
Raycasting for user input
Basic game state management
⚙️ Core Implementation Details
🎯 Input Handling
Cup selection is handled using:
C#
Copy code
private void OnMouseDown()
Combined with state validation:
,,,,,
if(!bowlSelection && !GameController.endGame && !GameController.isPlaying)
,,,,,
This prevents multiple selections and ensures correct game flow control.
🔄 Shuffle Logic (Coroutine-Based)
Cup movement is handled using coroutines:
,,,,,
StartCoroutine(DisplayResult());
,,,,,
Movement pattern:
,,,,,
while(isMove)
{
    isMove = MoveToTarget(3.7f);
    yield return null;
}
,,,,,
This allows frame-by-frame smooth animation.
📈 Difficulty Scaling
After a correct guess:
Level increases
Time increases
Shuffle speed increases
Using PlayerPrefs:
,,,,
PlayerPrefs.SetInt("level", level);
PlayerPrefs.SetFloat("speed", speed);
PlayerPrefs.SetFloat("time", time);
,,,,,
This keeps progression persistent between sessions.
📂 Project Structure (Assets Folder)
Copy code

Assets/
│
├── Scripts/
│   ├── GameController.cs
│   ├── Bowl.cs
│   ├── CameraController.cs
│   ├── ChangeColorLight.cs
│   └── UIGame.cs
│
├── Prefabs/
├── Materials/
├── Animations/
├── Models/
└── Scenes/
🚀 How To Use
Since only the Assets folder is included:
Create a new 3D Unity project
Close Unity
Replace the generated Assets folder with this one
Reopen the project in Unity 2022+
Open the main scene from:
Copy code

Assets/Scenes/
Press ▶ Play
📱 Platform
PC (Mouse input)
Android (Touch supported with Raycasting logic)
🎯 What This Project Demonstrates
Understanding of Unity game loop
Coroutine-based animation control
State management
Raycast input detection
Basic game progression system
Data persistence using PlayerPrefs
🔮 Possible Improvements
Add sound effects
Add score system
Improve shuffle algorithm
Add more cups dynamically
Implement object pooling
Improve UI/UX animations
👨‍💻 Author
Erfan Mahdipour
Unity Developer (Junior)
