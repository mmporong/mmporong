# Hi there, I'm Joo-young 👋

![Cat Snake](https://raw.githubusercontent.com/mmporong/running-cats/main/cat-snake.gif?v=6a04031)

---

### 🤖 About Me

#### Robotics software engineer | ROS 2 · C++ · Python · Linux | Isaac Sim · Isaac Lab · MuJoCo<br>
Mechanical engineering B.S. · about five years of Unity/C# development.<br>
Hardware integration, navigation and robot tasks, verified with real runs and simulation.

  🎓 Physical AI Semi-Humanoid Engineer Program, Dongguk AI Campus · 656 hours · Jul 6-Nov 4, 2026 · completed<br>
  🏅 Dongguk University DAPIER, Nov 4, 2026: **Final Project Grand Prize** (team, mobile dual-arm water-serving robot) · **Academic Excellence Award** (individual). [Grand Prize certificate](https://mmporong-portfolio.vercel.app/award) · [Academic Excellence certificate](https://mmporong-portfolio.vercel.app/merit)<br>
  📜 [NVIDIA Certified Associate: AI Model & Application Development (NCA-AIMAD)](https://credential.nvidia.com/6f866705-2aea-4fb7-ad3e-873eedcde320) · Nov 9, 2026<br>
  🚗 [AMR](https://github.com/mmporong/jdamr_cube_ros): ESP32/C++, Cartographer and Nav2; 20 goals over ~77 m, same-goal resume after stops, depth-aligned 1 cm tabletop parking and nine two-wheel dock returns.<br>
  🥤 [Dual-arm serving robot](https://github.com/mmporong/bimanual-robot) (team): URDF, collision scene, A* and Isaac Sim task stages; ROS 2 Action/IPC orders, nine-stage run and cancellation stop.<br>
  🏭 [Factory Ops Twin](https://github.com/mmporong/factory-ops-twin): dispatch, traffic reservations and process handoffs for 16 AMRs; the CPU run completed 48 shipments, 48 returns and 240 transports, then Isaac Sim replayed its poses.<br>
  🔍 [USD Scene Review](https://github.com/mmporong/usd-scene-review): read-only OpenUSD A/B review with a fixed camera, matching prims and semantic delta reports.<br>
  🤖 Unitree G1: simulated walking policy evaluation and Isaac Sim / ROS 2 Bridge execution.<br>
  🐾 [Isaac Lab / Go2](https://github.com/mmporong/isaac-walk-rl): four reward conditions × three seeds; command tracking and action variation supported the action-change penalty.<br>
  🦾 [RB-Y1 tray lab](https://github.com/mmporong/rby1-tray-lab): MuJoCo, head/wrist RGB-D and 20-joint IK; matched condition-and-seed runs improved 6/12 → 11/12 after a retreat-clearance revision, with motion-synced joint loads and section-based stress estimates.<br>
  🪜 [RBQ ship stair valve lab](https://github.com/mmporong/rbq-ship-stair-valve-lab): MuJoCo; RBQ-10 with an RB1 arm climbs a 50° ship stair and opens a 10 N·m valve; the contact-feedback controller chosen with RL Triage Agent passed 24 of 32 unseen starts.<br>
  🔌 [RB-Y1 cable assembly](https://github.com/mmporong/rby1-cable-assembly-lab): Isaac Sim; both arms pick a test connector pair with a 2 m physical cable and insert it in all nine table/assembly height cases.<br>
  🔧 Merged: [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie/pull/324) · [rosbag2](https://github.com/ros2/rosbag2/pull/2519) · [Gz Rendering](https://github.com/gazebosim/gz-rendering/pull/1348) · [Navigation2](https://github.com/ros-navigation/navigation2/pull/6560) · [Webots](https://github.com/cyberbotics/webots/pull/7071) · [OMPL](https://github.com/ompl/ompl/pull/1480)<br>
  🏆 NVIDIA Korea Agentic AI Hackathon 2026: Final top 5 (Team Mollet), presented at NVIDIA AI Day Seoul 2026 on Nov 10 ([certificate](https://mmporong-portfolio.vercel.app/nvidia-award)). [RL Triage Agent](https://github.com/mmporong/rl-triage-agent): Isaac Lab, Nemotron, NeMo Agent Toolkit and OpenShell.<br>
  🕹️ Earlier work: four mobile games, 80 WebGL science simulations, cross-team behavior/data contracts; Python + Unity CLI cut build time ~80%.<br>
  🌱 Learning and experiment notes: [**hello, robot**](https://mmporong.github.io/robotics-garden/)

---

### 🛠️ Tech Stack

![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat&logo=ros&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![Isaac Lab](https://img.shields.io/badge/Isaac_Lab-76B900?style=flat&logo=nvidia&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat)
![OpenUSD](https://img.shields.io/badge/OpenUSD-4B5563?style=flat)
![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjZmZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBkPSJtMjAuOTA2IDM1LjE5NyA0My4wOTEgMjYuNzU3IDQzLjA5NS0yNi44MzUtNDMuMDktMjYuNjgyLTQzLjA5NiAyNi43Nk02My45OTMuNjRhMy41NjEgMy41NjEgMCAwIDAtMS44ODMuNTMzTDEyLjIxNiAzMi4xNDZhMy42MDUgMy42MDUgMCAwIDAtMS42OTMgMy4wNTh2NTcuNTkyYzAgMS4yNDIuNjQgMi40MDMgMS42OTMgMy4wNThsNDkuODkzIDMwLjk3M2MuMDI0LjAxMy4wNDQuMDI3LjA2OC4wNDEuMDI3LjAxNi4wNTUuMDM4LjA4Mi4wNTUuMDU4LjAzLjEyLjA0MS4xNzguMDY4LjA1OS4wMy4xMTguMDcyLjE3Ny4wOTYuMDkzLjA0LjE5Mi4wNjUuMjg3LjA5Ni4wNTYuMDE4LjEwNy4wMzkuMTY0LjA1NC4xMDcuMDMuMjE4LjA0OS4zMjcuMDY4LjA0Ny4wMDYuMDkuMDIuMTM3LjAyNy4xNTYuMDIyLjMwNy4wMjguNDY0LjAyOGEzLjQ4MSAzLjQ4MSAwIDAgMCAuOTctLjEzN2guMDEzYTMuMDE4IDMuMDE4IDAgMCAwIC4zNTUtLjEyMmMuMDM1LS4wMTMuMDcyLS4wMjYuMTA5LS4wNDEuMDk4LS4wNDQuMTktLjA5Ny4yODctLjE1LjA1Mi0uMDMuMTEyLS4wNTMuMTYzLS4wODNsLjA5Ni0uMDY4IDQ5Ljc5OC0zMC45MDVhMy41ODUgMy41ODUgMCAwIDAgMS42OTMtMy4wNThsLS4wOTYtMjguODcxYTMuNTggMy41OCAwIDAgMC0xLjg0My0zLjEyNiAzLjU4MyAzLjU4MyAwIDAgMC0zLjYzMS4wOTVsLTIxLjI0IDEzLjIyOC0xNi4zNjgtMTAuMTQzIDQxLjQ4NS0yNS44MjdhMy41OCAzLjU4IDAgMCAwIDEuNjkzLTMuMDQ0IDMuNTk2IDMuNTk2IDAgMCAwLTEuNzA3LTMuMDQ0TDY1Ljg5IDEuMTczQTMuNjA3IDMuNjA3IDAgMCAwIDYzLjk5My42NFpNMTcuNTY4IDQxLjU2NSA1My43IDY0LjAwNyAxNy41NjcgODYuNDM1Wm00OS45MzQgMjYuNjQ2IDE2LjM4IDEwLjE0My0yMS44NjggMTMuNjFhMy41NTYgMy41NTYgMCAwIDAtMS42OCAzLjA0NGwuMDU1IDIyLjMxOC0zOS40NzctMjQuNTMgMzkuNTg3LTI0LjU3MSAxLjYxLjk5NmEzLjU1OCAzLjU1OCAwIDAgMCAxLjg4NC41MzMgMy41NyAzLjU3IDAgMCAwIDEuODk4LS41MzN6bTQyLjc0IDIuMTcuMDU0IDIwLjQzNi00Mi43MjcgMjYuNTM3LS4wNjgtMjAuMzY2eiIvPjwvc3ZnPg%3D%3D)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjZmZmIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBkPSJNMTE3LjUgMzMuNWwuMy0uMmMtLjYtMS4xLTEuNS0yLjEtMi40LTIuNkw2Ny4xIDIuOWMtLjgtLjUtMS45LS43LTMuMS0uNy0xLjIgMC0yLjMuMy0zLjEuN2wtNDggMjcuOWMtMS43IDEtMi45IDMuNS0yLjkgNS40djU1LjdjMCAxLjEuMiAyLjMuOSAzLjRsLS4yLjFjLjUuOCAxLjIgMS41IDEuOSAxLjlsNDguMiAyNy45Yy44LjUgMS45LjcgMy4xLjcgMS4yIDAgMi4zLS4zIDMuMS0uN2w0OC0yNy45YzEuNy0xIDIuOS0zLjUgMi45LTUuNFYzNi4xYy4xLS44IDAtMS43LS40LTIuNnptLTUzLjUgNzBjLTIxLjggMC0zOS41LTE3LjctMzkuNS0zOS41UzQyLjIgMjQuNSA2NCAyNC41YzE0LjcgMCAyNy41IDguMSAzNC4zIDIwbC0xMyA3LjVDODEuMSA0NC41IDczLjEgMzkuNSA2NCAzOS41Yy0xMy41IDAtMjQuNSAxMS0yNC41IDI0LjVzMTEgMjQuNSAyNC41IDI0LjVjOS4xIDAgMTcuMS01IDIxLjMtMTIuNGwxMi45IDcuNmMtNi44IDExLjgtMTkuNiAxOS44LTM0LjIgMTkuOHpNMTE1IDYyaC0zLjJsLS45IDRoNC4xdjVoLTVsLTEuMiA2aC00LjlsMS4yLTZoLTMuOGwtMS4yIDZoLTQuOGwxLjItNkg5NHYtNWgzLjVsLjktNEg5NHYtNWg1LjNsMS4yLTZoNC45bC0xLjIgNmgzLjhsMS4yLTZoNC44bC0xLjIgNmgyLjJ2NXptLTEyLjcgNGgzLjhsLjktNGgtMy44eiIgZmlsbD0iI2ZmZiIvPjwvc3ZnPg%3D%3D)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat&logo=unity&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSIjZmZmIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMjIuMjgxOSA5LjgyMTFhNS45ODQ3IDUuOTg0NyAwIDAgMC0uNTE1Ny00LjkxMDggNi4wNDYyIDYuMDQ2MiAwIDAgMC02LjUwOTgtMi45QTYuMDY1MSA2LjA2NTEgMCAwIDAgNC45ODA3IDQuMTgxOGE1Ljk4NDcgNS45ODQ3IDAgMCAwLTMuOTk3NyAyLjkgNi4wNDYyIDYuMDQ2MiAwIDAgMCAuNzQyNyA3LjA5NjYgNS45OCA1Ljk4IDAgMCAwIC41MTEgNC45MTA3IDYuMDUxIDYuMDUxIDAgMCAwIDYuNTE0NiAyLjkwMDFBNS45ODQ3IDUuOTg0NyAwIDAgMCAxMy4yNTk5IDI0YTYuMDU1NyA2LjA1NTcgMCAwIDAgNS43NzE4LTQuMjA1OCA1Ljk4OTQgNS45ODk0IDAgMCAwIDMuOTk3Ny0yLjkwMDEgNi4wNTU3IDYuMDU1NyAwIDAgMC0uNzQ3NS03LjA3Mjl6bS05LjAyMiAxMi42MDgxYTQuNDc1NSA0LjQ3NTUgMCAwIDEtMi44NzY0LTEuMDQwOGwuMTQxOS0uMDgwNCA0Ljc3ODMtMi43NTgyYS43OTQ4Ljc5NDggMCAwIDAgLjM5MjctLjY4MTN2LTYuNzM2OWwyLjAyIDEuMTY4NmEuMDcxLjA3MSAwIDAgMSAuMDM4LjA1MnY1LjU4MjZhNC41MDQgNC41MDQgMCAwIDEtNC40OTQ1IDQuNDk0NHptLTkuNjYwNy00LjEyNTRhNC40NzA4IDQuNDcwOCAwIDAgMS0uNTM0Ni0zLjAxMzdsLjE0Mi4wODUyIDQuNzgzIDIuNzU4MmEuNzcxMi43NzEyIDAgMCAwIC43ODA2IDBsNS44NDI4LTMuMzY4NXYyLjMzMjRhLjA4MDQuMDgwNCAwIDAgMS0uMDMzMi4wNjE1TDkuNzQgMTkuOTUwMmE0LjQ5OTIgNC40OTkyIDAgMCAxLTYuMTQwOC0xLjY0NjR6TTIuMzQwOCA3Ljg5NTZhNC40ODUgNC40ODUgMCAwIDEgMi4zNjU1LTEuOTcyOFYxMS42YS43NjY0Ljc2NjQgMCAwIDAgLjM4NzkuNjc2NWw1LjgxNDQgMy4zNTQzLTIuMDIwMSAxLjE2ODVhLjA3NTcuMDc1NyAwIDAgMS0uMDcxIDBsLTQuODMwMy0yLjc4NjVBNC41MDQgNC41MDQgMCAwIDEgMi4zNDA4IDcuODcyem0xNi41OTYzIDMuODU1OEwxMy4xMDM4IDguMzY0IDE1LjExOTIgNy4yYS4wNzU3LjA3NTcgMCAwIDEgLjA3MSAwbDQuODMwMyAyLjc5MTNhNC40OTQ0IDQuNDk0NCAwIDAgMS0uNjc2NSA4LjEwNDJ2LTUuNjc3MmEuNzkuNzkgMCAwIDAtLjQwNy0uNjY3em0yLjAxMDctMy4wMjMxbC0uMTQyLS4wODUyLTQuNzczNS0yLjc4MThhLjc3NTkuNzc1OSAwIDAgMC0uNzg1NCAwTDkuNDA5IDkuMjI5N1Y2Ljg5NzRhLjA2NjIuMDY2MiAwIDAgMSAuMDI4NC0uMDYxNWw0LjgzMDMtMi43ODY2YTQuNDk5MiA0LjQ5OTIgMCAwIDEgNi42ODAyIDQuNjZ6TTguMzA2NSAxMi44NjNsLTIuMDItMS4xNjM4YS4wODA0LjA4MDQgMCAwIDEtLjAzOC0uMDU2N1Y2LjA3NDJhNC40OTkyIDQuNDk5MiAwIDAgMSA3LjM3NTctMy40NTM3bC0uMTQyLjA4MDVMOC43MDQgNS40NTlhLjc5NDguNzk0OCAwIDAgMC0uMzkyNy42ODEzem0xLjA5NzYtMi4zNjU0bDIuNjAyLTEuNDk5OCAyLjYwNjkgMS40OTk4djIuOTk5NGwtMi41OTc0IDEuNDk5Ny0yLjYwNjctMS40OTk3WiIvPjwvc3ZnPg%3D%3D)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![SolidWorks](https://img.shields.io/badge/SolidWorks-CC1F35?style=flat&logo=dassaultsystemes&logoColor=white)

---

### 🧭 Now & Next

| Topic | Details |
|---|---|
| 📍 | Korea · completed the Physical AI program in Nov 2026; seeking robotics software integration, simulation and testing roles |
| 🔧 | Hands-on: ROS 2, C++, Python, Linux, Cartographer, Nav2, MCAP, Gazebo, Isaac Sim, Isaac Lab, MuJoCo, OpenUSD, analytical IK, LeRobot / ACT |
| 🧪 | Current work: AMR integration and operations; bimanual task execution; Isaac Sim assets and replay; Isaac Lab policy evaluation; MuJoCo manipulation and load analysis; quadruped stair climbing and valve opening in MuJoCo; bimanual cable assembly in Isaac Sim |
| 📚 | Start here: [portfolio](https://mmporong-portfolio.vercel.app/) · [AMR code & evaluation](https://github.com/mmporong/jdamr_cube_ros) · [dual-arm robot](https://github.com/mmporong/bimanual-robot) · [Factory Ops Twin](https://github.com/mmporong/factory-ops-twin) · [USD review](https://github.com/mmporong/usd-scene-review) · [Go2 results](https://github.com/mmporong/isaac-walk-rl/blob/main/docs/RESULTS_SUMMARY.md) · [RB-Y1 simulation](https://github.com/mmporong/rby1-tray-lab) · [RL diagnostics](https://github.com/mmporong/rl-triage-agent) · [RBQ stair valve](https://github.com/mmporong/rbq-ship-stair-valve-lab) · [RB-Y1 cable assembly](https://github.com/mmporong/rby1-cable-assembly-lab) |

---

### 📫 Contact

[![Email](https://img.shields.io/badge/Email-mmporong%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mmporong@gmail.com)
[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin-white&logoColor=fff)](https://www.linkedin.com/in/mmporong/)
[![hello, robot](https://img.shields.io/badge/hello%2C_robot-garden-2E7D32?style=flat-square&logo=github&logoColor=white)](https://mmporong.github.io/robotics-garden/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@hardboiledexpress940)
[![Google Play](https://img.shields.io/badge/Google_Play-4FC3F7?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/dev?id=7488802924019572290)
