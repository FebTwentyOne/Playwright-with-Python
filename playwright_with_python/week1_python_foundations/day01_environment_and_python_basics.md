<h1 align="center">Day 1 — Environment Setup & Python Basics</h1>

<h3 align="center">Week 1 · Python Foundations for Automation</h3>

---

<h2>1. Concept</h2>

<h3>Definition</h3>

<p>A <strong>virtual environment</strong> is an isolated Python installation for one project, so its packages do not clash with other projects or the system Python. Python source code lives in <code>.py</code> files and is executed line by line by the Python interpreter.</p>

---

<h2>2. Detailed Installation Guide</h2>

---

<h3>Step 1 — Install Python 3.11+</h3>

<h4>🪟 Windows</h4>

<ol>
  <li>Go to <a href="https://www.python.org/downloads/windows/">https://www.python.org/downloads/windows/</a></li>
  <li>Click <strong>"Download Python 3.11.x"</strong> (or the latest 3.11+ release).</li>
  <li>Run the downloaded <code>.exe</code> installer.</li>
  <li>⚠️ On the first screen, tick <strong>"Add Python to PATH"</strong> before clicking Install Now.</li>
  <li>Click <strong>Install Now</strong> and wait for the installation to complete.</li>
</ol>

<h4>🍎 macOS</h4>

<ol>
  <li>Go to <a href="https://www.python.org/downloads/macos/">https://www.python.org/downloads/macos/</a></li>
  <li>Click <strong>"Download Python 3.11.x"</strong> (or the latest 3.11+ release).</li>
  <li>Open the downloaded <code>.pkg</code> file and follow the installer steps.</li>
  <li><em>Optional (recommended):</em> Install via Homebrew instead: <code>brew install python@3.11</code></li>
</ol>

---

<h3>Step 2 — Install PyCharm</h3>

<h4>🪟 Windows</h4>

<ol>
  <li>Go to <a href="https://www.jetbrains.com/pycharm/download/">https://www.jetbrains.com/pycharm/download/</a></li>
  <li>Under <strong>Windows</strong>, click <strong>Download</strong> under the <em>Community</em> edition (free).</li>
  <li>Run the downloaded <code>.exe</code> installer.</li>
  <li>On the <em>Installation Options</em> screen, tick:
    <ul>
      <li>✅ <strong>Add "Open Folder as Project"</strong></li>
      <li>✅ <strong>Add launchers dir to the PATH</strong></li>
      <li>✅ <strong>.py</strong> file association</li>
    </ul>
  </li>
  <li>Click <strong>Next → Install</strong> and wait for completion.</li>
</ol>

<h4>🍎 macOS</h4>

<ol>
  <li>Go to <a href="https://www.jetbrains.com/pycharm/download/">https://www.jetbrains.com/pycharm/download/</a></li>
  <li>Under <strong>macOS</strong>, click <strong>Download</strong> under the <em>Community</em> edition (free).</li>
  <li>Open the downloaded <code>.dmg</code> file.</li>
  <li>Drag the <strong>PyCharm</strong> icon into your <strong>Applications</strong> folder.</li>
  <li>Open PyCharm from Applications. If macOS asks you to confirm opening a downloaded app, click <strong>Open</strong>.</li>
</ol>

---

<h3>Step 3 — Create a New Project in PyCharm & Set Up the Structure</h3>

<p>Everything from here — creating the venv, installing packages, creating files — is done entirely inside the <strong>PyCharm Terminal</strong>. No need to open any external terminal, Command Prompt, or PowerShell.</p>

<h4>3a — Create a New Project</h4>

<ol>
  <li>Open PyCharm. On the Welcome screen, click <strong>New Project</strong>.</li>
  <li>In the <em>New Project</em> dialog:
    <ul>
      <li><strong>Location:</strong> Choose where you want the project saved, e.g. <code>C:\Users\YourName\playwright_course</code> (Windows) or <code>/Users/YourName/playwright_course</code> (macOS). The last part of the path is your project name.</li>
      <li>Under <strong>Python Interpreter</strong>, select <strong>"New environment using Virtualenv"</strong>.</li>
      <li>Make sure the <strong>Base interpreter</strong> points to the Python 3.11 you installed in Step 1. It usually auto-detects it.</li>
      <li>Leave the <strong>Location</strong> of the venv as <code>.venv</code> (default inside your project folder).</li>
    </ul>
  </li>
  <li>Click <strong>Create</strong>. PyCharm will create the project folder and automatically set up the <code>.venv</code> virtual environment for you.</li>
</ol>

<h4>3b — Configure the Python Interpreter (verify or change it)</h4>

<ol>
  <li>Go to <strong>File → Settings</strong> (Windows) or <strong>PyCharm → Settings</strong> (macOS).</li>
  <li>In the left panel, navigate to <strong>Project: playwright_course → Python Interpreter</strong>.</li>
  <li>You should see the <code>.venv</code> interpreter listed, e.g. <code>Python 3.11 (playwright_course)</code>.</li>
  <li>If it shows the wrong Python or "No interpreter", click the <strong>gear icon ⚙️ → Add Interpreter → Add Local Interpreter</strong>, choose <strong>Virtualenv Environment → Existing</strong>, and point it to <code>.venv/bin/python</code> (macOS) or <code>.venv\Scripts\python.exe</code> (Windows).</li>
  <li>Click <strong>OK</strong> to save.</li>
