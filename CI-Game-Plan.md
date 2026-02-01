# **DevOps Project Game Plan**

Practicing CI (Continues Integration). Goal is to build a CI pipeline that documents changes to an app I already built, using AI in the process to learn, move in phases use, Github Project for documentation and Git Actions for validation.

## **Phase 1 – Baseline and Code Understanding**

**Purpose**

Establish a clear understanding of what the application is, how it works, and what assumptions it already makes before introducing any DevOps concepts.

**What happens in this phase**

- Review the Python GUI clock code
- Understand:
    - how the GUI is created
    - how the four time zones (PST, MST, CST, EST) are handled
    - how time updates are scheduled
- Identify implicit assumptions:
    - GUI environment required
    - System standard library usage
    - No third-party dependencies i.e `pip`
    - Tkinter dependency
    - Manual execution model

**What this phase is *not***

- No refactoring for “best practices”
- No automation
- No repo restructuring yet

**Outcome**

- You can explain what the app does and how it does it
- You understand the requirements before touching DevOps tooling

---

## **Phase 2 – Repository and Version Control Setup**

**Purpose**

Turn the project into something that can be tracked, shared, and validated safely over time.

**What happens in this phase**

- Initialize a Git repository
- Establish a clean commit history
- Push the project to a remote repository (GitHub)
- Begin using Git as the single source of truth

**Key ideas**

- Version control is foundational to DevOps
- CI/CD cannot exist without Git discipline

**Outcome**

- The project lives in a remote repo
- Changes are intentional, reviewable, and reversible

---

## **Phase 3 — Project Structure & Code Separation**

**Purpose**

Separate concerns inside the repository so the project is understandable to both humans and automation.

**What happens in this phase**

- Organize files into logical directories (application code vs project metadata)
- Remove duplicate or legacy files from the repo root
- Ensure there is a clear “entry point” for the application

**Why this matters**

- CI systems rely on predictable structure
- Humans rely on clarity when reading unfamiliar projects

**Outcome**

- Repository structure communicates intent
- No ambiguity about which files are “the app”

---

## **Phase 4 — Dependency Management & Reproducibility**

**Purpose**

Make system dependencies explicit so the application can be reproduced on another machine.

**What happens in this phase**

- Identify system-level dependencies:
    - Python
    - Tkinter (`python3-tk`)
- Acknowledge that dependencies are **system-installed**, not pip-installed
- Document installation expectations clearly

**Important clarification**

- `requirements.txt` exists for CI/workflow conventions, not because pip is required
- Tkinter is intentionally handled at the OS level

**Outcome**

- Anyone reading the project knows exactly what the app needs to run
- No hidden dependencies

---

## **Phase 5 — Manual Distribution**

**Purpose**

Define a simple, transparent way for the application to reach other machines.

**What happens in this phase**

- Distribution is done via Git:
    - clone the repo
    - pull updates manually
- No installers
- No packaging
- No auto-start behavior

**Why this choice was made**

- Keeps scope focused
- Matches the nature of a small GUI utility
- Reinforces Git as both version control and distribution mechanism

**Outcome**

- Users control when and how the app runs
- Distribution is simple and reversible

---

## **Phase 6 — Continuous Integration (Validation, Not Deployment) (Deployment was scrapped late in the project)**

**Purpose**

Introduce automation carefully, with strict limits on responsibility.

**What happens in this phase**

- Define CI as a **validation tool only (This was figured out much later in the project that I won’t be deploying the project)**
- CI checks code correctness but does not:
    - deploy
    - package
    - run the GUI

**Key principle**

> CI exists to protect the main branch, not to act as a runtime environment.
> 

**Outcome**

- Automation improves reliability without changing how users run the app

---

## **Phase 7 — Implement CI with GitHub Actions**

**Purpose**

Turn CI from a concept into a working system.

**What happens in this phase**

- Create a GitHub Actions workflow in `.github/workflows`
- Configure triggers:
    - push to `main`
    - pull requests to `main`
- Validate Python syntax using CI runners
- Install system dependencies in CI as needed for validation

**Important distinction**

- CI machines are ephemeral
- Dependencies are installed every run **only for validation**

**Outcome**

- CI runs automatically
- Green checks confirm code integrity
- Red checks catch breakage early

---

## **Phase 8 — Distribution Strategy**

(This phase was created at the end of the project)

**Purpose**

Step back and formalize *why* the chosen distribution model exists.

**What happens in this phase**

- Clearly articulate:
    - why Git-based distribution was chosen
    - why containers and packaging were intentionally avoided
- Document the separation between:
    - distribution
    - validation
    - runtime

**What this phase does *not* introduce**

- No new tools
- No new automation
- No scope expansion

**Outcome**

- The project has a coherent DevOps narrative
- Trade-offs are explicit and defensible
- The project has a natural stopping point