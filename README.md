## Hi, I'm Joakim

I'm a master's student in **Informatics: Robotics and Intelligent Systems** at the University of Oslo
(BSc June 2026, MSc expected June 2028), and I work part-time as a **developer at Ryde Technology**.

I like problems where software meets the physical world: robot arms, drones, geodata, and the
tooling that turns messy data into something people use every day.

**Open to:** summer jobs, internships and part-time roles in robotics, AI/ML, data engineering and
software development, in Oslo or remote.

**Portfolio:** [jokke2.github.io](https://jokke2.github.io)

---

### Projects

| | |
|---|---|
| **[mujoco-panda-ik](https://github.com/Jokke2/mujoco-panda-ik)**<br>A Franka Emika Panda arm in MuJoCo that follows a cube you drag with the mouse. Differential inverse kinematics written from scratch: damped least squares on the 6×7 Jacobian, null-space control for the redundant joint, joint speed limits and gravity compensation, running at 500 Hz.<br>`Python` `MuJoCo` `NumPy` | <img src="assets/roboarm-demo.gif" width="360" alt="Panda arm following a red cube"> |

**[MoneyUp](https://github.com/Jokke2/MoneyUp)**: a market dashboard for Nordic and US stocks with an
LLM agent that explains why a stock moved. It includes an evaluation harness that builds test cases from
unusual price moves and scores the agent against answers the data itself can decide, plus rule-based
strategies with backtesting and a paper portfolio.
`Python` `FastAPI` `Claude / OpenAI APIs` `evals`

**[job-matcher](https://github.com/Jokke2/job-matcher)**: finds relevant job postings every morning.
It syncs the Norwegian public job feed (NAV) and company career pages into SQLite, ranks postings
against a profile with weighted keywords and a local multilingual embedding model, and extracts the
words that set each posting apart with TF-IDF. Runs fully locally, with a small web UI. *(Norwegian)*
`Python` `FastAPI` `SQLite` `sentence embeddings` `TF-IDF`

**[partykanalen](https://github.com/Jokke2/partykanalen)**: party games on the TV, with phones as
controllers. Players join with a QR code. Three real-time two-player games (sumo, air hockey,
light cycles) are synced over WebSockets, and the game logic is tested with simulated controllers. *(Norwegian)*
`Node.js` `Express` `Socket.IO`

**[auroraagent-backend](https://github.com/Jokke2/auroraagent-backend)**: the Python backend of
AuroraAgent, a northern lights Android app built by a team of 6 in IN2000. FastAPI service that
acts as an agent client against the Claude API and an MCP server, and returns a description and
probability of northern lights.
`Python` `FastAPI` `Claude API` `MCP`

---

### Research

**Evolving collision-resilient soft drone morphologies for dense forests**, IN5490, autumn 2026
With a team of 3, we optimized the body of a soft, foldable quadrotor (arm lengths, motor angles,
joint stiffness) so it survives hitting trees instead of avoiding them. Each design flew 100 times
through a simulated forest on the GPU, with the same NMPC controller, across 800 designs searched
with Sobol sampling, Bayesian optimization and CMA-ES on UiO's HPC cluster. The best forest design
raised the share of crash-free flights **from 62 % to 94 %** compared with a design evolved for gap
traversal. My master's thesis will build on this work. *(Code not public.)*

### Work

**Ryde Technology**, Developer: Geofencing and Technical Operations (part-time, 2026–)
I built an internal web app (Python backend, HTML/CSS/JS frontend) that the geofencing team uses every
day. It merges zone polygons, resolves overlaps, clips excluded areas and validates each city against
municipal rules. That took a cleanup from weeks of manual work down to a few hours. The app reads and
updates production data in Amazon Redshift, and its analysis view compares coverage across 95 cities
in 4 markets. *(Internal code, not public.)*

Before that, I was a mechanical technician at Ryde (embedded electronics, sensors, IoT modules) and a
coding expert for AI training at Scale AI / Outlier, where I wrote reference solutions in Python, Java
and JavaScript and ranked model outputs.

---

### Toolbox

**Languages:** Python · Java · JavaScript · Kotlin · SQL · HTML/CSS · VHDL
**Robotics & ML:** MuJoCo · TensorFlow · deep and reinforcement learning · basic ROS · SolidWorks / CAD · 3D printing
**Backend & data:** FastAPI · REST · SQLite · Amazon Redshift · geodata · Claude API · MCP
**Tools:** Git · Linux · Android Studio · Vivado · Questa
