# Awesome Educational Robotics｜精選教育機器人資源

> 一份重視開源、實作與課堂可用性的教育機器人資源清單。

[English](README.md)

本清單希望協助教師、學生與自學者，從圖形化程式設計一路走到 ROS 2、機器人學習與具身 AI。相較於單純收集連結，我們更在意：能否取得、能否重現、是否有教材，以及使用者實際需要多少預算。

完整資源收錄於[英文主頁](README.md)，本頁提供中文導覽。

## 標記說明

- 🟢 免費且開源
- 🧰 提供硬體設計檔或材料清單
- 🎓 有結構化課程、實驗或作業
- 🧪 不需要實體硬體
- 🧱 支援積木式程式設計
- 🤖 支援 ROS／ROS 2
- 🧠 機器人學習或具身 AI
- 🌏 非英文或多語資源

## 建議學習路線

### 兒童與第一次接觸機器人

1. 使用 Scratch、MakeCode 或 VEXcode VR 理解事件、迴圈與感測器。
2. 以 micro:bit、LEGO、VEX 或 Arduino 相容小車完成循線與避障。
3. 接著學習狀態機和簡單的比例控制。

### Maker 到大學階段

1. 使用 Python 與差速輪小車學習程式設計和基礎電子學。
2. 在 Webots 或 Gazebo 練習定位、控制及路徑規劃。
3. 使用 TurtleBot3、Duckiebot 或自製平台進入 ROS 2。
4. 透過可重現的實驗學習運動學、狀態估測、SLAM 與回授控制。

### 機器人學習與具身 AI

1. 先在 MuJoCo、Isaac Lab 或 ManiSkill 學習操作任務。
2. 使用 LeRobot 收集示範資料並訓練策略。
3. 在模擬環境驗證後，再部署到 SO-100／SO-101 等低成本機械臂。
4. 同時記錄資料集、硬體版本、安全限制和真實世界的失敗案例。

## 精選起點

### 教育平台

- [TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)：模組化 ROS 2 移動機器人，適合導航教學。🟢 🧰 🤖 🎓
- [Duckietown](https://www.duckietown.com/)：以迷你自駕車與城市建構的機器人及 AI 教育生態。🟢 🤖 🎓
- [F1TENTH](https://f1tenth.org/)：包含課程與競賽的開源自駕賽車平台。🟢 🧰 🤖 🎓
- [LeRobot SO-100／SO-101](https://github.com/TheRobotStudio/SO-ARM100)：可搭配 LeRobot 的低成本開源機械臂。🟢 🧰 🧠
- [OpenBot](https://github.com/isl-org/OpenBot)：利用智慧型手機作為小車的感測與運算核心。🟢 🧰

### 免費課程

- [Modern Robotics](https://modernrobotics.northwestern.edu/)：免費教材、影片、程式庫與作業。🟢 🎓
- [MIT Underactuated Robotics](https://underactuated.csail.mit.edu/)：動力學與控制的互動式教材。🟢 🧪 🎓
- [MIT Robotic Manipulation](https://manipulation.csail.mit.edu/)：以 Drake 學習機器人操作的感知、規劃與控制。🟢 🧪 🎓
- [Robotics Simulation Labs](https://github.com/felipenmartins/Robotics-Simulation-Labs)：從循線到路徑規劃的 Webots／Python 實驗。🟢 🧪 🎓

### 中文資源

- [鱼香 ROS](https://fishros.com/)：ROS／ROS 2 中文教學、工具及社群。🌏 🤖
- [Awesome ROS](https://github.com/ps-micro/awesome-ros)：中英文 ROS 與機器人資源清單。🟢 🌏 🤖
- [Awesome Embodied AI CN](https://github.com/a-bo/awesome-embodied-ai-cn)：具身 AI 論文、課程、開源專案、資料集與模擬器中文導覽。🟢 🌏 🧠

## 我們特別想收錄什麼？

- 在台灣或亞洲容易取得的低成本平台
- 可免費使用、可修改及可重製的教材
- 有作業、評量方式或教師指引的完整課程
- 能從模擬器順利銜接到實體硬體的專案
- ROS 2、LeRobot、模仿學習與具身 AI 的入門實作
- 經過實際授課驗證的繁體中文內容

歡迎閱讀[貢獻指南](CONTRIBUTING.md)並提出 Pull Request。
