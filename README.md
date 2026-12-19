# ⚡ Lag Test Studio

<p align="center">
  <strong>A browser-based performance testing and stress-testing dashboard.</strong>
  <br />
  Measure frame rates, CPU workload, rendering performance and interface responsiveness.
</p>

<p align="center">
  <a href="https://negatyww.github.io/lag-test/">
    <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Open-38BDF8?style=for-the-badge" alt="Live Demo">
  </a>
  <img src="https://img.shields.io/badge/HTML5-Canvas-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Platform-Web-64748B?style=for-the-badge" alt="Platform">
</p>

---

## ✨ Overview

**Lag Test Studio** is a lightweight browser-based performance testing dashboard designed to explore system performance under different workloads.

It combines real-time FPS monitoring, CPU-intensive JavaScript calculations, canvas-based rendering stress tests and interface responsiveness measurements in one interactive interface.

No installation is required. Open the website and start testing.

## 🚀 Features

### 📊 FPS & Frame Time Monitoring
- Real-time FPS measurement.
- Average, minimum and maximum FPS.
- Frame Time measurement in milliseconds.
- Live performance history graph.
- Frame pacing visualization.

### 🧠 CPU / JavaScript Stress Test
- Prime number calculations.
- Large array sorting benchmarks.
- Mixed computational workload.
- Adjustable workload intensity.
- Single-run and continuous testing modes.
- Execution time and completed cycle counters.

### 🎨 GPU / Rendering Stress Test
- Animated particle rendering.
- Adjustable particle count.
- Multiple particle presets.
- High-load stress mode.
- Optional shadows and glow effects.
- Real-time canvas preview.

### ⚡ Input Lag & UI Responsiveness
- Click-to-render response measurement.
- Keyboard input responsiveness monitoring.
- Main thread delay detection.
- Frame stutter tracking.
- Automatic detection of delays exceeding 50 ms.
- Recent event log.

### 🎛️ Global Controls
- Light, Medium and Extreme presets.
- Start and pause workloads.
- Stop All button.
- Reset statistics.
- Live system status.
- Logical processor count detection.

## 🖥️ Live Demo

**Try it here:**

https://negatyww.github.io/lag-test/

## 📦 Installation

Lag Test Studio is a static web application.

You can run it locally without installing dependencies.

1. Clone the repository:

   ```bash
   git clone https://github.com/Negatyww/lag-test.git
   ```

2. Open the project directory:

   ```bash
   cd lag-test
   ```

3. Open `index.html` in your browser.

Alternatively, use the public GitHub Pages deployment.

## 🛠️ Technology

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS | Styling and animations |
| JavaScript | Benchmark logic |
| Canvas 2D | Particle rendering and charts |
| Tailwind CSS | UI styling |
| requestAnimationFrame | Frame timing and animation |

The application uses browser APIs and performs its tests locally in the browser.

## ⚠️ Important Notes

- Extreme workloads can temporarily make the browser unresponsive.
- High particle counts and intensive CPU calculations may cause significant performance drops.
- Results depend on the browser, hardware, background applications and power settings.
- Browser-based measurements are not equivalent to dedicated hardware benchmarks.
- The application does not directly measure CPU/GPU temperature or power consumption.

Use **Stop All** whenever you want to end active workloads.

## 📄 License

No license has currently been specified for this repository.

---

<p align="center">
  <strong>Lag Test Studio</strong>
  <br />
  Built for performance testing and experimentation.
  <br /><br />
  <a href="https://github.com/Negatyww/lag-test">GitHub Repository</a>
  ·
  <a href="https://negatyww.github.io/lag-test/">Live Demo</a>
</p>