</ol>

<h4>3c — Create a <code>tests</code> Directory</h4>

<ol>
  <li>In the <strong>Project panel</strong> on the left, right-click on your project root folder (e.g. <code>playwright_course</code>).</li>
  <li>Select <strong>New → Directory</strong>.</li>
  <li>Type <code>tests</code> and press <strong>Enter</strong>.</li>
  <li>The <code>tests/</code> folder now appears inside your project.</li>
</ol>

<h4>3d — Create a Python File Inside <code>tests</code></h4>

<ol>
  <li>In the <strong>Project panel</strong>, right-click on the <code>tests</code> folder you just created.</li>
  <li>Select <strong>New → Python File</strong>.</li>
  <li>Type the file name, e.g. <code>test_sample</code> (PyCharm adds <code>.py</code> automatically).</li>
  <li>Press <strong>Enter</strong>. The file <code>tests/test_sample.py</code> opens in the editor, ready to write code.</li>
</ol>

<h4>3e — Open the PyCharm Terminal</h4>

<p>All commands from this point forward are run in the <strong>PyCharm Terminal</strong>, which automatically activates your <code>.venv</code>.</p>

<ol>
  <li>At the bottom of the PyCharm window, click the <strong>Terminal</strong> tab. If you don't see it, go to <strong>View → Tool Windows → Terminal</strong>.</li>
  <li>The terminal opens at your project root and your prompt will show <code>(.venv)</code> — confirming the virtual environment is already active.</li>
  <li>You are now ready to run all install commands directly here.</li>
</ol>

> 💡 **Note:** PyCharm Terminal auto-activates the project's `.venv` every time you open it. You never need to manually activate it.

---

<h3>Step 4 — Install pytest</h3>

<p>Run the following in the <strong>PyCharm Terminal</strong>:</p>

```bash
pip install pytest
```

<p>Verify the installation:</p>

```bash
pytest --version
```

---

<h3>Step 5 — Install Playwright</h3>

<p>Run the following in the <strong>PyCharm Terminal</strong>:</p>

```bash
pip install playwright
playwright install
pip install pytest-playwright
```

<ul>
  <li><code>pip install playwright</code> — installs the Playwright Python package.</li>
  <li><code>playwright install</code> — downloads the browser binaries (Chromium, Firefox, WebKit). This may take a minute.</li>
  <li><code>pip install pytest-playwright</code> — installs the pytest plugin so you can run Playwright tests with pytest.</li>
</ul>

<p>Verify:</p>

```bash
playwright --version
```

---

<h3>Step 6 — Create & Activate a Virtual Environment (manual method — for reference)</h3>

<p>PyCharm creates the venv for you automatically (Step 3a). But if you ever need to create one manually from the PyCharm Terminal:</p>

<h4>🪟 Windows (PyCharm Terminal)</h4>

```bash
python -m venv .venv
.venv\Scripts\activate
```

<h4>🍎 macOS (PyCharm Terminal)</h4>

```bash
python3 -m venv .venv
source .venv/bin/activate
```

<p>Your prompt will show <code>(.venv)</code> when active.</p>

---

<h3>Step 7 — Install All Packages at Once (shortcut)</h3>

<p>If you want to install everything in one go from the <strong>PyCharm Terminal</strong>:</p>

```bash
pip install requests playwright pytest pytest-playwright
playwright install
```

<p>All packages land only inside <code>.venv/</code> and do not affect other projects.</p>

---

<h2>3. Working Session (hands-on)</h2>

<h3>Setup / prerequisites</h3>

<ul>
  <li>Complete Steps 1–3 above: Python installed, PyCharm installed, project created with <code>.venv</code>, <code>tests/</code> directory created.</li>
  <li>Open the <strong>PyCharm Terminal</strong> — it auto-activates <code>(.venv)</code>.</li>
</ul>

<h3>Step-by-step</h3>

<ol>
  <li>Confirm the venv is active — your PyCharm Terminal prompt shows <code>(.venv)</code>.</li>
  <li>In the Project panel, right-click the project root → <strong>New → Python File</strong> → name it <code>hello_automation</code>. Add this line and run it with the green ▶ button:
    <pre>print("Hello, automation world!")</pre>
  </li>
  <li>Right-click the <code>tests/</code> folder → <strong>New → Python File</strong> → name it <code>intro</code>. Add the code from Step 8 and run it.</li>
</ol>

<h3>How to verify</h3>

<ul>
  <li>In the PyCharm Terminal: <code>pip list</code> shows <code>requests</code> inside the venv.</li>
  <li>Both scripts run and print the expected output.</li>
  <li>To deactivate the venv manually: type <code>deactivate</code> in the PyCharm Terminal.</li>
</ul>

---

<h2>4. Homework</h2>

> ⚠️ **Work these out yourself — no solutions are provided here.**

<h3>📖 Reading (brief)</h3>

<p><strong>PEP</strong> stands for <strong>Python Enhancement Proposal</strong>. It's a design document that describes new features, processes, or guidelines for the Python language. PEP 8 specifically is the style guide for writing clean, readable Python code.</p>

<p>Read PEP 8 naming conventions (variables, functions) — about 10 minutes: <a href="https://peps.python.org/pep-0008/">https://peps.python.org/pep-0008/</a></p>

---

<sub>Part of the [45-Day Playwright with Python](../README.md) course · Day 1 of 45</sub>
