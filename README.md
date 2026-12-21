<div align="center"><!-- Animated 3D-Style Wave Banner -->
<a href="https://chess-ebon-ten.vercel.app/">
<img src="./banner.svg" width="100%" alt="HumanPressureChess — PeakHumanNet v9.0 Sky Banner" />
</a><br /><!-- Animated Typing Tagline -->
<a href="https://chess-ebon-ten.vercel.app/">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=3200&pause=900&color=10B981&center=true&vCenter=true&width=780&lines=%E2%99%9A+Predicts+What+HUMANS+Actually+Play+Under+Clock+Pressure;%F0%9F%A7%A0+PeakHumanNet+v9.0+Sky+%E2%80%A2+89.9%25+Unseen+Hybrid+Top-5+Accuracy;%E2%9A%A1+Zero+Backend+%E2%80%A2+Single-File+HTML+%E2%80%A2+Stockfish+MultiPV-8+%2B+Syzygy+7pc;%F0%9F%8E%AF+Lichess%2FChess.com-Grade+Game+Review+in+Under+3+Seconds" alt="Typing SVG" />
</a><br /><!-- 3D Glossy Status Badges --><br /><!-- Quick Navigation Bar -->
<h4>
<a href="https://chess-ebon-ten.vercel.app/">🚀 Live App</a>
&nbsp;·&nbsp;
<a href="#-why-humanpressurechess">🧠 Why This Exists</a>
&nbsp;·&nbsp;
<a href="#-benchmark-leaderboard-strictly-unseen-games">📊 Benchmarks</a>
&nbsp;·&nbsp;
<a href="#-system-architecture">⚙️ Architecture</a>
&nbsp;·&nbsp;
<a href="#-keyboard-shortcuts">⌨️ Shortcuts</a>
</h4><br /><!-- Call-to-Action Launch Buttons -->
<a href="https://chess-ebon-ten.vercel.app/">
<img src="https://img.shields.io/badge/%E2%96%B6%20LAUNCH%20LIVE%20APP-chess--ebon--ten.vercel.app-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" height="44" alt="Launch Live App on Vercel" />
</a>
&nbsp;&nbsp;
<a href="https://vercel.com/new/clone?repository-url=https://github.com/vaibhavagarwal46/Chess-Human-Move-Predictor">
<img src="https://img.shields.io/badge/DEPLOY%20YOUR%20OWN-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" height="44" alt="Deploy to Vercel" />
</a></div>🧠 Why HumanPressureChess?Normal chess engines only tell you what a 3600-Elo supercomputer would play. They have no idea what a human actually plays with 8 seconds left on the clock, down a pawn, on a 3-game tilt streak in a Must-Win tiebreak.HumanPressureChess fuses a custom neural network (PeakHumanNet v9.0 Sky), a 6,500-position empirical opening book, and live Stockfish MultiPV-8 + Lichess Cloud + Syzygy 7-piece Tablebase — all running directly in your browser with zero backend at chess-ebon-ten.vercel.app.✨ Live Features<table>
<tr>
<td width="50%" valign="top">
<h3>🎯 Human-Pressure Move Predictor</h3>
<ul>
<li><b>Top-5 Human Move Radar</b> with live board arrows & hover-square previews</li>
<li><b>7 Psychological Pressure Proxies:</b> Panic, Tilt, Overconfidence, Swindle, Fatigue, Caution & Flow</li>
<li><b>Time-Control & Stakes Adaptation:</b> Bullet, Blitz, Rapid, Classical + Normal / Must-Win / Draw OK / Tiebreak</li>
<li><b>Consensus Pill & Trap Detection:</b> Spots <i>Clear Favorite</i>, <i>Split Decision</i>, and natural human traps</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>🔬 Pro Game Review Studio</h3>
<ul>
<li><b>Synchronized Interactive Review Board</b> with mini eval bar, on-square badges & played-vs-SF arrows</li>
<li><b>Chess.com / Lichess Classifications:</b> Brilliant (<code>!!</code>), Great (<code>!</code>), Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss (<code>✕</code>), Blunder (<code>??</code>)</li>
<li><b>Estimated Perf Elo, ACPL & Phase Accuracy</b> (Opening / Middlegame / Endgame)</li>
<li><b>1-Click Controls:</b> <code>Next Mistake →</code>, <code>Preview SF Best</code>, <code>▶ Auto-Play</code>, <code>Retry Position</code>, <code>Annotated PGN</code> & <code>Copy Coach</code></li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🤖 Playable Human AI Bot</h3>
<ul>
<li><b>Plays Like a Real Human</b> at your chosen Elo, time control, and pressure preset</li>
<li><b>Dual Live Match Clocks</b> with format-based increment & flag/timeout detection</li>
<li><b>Premoves & Complete FIDE Rules:</b> Checkmate, Stalemate, 3-Fold Repetition, 50-Move & Insufficient Material</li>
<li><b>Instant Post-Game Modal:</b> 1-click <i>Review This Game</i> right after checkmate or resignation</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>⚡ Grandmaster Analysis Suite</h3>
<ul>
<li><b>Live Chess.com Importer:</b> Fetch any player's recent games by username & review in 1 click</li>
<li><b>Multi-Engine Stack:</b> Lichess Cloud (Depth 40–60 NNUE) + Stockfish.js MultiPV-8 (up to <code>d22</code>) + Syzygy 7-Piece Tablebase</li>
<li><b>Tactical Danger Radar:</b> Highlights hanging & undefended pieces live on the board</li>
<li><b>Board Editor + 5 Themes:</b> Emerald, Walnut, Slate, Marine & Obsidian + Lucena/Philidor/Najdorf presets</li>
</ul>
</td>
</tr>
</table>📊 Benchmark Leaderboard (Strictly Unseen Games)Audited on 24 strictly unseen games (336 unseen plies) across FIDE OTB 2550+ GMs, GM Arena, and Chess.com Live Streams using Stockfish 15.1 NNUE (depth 11, MultiPV 12):Model VersionArchitecture & BookHybrid Top-1Hybrid Top-5FIDE OTB Top-5GM Arena Top-5Streams Top-5Unseen NLLv1.0Baseline MLP—78.3%———2.786v4.0Residual MLP—86.8%———2.496v8.0128×64 + 4.0k Book49.7%85.6%88.6%82.4%83.3%1.621🏆 v9.0 Sky (Current)128×64 + 6.5k Book + Win%-Loss52.1%89.9%89.3%90.2%90.5%1.513Unseen Hybrid Top-5 Accuracy — PeakHumanNet v9.0 Sky
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FIDE OTB 2550+ GMs   ██████████████████░░  89.3%  (Top-1: 55.0%)
GM Arena Games       ██████████████████░░  90.2%  (Top-1: 51.8%)
Chess.com Streams    ██████████████████░░  90.5%  (Top-1: 47.6%)
Pure Human + 6.5k    ██████████████░░░░░░  69.9%  (Zero Stockfish!)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚙️ System Architectureflowchart LR
    A[♟️ Live Board / PGN / Chess.com API] --> B[58-Dim Feature & Pressure Extractor]
    B --> C[🧠 PeakHumanNet v9.0 Sky\nResidual MLP 58→128→64+skip]
    A --> D[📚 6,500-Pos Master Book]
    A --> E[⚡ Hybrid Engine Stack\nLichess Cloud · Stockfish.js · Syzygy 7pc]
    C --> F[🎯 Win%-Loss Calibrated Fusion]
    D --> F
    E --> F
    F --> G[Top-5 Human Radar · Human Bot · Pro Game Review]

