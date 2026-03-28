## Functional Requirements

### Real-World Task Simulation
The environment must simulate a task humans actually do. Not games, not toys. 
* **Examples include:** Email triage, code review, data cleaning, scheduling, customer support, content moderation. *(Note: Our implementation focuses on Fundamental Financial Analysis of NSE companies).*

### OpenEnv Spec Compliance
Implement the full OpenEnv interface to ensure seamless agent interaction:
* **Typed Models:** Strict Pydantic models for `Observation`, `Action`, and `Reward`.
* **`step(action)`**: Returns `observation`, `reward`, `done`, and `info`.
* **`reset()`**: Returns the initial `observation`.
* **`state()`**: Returns the current `state`.
* **Metadata:** Includes a valid `openenv.yaml` file.
* *Must pass validation via the `openenv validate` CLI command.*

### Minimum 3 Tasks with Agent Graders
Each task defines a concrete objective an agent must accomplish, evaluated by a programmatic grader that scores performance on a scale of **0.0 to 1.0**.
* **Difficulty Progression:** Tasks scale through Easy → Medium → Hard.
* **Deterministic Grading:** Graders must have clear, objective, and deterministic success/failure criteria.

### Meaningful Reward Function
Provides continuous signal over the full episode trajectory, rather than relying solely on sparse, end-of-episode binary rewards.
* **Incentivizes** partial progress toward task completion (e.g., successfully extracting a required document).
* **Penalizes** clearly undesirable behavior (e.g., entering infinite loops, guessing blindly, or executing destructive actions).

### Baseline Inference Script
A standalone script (`baseline.py`) that uses the OpenAI API client to run a model against the environment.
* Reads API credentials securely from environment variables (`OPENAI_API_KEY`).
* Produces a reproducible baseline score across all 3 configured tasks to prove the environment is solvable.

## Non-Functional Requirements

### Deploys to a Hugging Face Space
The environment must run as a containerized Hugging Face Space tagged with `openenv`.

### Containerized Execution
Must include a working `Dockerfile`. The environment should start cleanly with `docker build` + `docker run`.

### Documentation
README must include: environment description and motivation, action and observation space definitions, task descriptions with expected difficulty, setup and usage instructions, baseline scores.


