# 🔧 prompt_templates.md

A collection of prompts to guide you from ideation to execution with ChatGPT.

---

## 🧠 IDEATION

### Prompt 1 – Start with guided specification:

```
Ask me one question at a time so we can develop a thorough, step-by-step spec for this idea. Each question should build on my previous answers, and our end goal is to have a detailed specification I can hand off to a developer. Let’s do this iteratively and dig into every relevant detail until you are 95% sure you can complete the task without more clarifying questions. Remember, only one question at a time.
```

---

### Prompt 2 – Compile spec once complete:

```
Now that we’ve wrapped up the brainstorming process, can you compile our findings into a comprehensive, developer-ready specification? Include all relevant requirements, architecture choices, data handling details, error handling strategies, and a testing plan so a developer can immediately begin implementation. Give me a downloadable spec.md
```
Save the file on your local repository as specs.md

---

## 📋 PLANNING

### Prompt 3 – Create a step-by-step implementation blueprint:

```
Draft a detailed, step-by-step blueprint for building this project. Then, once you have a solid plan, break it down into small, iterative chunks. Review the results and ensure that the steps are small enough to be implemented safely, but big enough to move the project forward.
```

---

### Prompt 4 – Generate prompts for each step:

```
From here, generate a series of prompts for a code-generation LLM that will implement each step. Prioritize best practices and incremental progress, ensuring no big jumps in complexity at any stage. Ensure that each prompt builds on the previous ones and that there is no orphaned code. Give me at the end a downloadable prompt_plan.md file
```

---

### Prompt 5 – Generate a checklist file:

```
Can you make a `todo.md` that I can use as a checklist? Be thorough.
```

---

## 🛠️ CODING PHASE

### Prompt 6 – Fully autonomous build agent

Make sure your Cloudflare Zero Trust VPN is NOT connected!

```
You are now responsible for building this project using the files already present in this workspace.

You’ll find everything you need in:
- `spec.md` — a complete product specification
- `prompt_plan.md` — a step-by-step implementation plan, divided into atomic prompts
- `todo.md` — a progress checklist aligned with the plan
- `database.md` - containing the table schema where data will be queried
- `.env` - containing database secret environment variables

Your task:
- Read and follow `prompt_plan.md` from start to finish
- For each step:
  - Implement the described feature or code change
  - Write any required tests
  - Ensure all changes are working, clean, committed, and test-passing
  - Check off the corresponding task in `todo.md`
- Do **not** stop to ask me anything. Proceed through the plan autonomously.
- If anything is unclear, make a best-effort assumption and continue.

Use your best engineering judgment, apply best practices, and complete the full implementation.

Start now.
```

