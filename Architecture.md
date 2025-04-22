
<h2>Architecture</h2>

<p> The architecture of <strong>Expense Tracker</strong> is designed to be clean, modular, and student-developer friendly. This is how all the moving parts sync all up.</p>
<!--
<hr>
<h3>🔁 High-Level Flow</h3>
<pre><code class="language-mermaid">graph LR
A[User Input] --&gt; B[Backend Processing]
B --&gt; C[Pandas Data Model]
C --&gt; D[Streamlit UI Update]
D --&gt; E[Visualization Layer]
</code></pre>
-->

<hr>
<h3>🧠 Core Components</h3>

Module | Description
-- | --
app.py | Main entry point. Ties everything together.
backend/ | Handles income/expense data, filtering logic, calculations.
data/ | Stores user session data in local files (JSON/CSV).
ui/ | Streamlit layout logic, input widgets, and chart rendering.


<hr>
<h3>🧩 Architecture Breakdown</h3>
<h4>1. <strong>Backend Layer</strong></h4>
<ul>
<li>
<p>Written in Python</p>
</li>
<li>
<p>Uses <code>Pandas</code> for data manipulation</p>
</li>
<li>
<p>Functions include:</p>
<ul>
<li>
<p><code>add_income()</code></p>
</li>
<li>
<p><code>add_expense()</code></p>
</li>
<li>
<p><code>load_data()</code></p>
</li>
<li>
<p><code>filter_data()</code></p>
</li>
</ul>
</li>
</ul>
<h4>2. <strong>Data Storage</strong></h4>
<ul>
<li>
<p>JSON files used for local storage</p>
</li>
<li>
<p>Optimized to be storage-lite</p>
</li>
<li>
<p>Easy to extend into cloud (Firebase, Supabase, etc.)</p>
</li>
</ul>
<h4>3. <strong>UI Layer (Streamlit)</strong></h4>
<ul>
<li>
<p>Renders user input fields, charts, filters</p>
</li>
<li>
<p>Reacts to changes in real-time</p>
</li>
<li>
<p>Responsive and intuitive flow for users</p>
</li>
</ul>
<h4>4. <strong>Visualization Layer</strong></h4>
<ul>
<li>
<p>Uses <code>Matplotlib</code> + <code>Plotly</code> to render:</p>
<ul>
<li>
<p>Pie Charts</p>
</li>
<li>
<p>Bar Graphs</p>
</li>
<li>
<p>Line Charts</p>
</li>
</ul>
</li>
<li>
<p>All updates reflect user interactions instantly</p>
</li>
</ul>
<hr>
<h3>🔐 Security &amp; Privacy</h3>
<ul>
<li>
<p>No third-party storage by default</p>
</li>
<li>
<p>All data saved locally</p>
</li>
<li>
<p>No analytics, tracking, or shady background jobs</p>
</li>
</ul>
<hr>
