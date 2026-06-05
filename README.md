# VLM Self-Healing UI Testing via Vision-Language Models 👁️🤖

## 📌 Overview
**VLM Self-Healing UI Testing** is an advanced, code-independent frontend testing framework that leverages multi-modal Vision-Language Models (VLMs) to execute robust, self-healing end-to-end interface testing loops.

Traditional test automation suites (such as Selenium, Cypress, or Playwright) rely heavily on DOM structural selectors like element IDs, CSS classes, or precise XPaths. When developers ship new features, refactor layouts, or use single-page application frameworks that scramble attributes at runtime, traditional test suites break. 

**This framework eliminates DOM dependencies by interacting with interfaces exactly how humans do: through visual processing and relative coordinate manipulation.**

---

## 🏗️ Multi-Agent Architecture

The pipeline orchestrates two distinct agent personas with unique system configurations and operational boundaries managed by a central **Antigravity Orchestrator**:

| Persona | Core Security Capabilities | Operational System Tools |
| :--- | :--- | :--- |
| **Agent 1: The Attacker** | • Automated SAST & AST Code Scanning<br>• Vulnerability Fuzzing & Exploit Generation<br>• Final Patch Verification Loops | • Native CLI Execution (Terminal)<br>• Automated File System Inspection |
| **Agent 2: The Defender** | • Threat Telemetry & Log Parsing<br>• Secure Atomic Code Refactoring<br>• Frontend Regression Testing | • Code Editor File-Write Privileges<br>• Dynamic Browser Automation |

---

## ⚙️ Pipeline Lifecycle

Instead of traversing an HTML DOM code tree, the pipeline treats the viewport canvas as a raw pixel matrix, processing interface interactions through an intelligent multi-modal vision loop:

1. **Visual Capture:** The framework initiates a headless browser agent to capture an instantaneous canvas snapshot (`live_viewport.png`).
2. **Multi-Modal Inference:** The raw screenshot is parsed by a Vision-Language Core model. Given a plain-text instruction (e.g., *"Click the Sign In button"*), the model maps visual boundaries without inspecting source code.
3. **Centroid Calculation:** The system determines the relative object bounding box and calculates its exact center coordinate sequence `[X_center, Y_center]`.
4. **Coordinate Actuation:** The underlying automation harness moves a hardware/browser mouse simulation directly to the calculated pixel location to trigger events.
5. **Reinforcement Verification:** A post-action screenshot is taken and visually delta-compared to ensure an explicit UI state transition (like a success banner popping up) occurred as expected.

---

## 📁 Project Structure
```text
VLM Self-Healing UI Testing/
├── artifacts/                   # Vision telemetry & JSON execution data
│   └── vlm_test_output.json     # Final validation payload schema
├── orchestrator/                # VLM Core instruction & tracking code
│   └── vlm_ui_tester.py         # Multi-modal coordination logic
└── testbed_ui/                  # Target interface sandbox
    └── index.html               # Web view with an aggressive built-in DOM scrambler
🛠️ Simulating a Volatile Testing Environment
The target sandbox (testbed_ui/index.html) contains a runtime script that mutates element attributes dynamically on every single page load:

HTML
<button id="btn_submit_initial">Sign In</button>

<button id="scrambled_id_8421">Sign In</button>
While this mutation forces traditional script selectors to throw a TimeoutException or ElementNotFound error, VLM Self-Healing UI Testing maps the button boundary perfectly because its physical pixel presentation on screen remains uniform.

💻 Running the Testbed
Installation
Ensure your execution ecosystem features standard Python 3 capabilities:

Bash
pip install flask sqlite3
Execution
Trigger the self-healing multi-modal runtime orchestration loop:

Bash
python orchestrator/vlm_ui_tester.py
