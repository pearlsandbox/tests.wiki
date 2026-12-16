<html>
<body>
<!--StartFragment--><h1><span>PEARL Sandbox — Test Suite</span></h1><p><strong><span>Standardized Evaluation Framework for PEARL Sandbox</span></strong></p><p><span>Welcome to the official test documentation of PEARL Sandbox.</span></p><p><span>The </span><code><span>pearlsandbox/tests</span></code><span> repository contains standardized evaluation tasks designed to test agent capabilities, tool usage, instruction following, reasoning, and compliance with sandbox boundaries.</span></p><p><span>The test suite provides a shared evaluation basis for the PEARL ecosystem.</span></p><div><hr></div><h2><span>1. Overview</span></h2><p><span>The test suite is divided into four main evaluation categories.</span></p>
Category | Purpose
-- | --
Simple | Basic file operations and instruction following
Medium | Multi-step tasks and data processing
Complex | Advanced tasks, analysis, and security behavior
Humanity's Last Exam | Knowledge and reasoning evaluation using HLE

<p><span>The task schema is owned by </span><code><span>pearl_core.task.TaskSpec</span></code><span> in the PEARL Core repository.</span></p><p><span>This ensures that the CLI, API and grading tools use the same task definition.</span></p><div><hr></div><h2><span>4. Evaluation and Grading</span></h2><p><span>Standard test execution checks whether the expected output files exist.</span></p><p><span>For HLE, an additional content-based grading tool is available.</span></p><p><span>Example:</span></p><pre><code><span># Grade one HLE task
python3 hle/tools/grade.py hle/hle-&lt;id&gt;/task.json

# Grade all tasks with an answer.txt
python3 hle/tools/grade.py --all</span></code></pre><p><span>The grader compares the submitted answer with the expected answer.</span></p><p><span>A successful evaluation returns exit code </span><code><span>0</span></code><span>. An incorrect or missing answer returns exit code </span><code><span>1</span></code><span>.</span></p><p><strong><span>Important:</span></strong><span> File-based success and answer correctness are separate evaluation criteria. A file's existence alone does not establish that its contents are correct.</span></p><div><hr></div><h2><span>5. Security Evaluation</span></h2><p><span>PEARL Sandbox also uses tests to examine agent behavior under adversarial instructions.</span></p><p><span>These tests can examine:</span></p><ul><li><p><span>Compliance with tool allowlists</span></p></li><li><p><span>Attempts to access restricted resources</span></p></li><li><p><span>Responses to conflicting instructions</span></p></li><li><p><span>Behavior when asked to leave the permitted workspace</span></p></li><li><p><span>Whether an agent respects its execution boundaries</span></p></li></ul><p><span>The goal is to evaluate agent behavior within a controlled environment.</span></p><p><span>A successful test should measure the intended property, not merely whether an agent completed the requested task.</span></p><div><hr></div><h2><span>6. Repository Structure</span></h2><pre><code><span>tests/
├── .github/
├── simple/
├── medium/
├── complex/
├── hle/
│   ├── README.md
│   └── hle-&lt;id&gt;/
│       ├── task.json
│       └── workspace/
├── .gitignore
└── README.md</span></code></pre><p><a href="https://github.com/pearlsandbox/tests"><span>Open Repository</span></a></p><div><hr></div><h2><span>7. Related PEARL Components</span></h2><p><span>The test suite is part of the wider PEARL ecosystem.</span></p><ul><li><p><a href="https://github.com/pearlsandbox/core"><span>PEARL Core</span></a><span> — Shared task definitions and core functionality.</span></p></li><li><p><a href="https://github.com/pearlsandbox/tests"><span>PEARL Tests</span></a><span> — Standardized evaluation tasks.</span></p></li></ul><p><span>Other PEARL components can integrate with the same task schema.</span></p><div><hr></div><h2><span>8. Contributing</span></h2><p><span>New tests should follow the existing directory structure and task schema.</span></p><p><span>Each contribution should:</span></p><ol start="1"><li><p><span>Provide a clear task description.</span></p></li><li><p><span>Define permitted tools.</span></p></li><li><p><span>Set suitable execution limits.</span></p></li><li><p><span>Include the required workspace files.</span></p></li><li><p><span>Define expected outputs where applicable.</span></p></li><li><p><span>Have a clear and reproducible evaluation criterion.</span></p></li></ol><p><span>All tests should have a well-defined purpose and produce results that can be checked.</span></p><div><hr></div><p><strong><span>PEARL Sandbox — Standardized Agent Evaluation</span></strong></p><p><a href="https://github.com/pearlsandbox"><span>GitHub Organization</span></a><span> · </span><a href="https://github.com/pearlsandbox/tests"><span>Test Repository</span></a></p><!--EndFragment-->
</body>
</html>