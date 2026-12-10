# CCT382-Final-Portfolio

# Third-Person Action & Traversal Prototype

A Unity 3D action and traversal prototype built around a responsive third-person character controller, `NavMesh`-based AI guard encounters, melee combat, `ScriptableObject`-driven state, and scene-reloadable win/lose loops.

---

## GIF Previews by Mechanic


* **Locomotion & Camera Control (`ThirdPersonCamera` + New Input System):**
  `![Locomotion and Camera GIF](Media/locomotion-camera.gif)`
  *Shows movement across keyboard/mouse and gamepad inputs, Animator Blend Tree/action transitions, and cursor lock/unlock behavior when UI panels open.*

* **AI Patrol, Detection & Pursuit (`GuardAI` + `NavMeshAgent`):**
  `![AI Patrol and Chase GIF](Media/ai-patrol-chase.gif)`
  *Shows waypoint patrolling, perception cone and line-of-sight (LOS) detection, alert material swapping, and `NavMesh` pursuit.*

* **Melee Combat & Health/Stamina Feedback (`PlayerInteraction`, `GuardHealth`, `FloatVariableSO` / `Health`):**
  `![Melee Combat and Health GIF](Media/combat-health.gif)`
  *Shows multi-raycast fan-spread melee hits damaging guards and guard attacks updating player health and UI feedback.*

* **Win/Lose States & Scene Restart (`WinManager`, `LoseManager`):**
  `![Win Lose and Restart GIF](Media/win-lose-restart.gif)`
  *Shows win/lose panel activation, cursor unlock for UI clicks, and scene reload with reset health and guard state.*

---

## Architecture Summary

* **Input & Camera:** Uses Unity's New Input System alongside `ThirdPersonCamera`, exposing `SetGameplayInputEnabled(bool)` and cursor-lock controls so gameplay camera input does not block UI clicks on win or lose screens.
* **Player Interaction & Combat:** `PlayerInteraction` casts a horizontal fan of raycasts (`Physics.Raycast`) for reliable close-range hit detection against `GuardHealth` targets.
* **AI State Machine & Navigation:** `GuardAI` drives a finite state machine (`Patrol` and `Chase`) over a baked `NavMeshAgent`, using distance, field-of-view angle, and LOS raycasting to detect the player, swap materials on alert, and deal damage within attack range.
* **State & Flow Management:** Health and stamina values are driven through `ScriptableObject` assets (`FloatVariableSO` / `Health`) and events (`GameEventSO`), while `WinManager` and `LoseManager` track encounter outcomes, unlock the cursor, trigger UI panels, and reset state on scene reload.
* **Visuals & Profiling:** Configured for post-processing polish (such as Bloom, Color Grading, and Ambient Occlusion) and frame-time profiling across `Update`, `NavMeshAgent` pathing, and raycast checks.

---

## Running the Build

### Option 1: Run a Pre-Built Executable
1. Download or locate the packaged build folder for your platform (e.g., Windows `.exe`, macOS `.app`, or Linux binary).
2. Extract all files into a single folder so data and plugin directories stay next to the executable.
3. Launch the executable and play using keyboard/mouse or a connected gamepad (press `Esc` if you need to free the cursor outside a win/lose screen, or click **Restart** on the end screen to reload the level).

### Option 2: Open and Run in the Unity Editor
1. Open **Unity Hub** and open the project folder (ensure the project's Unity version and required packages—such as the **Input System** and **AI Navigation**—are installed).
2. In the **Project** window, open your main gameplay scene and confirm a **NavMesh** is baked on the walkable floor/obstacles if you modified level geometry.
3. Press **Play** in the Unity Editor toolbar to test movement, guard encounters, win/lose panels, and scene restarts.
