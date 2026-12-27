# Flowersea · Quantum KOF: Gaussian Boson Sampling Chronicles

**Flowersea** is a *King of Fighters* (KOF)-inspired 2D arcade fighting game driven directly by **continuous-variable quantum optics and Gaussian Boson Sampling (GBS)** as its underlying combat decision engine. Every strike, dash combo, photon guard counter, and high-energy overload stagger is sampled in real time from genuine quantum measurement outcomes of four squeezed vacuum modes interfering through a linear beam-splitter network into four 1-to-2 split threshold single-photon detector arrays.

<p align="center">
  <img src="assets/gameplay.png" alt="Flowersea Gameplay Arena and Real-Time GBS Optical Circuit" width="960" />
</p>

---

## 1. Quantum Optical Physics Engine

The simulator follows standard continuous-variable Gaussian state conventions: $\hbar = 2$, `xxpp` quadrature ordering ($\hat{\mathbf{R}} = (\hat{x}_0,\dots,\hat{x}_{N-1},\hat{p}_0,\dots,\hat{p}_{N-1})^T$), and unit identity covariance matrix $I_{2N}$ for the vacuum state.

The end-to-end photonic apparatus comprises four cascaded stages across $4 + 4 = 8$ bosonic modes:

1. **Four Continuous-Variable Squeezed Vacuum Inputs**:  
   Each primary input mode $m \in \lbrace 1, 2, 3, 4 \rbrace$ is prepared in a single-mode squeezed vacuum state $\hat{S}_m(r_m e^{i\phi_m})\lvert 0\rangle$, with mean injected photon number $\langle \hat{n}_m \rangle = \sinh^2 r_m$.
2. **Four-Mode Universal Beam-Splitter Interferometer (Clements Mesh)**:  
   The four squeezed beams propagate through a 4-layer Clements linear-optical mesh composed of 6 tunable beam splitters $\text{BS}(\theta_i, \varphi_i)$, subject to end-to-end optical power transmittance and detection efficiency $\eta \in (0, 1]$.
3. **Four 1-to-2 Split Single-Photon Detection Ports (Pseudo-PNR Threshold Array)**:  
   Each of the 4 interferometer output ports is mixed with an auxiliary vacuum mode on a balanced 50:50 beam splitter, fanning out into **8 threshold single-photon detectors** with POVM elements $\Pi_0 = \lvert 0\rangle\langle 0\rvert$ and $\Pi_1 = I - \lvert 0\rangle\langle 0\rvert$.
4. **Truncation-Free Analytical Torontonian Distribution & Real-Time Sampling**:  
   For any detector mode subset $S \subseteq \lbrace 0,\dots,7 \rbrace$, the joint zero-photon projection probability is obtained analytically from the principal submatrix of the Gaussian covariance matrix:

   $$
   P(\mathbf{n}_S = \mathbf{0}) = \frac{1}{\sqrt{\det\left(\frac{\Sigma_S + I_{2\lvert S\rvert}}{2}\right)}}
   $$

   Applying a Fast Möbius Transform (inclusion–exclusion principle) over all $2^8 = 256$ subsets yields the exact 256-pattern click distribution in `< 1 ms` with zero Fock-space truncation error, driving 60 FPS arcade combat in real time.

---

## 2. Single-Photon Detector to Fighter Action Mapping

At each detection port (`Port 1` – `Port 4`), the 1-to-2 split detectors map cleanly onto **Movement / Stance (Detector 1)** and **Combat Technique (Detector 2)**:

| Detection Port | Detector 1 (Movement / Stance) | Detector 2 (Combat Technique) | Same-Port Two-Photon Bunching Combo ($n_k \ge 2$) |
| :---: | :--- | :--- | :--- |
| **Port 1** | `D1-1`: **Forward Advance** | `D1-2`: **Punch** | `6A` **Blitz Rush Punch** (high-damage lunging strike) |
| **Port 2** | `D2-1`: **Backward Retreat** | `D2-2`: **Kick** | `4B` **Retreat Spin Counter Kick** (evasive zoning kick) |
| **Port 3** | `D3-1`: **Jump** | `D3-2`: **Guard** | `8C` **Aerial Photon Absolute Barrier** (invincible air guard) |
| **Port 4** | `D4-1`: **Crouch** | `D4-2`: **Character Special** | `2D` **Super Art: Gaussian Torrent Beam** (piercing laser cannon) |

### Natural Isomorphism Between Quantum Phenomena and Arcade Mechanics

