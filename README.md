<div align="center">

<h1>♟️ HumanPressureChess</h1>
<h3>AI Human-Move Predictor &nbsp;·&nbsp; Pro Game Review Studio &nbsp;·&nbsp; 3D Broadcast Board</h3>

<a href="https://chess-ebon-ten.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=19&duration=3000&pause=900&color=10B981&center=true&vCenter=true&width=760&lines=%E2%99%9A+Predicts+What+HUMANS+Actually+Play+Under+Clock+Pressure;%F0%9F%A7%A0+PeakHumanNet+v10.0+%E2%80%A2+89.9%25+Unseen+Hybrid+Top-5+Accuracy;%E2%9A%A1+Zero+Backend+%E2%80%A2+Multi-Thread+Stockfish+19+NNUE+%2B+Syzygy+7pc;%F0%9F%8E%AF+CAPS2-Calibrated+Game+Review+%2B+3D+Broadcast+Board" alt="HumanPressureChess Typing Tagline" />
</a>

<br />

<img src="https://img.shields.io/badge/UNSEEN%20TOP--5-89.9%25-22c55e?style=for-the-badge" alt="89.9% Unseen Top-5" />
<img src="https://img.shields.io/badge/MASTER%20BOOK-6%2C500%20POSITIONS-f59e0b?style=for-the-badge" alt="6,500 Position Book" />
<img src="https://img.shields.io/badge/ENGINE-STOCKFISH%2019%20NNUE%20%2B%20SYZYGY%207PC-0ea5e9?style=for-the-badge" alt="Stockfish 19 NNUE + Syzygy 7pc" />
<img src="https://img.shields.io/badge/UI-3D%20BROADCAST%20SANCTUARY-a855f7?style=for-the-badge" alt="3D Broadcast Sanctuary" />

<br /><br />

<a href="https://chess-ebon-ten.vercel.app/">
  <img src="https://img.shields.io/badge/%E2%96%B6%20%20SEE%20LIVE-10b981?style=for-the-badge&logo=vercel&logoColor=white" height="44" alt="See Live" />
</a>

<br /><br />

<sub>
  <a href="#-why-humanpressurechess">🧠 Why This Exists</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#-live-features">✨ Features</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#-benchmark-leaderboard-strictly-unseen-games">📊 Benchmarks</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#-system-architecture">⚙️ Architecture</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#-keyboard-shortcuts">⌨️ Shortcuts</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#-deployment">🚀 Deploy</a>
</sub>

</div>

## 🧠 Why HumanPressureChess?

Normal chess engines only tell you what a 3600-Elo supercomputer would play. They have no idea what a human actually plays with **8 seconds left on the clock**, down a pawn, on a **3-game tilt streak** in a Must-Win tiebreak.

