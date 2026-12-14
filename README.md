# 翼型極曲線實驗室 Airfoil Polar Lab

單一自包含 `index.html`（零外部相依），繁體中文介面，手機優先響應式。

## 功能
- Hess–Smith 源／渦流面板法（vortex panel method）：NACA 四位數翼型、Kutta 條件、LU 分解重用，求表面 Cp 與無黏 Cl/Cm。
- 邊界層積分：Thwaites 層流積分（λ 分離判準）、Michel 轉捩準則、簡化 Head 式紊流夾帶／Ludwieg–Tillmann 摩擦律、Squire–Young 尾跡阻力。
- 黏性–無黏耦合迭代：分離點前移造成有效攻角衰減（去彎），模擬失速；輸出 Cl/Cd 極曲線、Cl,max 與失速攻角、最佳升阻比。
- 可調翼型、攻角、Re、面板數、強制轉捩位置；Cp 圖、極曲線圖、邊界層診斷表。
- `window.__app` 暴露 `nacaGeometry/buildPanels/panelSolve/boundaryLayer/analyse/polar` 供測試。

## 免責聲明
非營利教育用途。面板法＋積分邊界層為近似／教學模型，失速與分離為簡化示意，結果不可用於真實飛行器設計、製造或飛安判斷。
