# Hi, I'm Minato Nakomoto 👋

I am an **Independent Security Researcher** and **Tool Builder** with 9 years of programming experience. I specialize in static analysis, compiler design, and application security (AppSec).

### 🛠️ What I Build

I don't just use security tools; I build them from scratch. My flagship project is **NEXUS**, a proprietary SAST engine built in pure Python that features:

- Cross-file Taint Analysis.
- AST-based payload reconstruction.
- Context-aware false positive reduction.
- 100% precision on my custom benchmark suite (141 cases: 70 vulnerable, 71 safe).

### 🔍 Research & Contributions

- **Home Assistant:** Flagged a Docker Socket mount identified by NEXUS. Honest outcome: it was a false positive — the maintainers clarified it was intended design for their ephemeral runners. That lesson became a context-aware rule in NEXUS for auto-generated files.
- **Apache Superset:** Traced a potential SSTI flow to Jinja2's `env.from_string()`. The Apache Security team confirmed it was mitigated by their `SandboxedEnvironment`. This responsible disclosure led to a new context-aware rule in NEXUS to reduce future false positives.

### 🧠 Technical Skills

- **Languages:** Python (Advanced AST, Async, Multithreading), JavaScript/TypeScript, Shell.
- **Security:** SAST, DAST, Taint Analysis, OSV Integration, CI/CD Security, Threat Modeling.
- **Concepts:** Compilers, Static Analysis, Data Flow Graphs, Method Resolution Order (MRO).