**HumanPressureChess** fuses **PeakHumanNet** (a neural residual MLP with endgame/scramble psychology priors), a **6,500-position empirical opening book**, and **Multi-Threaded Stockfish 19 NNUE + Cloud Eval + Syzygy 7-piece Tablebase** — wrapped inside an interactive **3D Chess Sanctuary & Broadcast Studio** running entirely in your browser with **zero backend** at [chess-ebon-ten.vercel.app](https://chess-ebon-ten.vercel.app/).

## ✨ Live Features

<table>
<tr>
<td width="50%" valign="top">
<h3>🎯 Human-Pressure Move Predictor</h3>
<ul>
  <li><b>Top-5 Human Move Radar</b> with live board arrows &amp; hover-square previews</li>
  <li><b>7 Psychological Pressure Proxies:</b> Panic, Tilt, Overconfidence, Swindle, Fatigue, Caution &amp; Flow</li>
  <li><b>Time-Control &amp; Stakes Adaptation:</b> Bullet, Blitz, Rapid, Classical + Normal / Must-Win / Draw OK / Tiebreak</li>
  <li><b>Endgame &amp; Scramble Priors:</b> King activity, passed-pawn pushes, and &lt;15s forcing move bias</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>🔬 CAPS2-Calibrated Game Review</h3>
<ul>
  <li><b>Multi-Thread Stockfish 19 NNUE</b> with <code>UCI_AnalyseMode</code>, <code>UCI_ShowWDL</code>, persistent transposition table &amp; retrograde MultiPV-3 pass</li>
  <li><b>Exact Root <code>searchmoves</code> Verification:</b> Evaluates critical non-top-3 moves at the same depth &amp; hash state (up to <b>d22</b> on desktop) + 3-ply sacrifice quiescence walk</li>
  <li><b>CAPS2 Accuracy Calibration:</b> 1.5% NNUE deadzone, smooth mate clamping (99.9% / 99.5% / 99.0%), MultiPV spread difficulty weighting &amp; 0.1× weight on forced moves</li>
  <li><b>10-Tier Scorecard &amp; W/D/L Bars:</b> Brilliant (<code>!!</code>), Great (<code>!</code>), Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss (<code>✕</code>), Blunder (<code>??</code>) + <code>▶ Play Out</code> refutations</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🎭 3D Cinema &amp; Broadcast UI</h3>
<ul>
  <li><b>3D Cinema Opening Intro:</b> Orbiting Golden King, Obsidian Queen &amp; Knight over a glowing 3D chessboard with <i>Enter the Arena</i> &amp; 5s auto-entry (plus <code>▶ Intro</code> replay)</li>
  <li><b>14-Piece Floating 3D Chess Sanctuary:</b> Sculptural lathe-turned Staunton pieces with parallax &amp; 4 live Studio lighting themes (Obsidian Emerald, Cyber Neon, Royal Gold, Crimson Noir)</li>
  <li><b>Interactive 3D Broadcast Board:</b> Toggle 2D/3D with procedural Staunton pieces, curved volumetric arrows, click-to-move raycasting, right-drag orbit &amp; camera presets (<code>Broadcast</code>, <code>Top</code>, <code>Cinema</code>)</li>
  <li><b>Live Broadcast Player Strips &amp; Zen Mode:</b> Material advantage badges, eval-reactive ambient halo &amp; distraction-free Focus Mode (<code>Z</code>)</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>🤖 Human AI Bot &amp; GM Suite</h3>
<ul>
  <li><b>Playable Human AI Bot</b> at your chosen Elo, time control &amp; pressure preset with dual clocks &amp; premoves</li>
  <li><b>Dual Public Player Importer:</b> Fetch recent games by username &amp; review in 1 click</li>
  <li><b>7-Motif Tactical Coach &amp; Danger Radar:</b> Pins, skewers, forks, back-rank checks, 7th-rank passed pawns &amp; hanging pieces</li>
  <li><b>IndexedDB Cache &amp; 6 Board Themes:</b> Instant repeat reviews + Emerald, Walnut, Obsidian Gold, Royal Mahogany, Slate &amp; Marine</li>
</ul>
</td>
</tr>
</table>

## 📊 Benchmark Leaderboard (Strictly Unseen Games)

Audited on **24 strictly unseen games (336 unseen plies)** across FIDE OTB 2550+ GMs, GM Arena, and live master streams:

| Model Version | Architecture &amp; Book | Hybrid Top-1 | Hybrid Top-5 | FIDE OTB Top-5 | GM Arena Top-5 | Streams Top-5 | Unseen NLL |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| v1.0 | Baseline MLP | — | 78.3% | — | — | — | 2.786 |
| v4.0 | Residual MLP | — | 86.8% | — | — | — | 2.496 |
| v8.0 | 128×64 + 4.0k Book | 49.7% | 85.6% | 88.6% | 82.4% | 83.3% | 1.621 |
| **🏆 v9.0 Sky (Base Weights)** | **128×64 + 6.5k Book + Win%-Loss** | **52.1%** | **89.9%** | **89.3%** | **90.2%** | **90.5%** | **1.513** |

```text
Unseen Hybrid Top-5 Accuracy — Embedded Neural Weights
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FIDE OTB 2550+ GMs   ██████████████████░░  89.3%  (Top-1: 55.0%)
GM Arena Games       ██████████████████░░  90.2%  (Top-1: 51.8%)
Live Streams         ██████████████████░░  90.5%  (Top-1: 47.6%)
Pure Human + 6.5k    ██████████████░░░░░░  69.9%  (Zero Engine!)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