- **Single-Photon Anti-Coincidence → Footwork or Neutral Strike**: When only 1 photon exits a port, splitting at the 50:50 beam splitter triggers *either* Detector 1 (pure movement) *or* Detector 2 (neutral punch/kick/shield/squeezed wave), never both simultaneously.
- **Same-Port Photon Bunching ($g^{(2)} > 1$) → Synchronized Port Combos**: Squeezed states generate photon pairs; steering multi-photon amplitudes into a single output port boosts simultaneous `Dk-1 & Dk-2` clicks well above the coherent-light baseline, unleashing the same-port bunching combos above.
- **Cross-Port Multimode Entanglement → Cross-Channel Special Moves**: Engineering a two-mode squeezed entangled state across Ports 2 and 3 ($\Delta\phi = \pi$, 50:50 mixing) strongly amplifies cross-port coincidences `D3-1 + D2-2` (**`8B` Dive Kick**) and `D2-1 + D3-2` (**`4C` Retreat Barrier**); similarly, `D4-1 + D1-2` triggers an anti-air **Rising Uppercut (`2A`)**, and `D4-1 + D2-2` triggers a low **Sweep Kick (`2B`)**.
- **Opposing-Momentum Destructive Cancellation**: Simultaneous `Forward + Backward` (or `Jump + Crouch`) clicks cancel opposing displacements into a grounded focus stance.
- **All-Vacuum Projection `[0000 | 0000]` → Vacuum Breathing**: The fighter holds a neutral stance and recovers photon super meter (`+7`).
- **Multi-Photon Saturation ($\ge 5$ Simultaneous Clicks) → Quantum Overload Stagger (`OVERLOAD`)**: Crank squeezing parameters $r_1..r_4$ too high and multi-detector saturation spikes, locking the fighter in decoherence arc stagger with bonus counter-hit vulnerability—creating a core tactical trade-off between squeezing gain and overload risk.

---

## 3. Game Modes and Controls

Switch freely between two core modes from the top toolbar:

1. **🎮 Player Manual Control vs. GBS Quantum AI**
   - **P1 Keyboard Controls**: `A / D` (or `← / →`) Retreat / Advance, `W` (`↑`) Jump, `S` (`↓`) Crouch, `J` Punch, `K` Kick, `L` Photon Guard, `U` (or `I`) Character Special (supports `6J` Blitz Punch, `2J` Anti-Air Uppercut, `2K` Low Sweep, `Jump + K` Dive Kick, `L + J` Armored Parry Counter, and `2U` Super Art: Gaussian Torrent Beam).
   - **P2 Quantum AI**: Driven by live GBS single-photon click samples. With **Adaptive Optical Control** enabled, the AI dynamically reconfigures interferometer angles based on spacing, opponent jump-ins, and meter; uncheck it to lock or manually tune P2's optical circuit.
2. **🔬 Dual GBS Optical Circuit Duel**
   - Both P1 and P2 are driven autonomously by their respective 4-mode GBS circuits. Use the optical bench console on the right to switch among 6 quantum tactical presets (Balanced Interference, Port-1 Bunching, Two-Mode Entanglement, Port-4 Meter Charge, Low-Squeezing Defense, Extreme High Squeezing) or fine-tune $r_1..r_4$, $\theta_1..\theta_6$, $\phi_3$, and efficiency $\eta$ in real time.

---

## 4. Repository Structure and Quick Start

```text
flowersea/
├── flowersea.html            # ★ Zero-dependency standalone HTML edition (double-click to play in any browser)
├── pyproject.toml            # Optional Python package and test configuration
├── assets/
│   └── gameplay.png          # Gameplay arena and real-time GBS optical circuit screenshot
├── engine/
│   ├── __init__.py
│   ├── gaussian.py           # Continuous-variable Gaussian state and exact Torontonian distribution engine
│   └── gbs_fighter.py        # 4-mode GBS + 4x(1:2) detector apparatus, 256-pattern decoder, and adaptive AI
├── static/
│   ├── index.html            # Frontend page for the Python HTTP server edition
│   ├── style.css             # Cyber-photonic arcade styling
│   └── game.js               # 60 FPS combat physics loop and live GBS optical pulse renderer
├── tests/
│   └── test_gbs_fighter.py   # Physics accuracy benchmarks and 256-pattern action decoder unit tests
├── server.py                 # Optional local multi-threaded Python HTTP backend server
├── LICENSE                   # Apache-2.0 open-source license
└── README.md
```

### Playing the Zero-Install HTML Edition (Recommended)

#### Option 1: Play Directly Online in Your Browser (GitHub Pages)

Click the live GitHub Pages deployment to play immediately with no download or installation required:

- **Play Online**: https://getlindu.github.io/flowersea/flowersea.html

*(If deploying on your own fork: open `Settings → Pages`, set `Build and deployment → Branch` to `main` and `/ (root)`, click `Save`, and open `https://<your-username>.github.io/flowersea/flowersea.html`.)*

#### Option 2: Download and Play Offline Locally

> **Note**: Clicking `flowersea.html` directly inside GitHub's code viewer displays raw HTML source rather than rendering the page.

1. Open **[`flowersea.html`](flowersea.html)** on GitHub and click the **`Download raw file` (`↓`)** button in the top-right corner of the code view (or clone / download the repository ZIP);
2. **Double-click `flowersea.html`** on your computer to launch the game in Edge, Chrome, Safari, or Firefox.

> The standalone single file embeds a native JavaScript Cholesky–Torontonian solver (matching double-precision NumPy within `< 1e-14` in `< 0.2 ms` per 256-state update) together with Web Audio synthesized arcade and photon-click sound effects—no Python installation or internet connection needed.

---

### Optional: Python Local Backend Server and Physics Unit Tests

From the repository root (with [`uv`](https://docs.astral.sh/uv/) installed):

```bash
# Start the local Python HTTP server and open the browser (default: http://127.0.0.1:8765)
uv run --script server.py --open

# Run Gaussian quantum optics benchmarks and 256-state action decoding unit tests
uv run --script tests/test_gbs_fighter.py
```
