[text](url)Welcome to the Anna-University-fem-fea-android-app-game-ChatGPT-assembly-GST-sparse-matrix-wrong-but-beautiful- wiki!


<h1>🏗️ FEM GST VISUALIZER — USER GUIDE</h1>
<hr />
<h1>🧠 BASIC IDEA</h1>
<p>The program demonstrates how <strong>Finite Element Method (FEM)</strong> assembles a <strong>Global Stiffness Matrix (GST)</strong> from smaller <strong>Element Matrices</strong>.</p>
<ul>
<li>Each element has a <strong>local matrix</strong></li>
<li>Each element has a <strong>DOF mapping</strong></li>
<li>These are combined into one <strong>global matrix</strong></li>
</ul>
<hr />
<h1>🔹 SMALL MATRIX (LOCAL ELEMENT)</h1>
<p>Each element has its own matrix:</p>
<pre><code>[ k11  k12 ]
[ k21  k22 ]
</code></pre>
<p>This is called the <strong>Element Stiffness Matrix (ke)</strong></p>
<hr />
<h1>🔹 BIG MATRIX (GLOBAL MATRIX)</h1>
<p>All elements combine into:</p>
<pre><code>[ K11 K12 K13 ... ]
[ K21 K22 K23 ... ]
[ ...             ]
</code></pre>
<p>This is the <strong>Global Stiffness Matrix (GST)</strong></p>
<hr />
<h1>🔹 CORE FORMULA</h1>
<pre><code>K[global_i][global_j] += ke[local_r][local_c]
</code></pre>
<hr />
<h1>🧭 HOW TO USE</h1>
<hr />
<h2>🟢 STEP 1 — SET GST SIZE</h2>
<p>Click <strong>GST</strong></p>
<p>Enter a number (example: 4)</p>
<p>👉 Creates a 4×4 global matrix</p>
<hr />
<h2>🟢 STEP 2 — SET NUMBER OF ELEMENTS</h2>
<p>Click <strong>ELEMENTS</strong></p>
<p>Enter number (example: 2)</p>
<hr />
<h2>🟢 STEP 3 — SELECT ELEMENT</h2>
<p>Click element box (1, 2, 3...)</p>
<hr />
<h2>🟢 STEP 4 — SET ELEMENT SIZE</h2>
<p>Click <strong>SIZE</strong></p>
<p>Enter size (example: 2)</p>
<hr />
<h2>🟢 STEP 5 — ENTER LOCAL MATRIX</h2>
<p>Click each cell and enter values</p>
<p>Example:</p>
<pre><code>[ 10  -10 ]
[ -10  10 ]
</code></pre>
<hr />
<h2>🟢 STEP 6 — ENTER DOF MAPPING</h2>
<p>Example:</p>
<pre><code>[1, 2]
</code></pre>
<p>Meaning:</p>
<pre><code>local 1 → global 1
local 2 → global 2
</code></pre>
<hr />
<h2>🟢 STEP 7 — REPEAT FOR ALL ELEMENTS</h2>
<hr />
<h2>🟢 STEP 8 — CLICK FINISH</h2>
<p>Locks all inputs</p>
<hr />
<h2>🟢 STEP 9 — CLICK ASSEMBLE</h2>
<ul>
<li>Step-by-step assembly starts</li>
<li>Each contribution is highlighted</li>
<li>Global matrix updates live</li>
</ul>
<hr />
<h1>⚙️ AUTO OPTIONS</h1>
<hr />
<h2>🔹 AUTO MAT</h2>
<p>Fills matrix with random values</p>
<h2>🔹 AUTO DOF</h2>
<p>Assigns random DOF mapping</p>
<h2>🔹 AUTO BAND</h2>
<p>Assigns sequential DOF (banded FEM structure)</p>
<hr />
<h1>📚 SYSTEM STRUCTURE</h1>
<hr />
<h2>🔹 App</h2>
<p>Controls UI and workflow</p>
<hr />
<h2>🔹 Element</h2>
<p>Stores:</p>
<ul>
<li>Local matrix (ke)</li>
<li>DOF mapping</li>
<li>Assembly state</li>
</ul>
<hr />
<h2>🔹 GlobalMatrix</h2>
<p>Stores:</p>
<ul>
<li>Global matrix (K)</li>
<li>Contribution tracking</li>
<li>Highlighted updates</li>
</ul>
<hr />
<h2>🔹 Keypad</h2>
<p>Handles all numeric input</p>
<hr />
<h2>🔹 ZoomControl</h2>
<p>Controls zoom for:</p>
<ul>
<li>Local matrix</li>
<li>Global matrix</li>
</ul>
<hr />
<h1>📌 FEM ASSEMBLY LOGIC</h1>
<pre><code>for each element:
  for each row r:
    for each column c:
      i = dof[r]
      j = dof[c]
      K[i][j] += ke[r][c]
</code></pre>
<hr />
<h1>📌 EXAMPLE</h1>
<hr />
<h2>Input</h2>
<p>Element 1:</p>
<pre><code>[ 10  -10 ]
[ -10  10 ]
DOF: [1, 2]
</code></pre>
<p>Element 2:</p>
<pre><code>[ 5  -5 ]
[ -5  5 ]
DOF: [2, 3]
</code></pre>
<hr />
<h2>Output (GST)</h2>
<pre><code>[ 10  -10   0 ]
[ -10  15  -5 ]
[ 0   -5   5 ]
</code></pre>
<hr />
<h1>📌 BUTTON FUNCTIONS</h1>

Button | Function
-- | --
GST | Set global size
ELEMENTS | Set number of elements
SIZE | Set element size
FINISH | Lock inputs
ASSEMBLE | Start assembly
AUTO MAT | Random matrix
AUTO DOF | Random DOF
AUTO BAND | Sequential DOF


<hr />
<h1>📌 VISUAL COLORS</h1>
<ul>
<li>Yellow → Selected input cell</li>
<li>Red → Current assembly step</li>
<li>Brown → Filled global cell</li>
</ul>
<hr />
<h1>📌 RULES</h1>
<ul>
<li>GST must be set first</li>
<li>Element size ≤ GST size</li>
<li>DOF values must be within GST range</li>
<li>All elements must be complete before FINISH</li>
</ul>
<hr />
<h1>🧠 FINAL UNDERSTANDING</h1>
<ul>
<li>Local matrix = element behavior</li>
<li>DOF = connection to global system</li>
<li>Global matrix = full structure behavior</li>
</ul>
<hr />