🚀 Live App & Vercel DeploymentTry it live right now: https://chess-ebon-ten.vercel.app/To deploy your own copy on Vercel (zero backend, zero build step):Import Chess-Human-Move-Predictor in vercel.com/new.Leave Framework Preset as Other and Build Command empty.Click Deploy — Vercel serves index.html instantly.⌨️ Keyboard Shortcuts<details>
<summary><b>Click to expand full Analysis & Game Review shortcuts</b></summary>KeyAction← / →Step backward / forward 1 ply (works in both Analysis & Game Review)Home / EndJump to starting position / latest moveAToggle Top-5 Human Move arrowsBToggle dashed Stockfish #1 best-move arrowDToggle Tactical Danger Radar (hanging pieces)TCycle 5 board themes (Emerald, Walnut, Slate, Marine, Obsidian)QToggle Guess-the-Human-Move Quiz ModeRight-ClickCancel queued premove in Bot Match mode</details>📂 Project StructureChess-Human-Move-Predictor/
├── index.html     # Complete self-contained web app (UI + Chess Engine + Embedded PeakHumanNet v9.0 Sky)
├── vercel.json    # Vercel static hosting configuration
├── banner.svg     # Animated 3D hero banner for GitHub
└── README.md      # Project documentation

📜 Open-Source Licenses & CreditsStockfish.js (stockfish.js@10.0.2 via CDN): GPL-3.0Tailwind CSS, Chart.js & Three.js (via CDN): MIT LicenseInter & JetBrains Mono Fonts: SIL Open Font LicenseLive Public APIs: Lichess Cloud Eval, Lichess Masters Explorer, Syzygy Tablebase & Chess.com Published Data API<div align="center">
<a href="https://chess-ebon-ten.vercel.app/"><img src="https://img.shields.io/badge/%E2%99%9A%20PLAY%20NOW%20ON%20VERCEL-chess--ebon--ten.vercel.app-10b981?style=for-the-badge&logo=vercel&logoColor=white" alt="Play Now on Vercel" /></a>
<br /><br />
<sub>Built with ♟️ & 🧠 — <a href="https://chess-ebon-ten.vercel.app/">Play Live on Vercel</a> · Star ⭐ this repo if you love chess</sub>
</div>
