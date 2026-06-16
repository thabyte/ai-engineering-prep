# Track B — 13-Week Foundation Ramp

A serious 3-month, self-paced program to take you from no technical background to **confidently passing the Moringa entry assessment and keeping up with the course.**

This is the longer track. You're trading time for confidence. The course is fast-paced and expensive — every week you invest here saves you ten in the course.

**Total time investment:** ~10–12 hours/week (≈90 minutes/day, 5–6 days/week)
**Outcome:** Intermediate Python, working Git workflow, real REST API skills, hands-on LLM/Claude Code competence, a deployed project you can show, and the vocabulary to engage every week of the Moringa syllabus.

---

## Weekly cadence

Each week is structured the same way, so by Week 3 you stop thinking about *how* to learn and start thinking about *what* you're learning:

| Day | Activity | Time |
|---|---|---|
| Mon | Topic intro (watch / read) + 1st practice file | 90 min |
| Tue | Deepen the topic + 2nd practice file | 90 min |
| Wed | Apply: small exercise / problem | 90 min |
| Thu | Apply: harder exercise or build a tiny thing | 90 min |
| Fri | Review the week: write notes, push to GitHub | 60 min |
| Sat | (Optional) catch-up, side reading, or off | — |
| Sun | Off — rest matters more than you think | — |

**Each week you commit progress to a GitHub repo** called `ai-prep`. Your `notes/week-XX.md` and `practice/week-XX/` folders are the evidence the work was done.

---

## The 13-week map at a glance

| Phase | Weeks | Focus |
|---|---|---|
| 1. Programming foundations | 1–5 | Real Python skills end-to-end |
| 2. Software engineering basics | 6–7 | Git fluency, APIs, HTTP, JSON |
| 3. AI / LLM tooling | 8–10 | Prompt engineering, LLM APIs, Claude Code |
| 4. Capstone project | 11–12 | Build and deploy a real thing |
| 5. Assessment & course prep | 13 | ML/LLM literacy, take the Moringa test |

---

# Phase 1 — Programming foundations (Weeks 1–5)

The hardest part of this whole program. If you become a comfortable Python user, everything else is variations on a theme.

---

## Week 1 — Setup, terminal, first Python

### Goals
- Have Python, VS Code, Git installed and working
- Be comfortable in the terminal (10 commands without looking them up)
- Write and run your first Python programs (variables, conditionals, loops)

### Mon — Install everything

- [ ] Install **Python 3.11+** — [python.org/downloads](https://www.python.org/downloads/)
- [ ] Install **VS Code** + the Python extension — [code.visualstudio.com](https://code.visualstudio.com/)
- [ ] Install **Git** — [git-scm.com](https://git-scm.com/downloads)
- [ ] Sign up for **GitHub** — [github.com](https://github.com), choose a clean professional username
- [ ] Verify: `python --version`, `git --version`, `code --version` all print something

Set up:
```bash
mkdir ~/ai-prep
cd ~/ai-prep
mkdir notes practice
code .
```

### Tue — Terminal basics

- [ ] Watch *The Missing Semester* — [Lecture 1: Shell](https://missing.csail.mit.edu/2020/course-shell/) (45 min)
- [ ] Practice: `pwd`, `cd`, `ls`, `ls -la`, `mkdir`, `touch`, `cat`, `echo`, `cp`, `mv`, `rm`, `man`

### Wed — Python: variables, types, conditionals

- [ ] Read: *Python for Everybody* — [Chapter 2](https://www.py4e.com/lessons/expressions), [Chapter 3](https://www.py4e.com/lessons/conditional) (free)
- [ ] Write `practice/week-01/day-3.py` covering: strings, integers, floats, booleans, f-strings, if/elif/else

### Thu — Python: loops + basic input

- [ ] Read: [Chapter 5: Iteration](https://www.py4e.com/lessons/loops)
- [ ] **Mini-exercise:** write a program that asks for a number and prints whether it's prime
- [ ] **Mini-exercise:** write a program that takes a sentence and counts the vowels

### Fri — Review & push

- [ ] Write `notes/week-01.md`: 1 paragraph on each — what clicked, what's fuzzy, one favourite thing you wrote
- [ ] `git init`, commit, push to a new `ai-prep` repo on GitHub

### Self-check
1. What's the difference between `if a == b` and `if a is b`?
2. What does `for i in range(5):` actually loop over?
3. What does `int("hello")` do, and why?

### Atomic Habits (optional)
- Read **Chapter 1 — The Surprising Power of Atomic Habits.** Pick *one identity statement* — e.g., "I am the kind of person who codes for 90 minutes a day." Tape it where you'll see it.

---

## Week 2 — Python: lists, dicts, sets

Collections are the bread and butter of every program you'll ever write. Especially in AI work, where everything is "a list of messages," "a dict of options," "a set of tags."

### Mon — Lists

- [ ] Read: *Python for Everybody* — [Chapter 8: Lists](https://www.py4e.com/lessons/lists)
- [ ] Practice: indexing, slicing, `append`, `extend`, `remove`, `pop`, `sort`, list comprehensions

### Tue — Dictionaries

- [ ] Read: [Chapter 9: Dictionaries](https://www.py4e.com/lessons/dictionaries)
- [ ] Practice: create a dict, iterate keys/values/items, nested dicts, `.get(key, default)`

### Wed — Sets and tuples

- [ ] Read: [Real Python on sets](https://realpython.com/python-sets/)
- [ ] Understand: when each makes sense. Set for "unique-only," tuple for "fixed group of things."

### Thu — Build: contact book

A CLI program that:
- Stores contacts in a `dict` keyed by name
- Lets you `add`, `find`, `list`, `delete`
- Saves to a JSON file (preview of next week)

### Fri — Push

- [ ] `notes/week-02.md`
- [ ] Commit the contact book to `ai-prep`

### Self-check
1. When would you use a `set` vs a `list`?
2. What does `dict.get("key", default)` give you that `dict["key"]` doesn't?
3. What does a *list comprehension* do? Rewrite this with one: `result = []; for x in nums: result.append(x*2)`

---

## Week 3 — Python: functions, modules, errors, files

This is where Python turns from a calculator into a programming language.

### Mon — Functions

- [ ] Read: *Python for Everybody* — [Chapter 4: Functions](https://www.py4e.com/lessons/functions)
- [ ] Practice: parameters, default values, `return`, type hints (`def add(a: int, b: int) -> int:`)

### Tue — Modules + project structure

- [ ] Read: [Real Python on modules](https://realpython.com/python-modules-packages/) (first half)
- [ ] Practice: split `contact-book` from Week 2 into `main.py` + `storage.py` + `commands.py`. Import between them.

### Wed — Errors & exceptions

- [ ] Read: [Real Python on exceptions](https://realpython.com/python-exceptions/)
- [ ] Practice: `try/except/finally`, raising your own exceptions, custom exception classes

### Thu — Files & JSON

- [ ] Read: [Chapter 7: Files](https://www.py4e.com/lessons/files)
- [ ] Add JSON persistence to the contact book (write `contacts.json`, read it back at startup)

### Fri — Push + retrospective

- [ ] `notes/week-03.md`
- [ ] Contact book v2 committed (modular + JSON)

### Self-check
1. What does `return None` do (and what's the difference vs no `return`)?
2. When should you raise an exception vs return a special value like `None`?
3. What does `with open("file.txt") as f:` do that just `f = open(...)` doesn't?

### Atomic Habits (optional)
- Read **Chapter 4 — The Man Who Didn't Look Right** (about cues). What's *one cue* in your environment that makes the wrong thing easy? (Phone next to your laptop = bad cue. Move it.)

---

## Week 4 — Python: classes & libraries

Object-oriented programming. You don't need to *love* OOP, but in the Moringa course you'll see classes constantly — every framework uses them.

### Mon — Classes basics

- [ ] Read: [Real Python on classes](https://realpython.com/python3-object-oriented-programming/) (first 4 sections)
- [ ] Practice: write a `BankAccount` class with `deposit`, `withdraw`, `balance`

### Tue — Inheritance + polymorphism

- [ ] Continue Real Python article
- [ ] Practice: `SavingsAccount(BankAccount)` that adds interest. `CheckingAccount(BankAccount)` with overdraft.

### Wed — Working with `pip` & libraries

- [ ] Read: [Python virtual environments](https://realpython.com/python-virtual-environments-a-primer/)
- [ ] Practice:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install requests
   pip freeze > requirements.txt
   ```

### Thu — Build: pull data from an API

A program that:
- Hits a free API (try [JSONPlaceholder](https://jsonplaceholder.typicode.com/) or [pokeapi.co](https://pokeapi.co/))
- Parses the JSON
- Filters/transforms with classes + functions
- Prints a nice report

### Fri — Push

- [ ] `notes/week-04.md`
- [ ] Repo has venv structure + requirements.txt + working API client

### Self-check
1. What does a class *constructor* (`__init__`) do?
2. Why are virtual environments useful? What happens without them?
3. What's the difference between `pip install requests` and `import requests`?

---

## Week 5 — Mini-project: consolidate everything

No new theory. **Build something real that uses everything from weeks 1–4.**

### The project: a CLI Habit Tracker

A command-line app that:

- Lets you `add` a habit, `mark` it done today, `list` habits, see your `streak`
- Persists to a JSON file
- Has a class `Habit` and a class `HabitTracker`
- Modular: separate `cli.py`, `storage.py`, `tracker.py`
- Has error handling: gracefully handles missing files, bad input
- Has a README explaining how to install and use it
- Has at least 5 commits over the week

### Daily breakdown

| Day | Goal |
|---|---|
| Mon | Plan: write down the commands you want. Sketch the classes. |
| Tue | Build the data model: `Habit` and `HabitTracker` classes |
| Wed | Build JSON persistence (load/save) |
| Thu | Build the CLI commands (use `argparse` — Google a tutorial) |
| Fri | Polish: error handling, README, commit, push |

### Stretch
- Add a "stats" command: longest streak, completion rate
- Add tests with `pytest` (intro into Week 6 territory)

### Self-check at end of week 5
- Could you build this *again* from scratch, slightly differently, without notes? You don't have to do it, but answer honestly.
- What was the hardest thing this week?
- What would you do differently if you started over?

### Atomic Habits (optional)
- Read **Chapter 5 — The Best Way to Start a New Habit** and **Chapter 13 — The Two-Minute Rule**. Apply: shrink one habit to under 2 minutes for next week.

---

# Phase 2 — Software engineering basics (Weeks 6–7)

You can write Python. Now learn how grown-up software is shipped.

---

## Week 6 — Git fluency + dev workflow

### Goals
- Comfortable with branches, merges, conflicts, and PRs
- Use VS Code's shortcuts and the integrated terminal fluently

### Mon — Interactive Git practice

- [ ] [Learn Git Branching](https://learngitbranching.js.org/) — levels 1.1 → 2.5 (intro, branching, merging, rebasing)

### Tue — Real Git on your repo

- [ ] In `ai-prep`, create a feature branch: `git checkout -b add-streak-stats`
- [ ] Make a change, commit, push the branch
- [ ] Open a Pull Request on GitHub from this branch to `main`
- [ ] Read the diff carefully. Merge it.

### Wed — Conflicts (the scary thing)

- [ ] Deliberately create a merge conflict: edit a file on `main` AND on a branch, then merge
- [ ] Resolve it manually in VS Code (use the "Accept Current/Incoming/Both" buttons)
- [ ] Commit the merge

### Thu — VS Code mastery

- [ ] Learn 10 keyboard shortcuts: command palette (Cmd/Ctrl+Shift+P), file search (Cmd/Ctrl+P), find in file (Cmd/Ctrl+F), find in project (Cmd/Ctrl+Shift+F), multi-cursor (Alt+Click), comment block (Cmd/Ctrl+/), format file (Shift+Alt+F), go to definition (F12)
- [ ] Install: Python extension, GitLens, Error Lens

### Fri — Push + retrospective

### Self-check
1. What does `git push -u origin <branch>` do that just `git push` doesn't?
2. What's the difference between `git merge` and `git rebase`?
3. If you accidentally commit to `main`, how do you move that commit to a branch?

---

## Week 7 — APIs, HTTP, JSON

The whole AI engineering field is "calling APIs in clever ways." This week is the bedrock.

### Mon — HTTP fundamentals

- [ ] Read: [MDN HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) (first half)
- [ ] Understand: methods (GET, POST, PUT, PATCH, DELETE), status codes (200, 201, 400, 401, 404, 500), headers

### Tue — JSON

- [ ] Read: [json.org](https://www.json.org/) — 5 minutes
- [ ] Practice: parse, modify, serialize JSON in Python with the `json` module

### Wed — Calling APIs with `requests`

- [ ] Install: `pip install requests`
- [ ] Hit 3 public APIs: [JSONPlaceholder](https://jsonplaceholder.typicode.com), [Open-Meteo weather](https://open-meteo.com/), [PokeAPI](https://pokeapi.co/)
- [ ] Try GET and POST requests with different parameters

### Thu — Build: weather CLI

- [ ] Build a script that takes a city as input → calls a weather API → prints today's forecast nicely formatted
- [ ] Add error handling: what if the city isn't found? What if the API is down?
- [ ] Store the user's "default city" in a small config file

### Fri — Postman / API testing

- [ ] Install [Postman](https://www.postman.com/downloads/) or [Bruno](https://www.usebruno.com/) (Bruno is lighter, open source)
- [ ] Create a collection of all 3 APIs you used. Save useful requests.
- [ ] Push your code + a screenshot of your Postman/Bruno workspace

### Self-check
1. What's the difference between a `GET` and a `POST`?
2. What is JSON? Why is it everywhere?
3. What does the `Authorization: Bearer <token>` header do?

### Atomic Habits (optional)
- Read **Chapter 12 — The Law of Least Effort**. Identify *one* friction in your dev environment. Eliminate it this week.

---

# Phase 3 — AI / LLM tooling (Weeks 8–10)

Now the fun starts.

---

## Week 8 — Prompt engineering fundamentals

### Goals
- Understand what "prompt engineering" actually is
- Be able to write structured, effective prompts
- Know when to use system messages, few-shot examples, chain-of-thought

### Mon — Anthropic's tutorial

- [ ] Work through **Chapters 1–4** of [Anthropic's Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) (free, interactive)

### Tue — OpenAI's prompting guide

- [ ] Read: [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [ ] Try each of their "six strategies for getting better results" in [claude.ai](https://claude.ai) or [chat.openai.com](https://chat.openai.com)

### Wed — Anthropic tutorial, deeper

- [ ] Continue **Chapters 5–9** of the tutorial
- [ ] Pay particular attention to: chain of thought, few-shot examples, structured output

### Thu — Real exercise: prompt comparison

Pick a real task you'd want an LLM to help with — e.g., "summarize this article," "extract action items from this email," "explain this Python error."

Write **three versions** of a prompt for it:
1. Vague — "summarize this"
2. Specific — "summarize in 3 bullet points, max 15 words each"
3. Specific + examples — same as #2 plus 2 worked examples of inputs and the kind of output you want

Save all three + responses in `notes/week-08-prompts.md`. Note which produced the best output and why.

### Fri — Push

### Self-check
1. Why does giving examples (few-shot) often outperform just describing what you want?
2. What's the difference between system and user messages?
3. When does "think step by step" help, and when is it overkill?

---

## Week 9 — Calling LLM APIs from Python

The Anthropic / OpenAI / Groq client patterns are the building blocks of every AI app you'll write.

### Mon — Get API keys

- [ ] Sign up for [Groq](https://console.groq.com) (generous free tier) — recommended
- [ ] Generate an API key, store it as an environment variable (NOT in your code):
   ```bash
   export GROQ_API_KEY="gsk_..."
   echo $GROQ_API_KEY  # verify
   ```

### Tue — First LLM API call

```python
import os, requests

API_KEY = os.environ["GROQ_API_KEY"]
url = "https://api.groq.com/openai/v1/chat/completions"
headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
body = {
    "model": "llama-3.3-70b-versatile",
    "messages": [
        {"role": "system", "content": "You are a helpful Python tutor."},
        {"role": "user", "content": "Explain Python decorators in 4 sentences."},
    ],
}
resp = requests.post(url, headers=headers, json=body)
print(resp.json()["choices"][0]["message"]["content"])
```

Save in `practice/week-09/first-call.py`. Read every line. Understand every line.

### Wed — System messages and personas

- [ ] Make the same call with different system messages:
  - "You are a pirate."
  - "You are a children's teacher."
  - "You are a fintech compliance officer who refuses if unsure."
- [ ] Notice how the responses change. This is the simplest form of prompt engineering in code.

### Thu — Build: explain-the-error bot

A Python script that:
- Reads an error message from a file (or stdin)
- Sends it to the LLM with a system prompt: "You are a kind Python tutor. Explain this error to a beginner in 3 short paragraphs."
- Prints the response

This is the first useful tool you've built. Use it on your own errors going forward.

### Fri — Push

- [ ] `notes/week-09.md`
- [ ] Push your scripts

### Self-check
1. Why do we keep API keys in environment variables, not in the code?
2. What does the LLM return — what's the *shape* of the JSON?
3. What's the difference between a "completion" and a "chat" API call?

### Atomic Habits (optional)
- Read **Chapter 8 — How to Make a Habit Irresistible.** Pair your LLM-experiment habit with something you already enjoy. (Coffee + LLM coding? Music + LLM coding?)

---

## Week 10 — Claude Code mastery + agent concepts

[Claude Code](https://www.claude.com/product/claude-code) is going to be your most-used tool during the Moringa course. Master it now.

### Mon — Install + first session

- [ ] Install: [Claude Code quickstart](https://docs.claude.com/en/docs/claude-code/quickstart)
- [ ] Sign in with your Anthropic account (free tier or Pro)
- [ ] In your `ai-prep` repo:
   ```bash
   cd ~/ai-prep
   claude
   ```
- [ ] Ask: "Read the files in `notes/` and summarize what I've learned in the last 10 weeks."

### Tue — Use it on a real task

- [ ] Ask Claude Code: "Help me add a `pytest` test for my contact-book project from Week 5"
- [ ] Watch what it does. **Read the code before accepting it.** Ask "why?" when confused.

### Wed — Claude Code well

Learn the patterns:
- **Be a partner, not a passenger.** Read code; ask "why" when confused.
- **Ask it to teach.** "Explain this to me like I'm a beginner" works.
- **Iterate.** First draft is rarely the answer. "That's almost right but X is wrong" gets you to the answer.
- **Don't paste secrets.** Don't ever share API keys, passwords, or real personal data in prompts.

### Thu — Concepts: agents, tools, MCP

These three terms will be everywhere in the Moringa course. Get the gist now.

- **Agent** — an LLM that can decide to call tools (functions) to accomplish a goal, rather than just answering with text. Read: [Anthropic's intro to agents](https://www.anthropic.com/research/building-effective-agents) (skim, focus on the diagrams).
- **Tools** — functions the LLM can call. Like "look up the weather" or "send an email."
- **MCP (Model Context Protocol)** — a standard way for LLMs to talk to tools and data sources. Read: [Anthropic's MCP intro](https://www.anthropic.com/news/model-context-protocol) — 5 minutes. Conceptual only.

### Fri — Push

### Self-check
1. What's the difference between *using* Claude Code to write code and *understanding* it?
2. When should you NOT use Claude Code? (Hint: when learning a specific concept it's a crutch.)
3. What's an "agent" in your own words?

---

# Phase 4 — Capstone project (Weeks 11–12)

Build one thing well. The whole 13-week ramp leads here.

---

## The capstone — a CLI Q&A bot over your own docs

A small **RAG-lite** tool that:

1. Reads a folder of `.txt` or `.md` files (your notes, articles, anything)
2. Lets you ask a question in the terminal
3. Picks the most relevant document(s) using simple keyword matching (no fancy embeddings — that's for the Moringa course)
4. Sends the question + relevant docs to an LLM API
5. Prints the answer with which documents it used

This is **the same pattern as a production RAG system**, just simpler. You'll see this exact pattern in Module 1 of the Moringa course.

---

## Week 11 — Plan + first slice

### Mon — Design

- [ ] Write `DESIGN.md` in a new repo (`qa-bot`)
- [ ] Sections: what it does, how it works (sketch the flow), the command-line interface, a list of files/modules
- [ ] **Commit the design before writing code.** You'll thank yourself.

### Tue — File loader

- [ ] Write `docs.py`: a function `load_docs(folder: str) -> dict[str, str]` that returns `{filename: contents}` for every `.txt`/`.md` in a folder

### Wed — Naive matcher

- [ ] Write `match.py`: a function that takes a question and the docs dict, returns the top-3 most relevant docs based on keyword overlap (count how many question words appear in each doc)

### Thu — LLM call

- [ ] Write `llm.py`: a function that takes a question + top-3 docs, builds a prompt that includes them, calls the LLM, and returns the answer

### Fri — Wire it up

- [ ] `cli.py`: read a question from the command line → call match → call llm → print the answer + which docs were used
- [ ] First end-to-end run. Probably broken. Fix it. Commit.

---

## Week 12 — Polish + deploy

### Mon — Tests

- [ ] Add basic pytest tests for the matcher (does it return the right doc for an obvious question?)
- [ ] Add a test for the docs loader (does it handle an empty folder?)

### Tue — Better prompt

- [ ] Improve the system prompt: tell the LLM to cite which doc each claim came from, and to refuse if the docs don't contain the answer

### Wed — README

- [ ] Write a recruiter-quality README:
   - One-line description
   - Example transcript (paste a real Q&A session)
   - How to install + run
   - The architecture diagram (ASCII is fine)
   - What you'd improve next

### Thu — Deploy (yes, even a CLI)

- [ ] Make sure it runs from a fresh `git clone` + `pip install -r requirements.txt`
- [ ] If you want to go further: wrap it in a small FastAPI app and deploy on [Render](https://render.com) free tier (Claude Code will help)

### Fri — Final push

- [ ] Repo is clean, README is great, latest commit is meaningful
- [ ] Show it to someone (Titus, a friend) — even 5 minutes of "walk me through it" is gold

---

# Phase 5 — Assessment & course prep (Week 13)

---

## Week 13 — ML literacy + take the test

### Mon — Light ML/LLM concepts

- [ ] Watch: [3Blue1Brown — But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) (20 min)
- [ ] Watch: [Andrej Karpathy — LLMs intro (30 min version)](https://www.youtube.com/watch?v=zjkBMFhNj_g)

### Tue — More LLM concepts

- [ ] Read: [Hugging Face NLP Course — Chapter 1](https://huggingface.co/learn/nlp-course/chapter1/1) (just chapter 1)
- [ ] Memorize the vocabulary table:

| Term | One-line definition |
|---|---|
| **Token** | A piece of a word; LLMs read in tokens, not letters |
| **Context window** | How much text the model can "see" at once |
| **Embedding** | A vector representing the meaning of text |
| **Vector database** | A database that finds the "closest" embeddings |
| **RAG** | Retrieval-Augmented Generation — give context before asking |
| **Fine-tuning** | Further training on your specific data |
| **Inference** | Running the model to get an answer |
| **Agent** | An LLM that can call tools and make decisions |
| **MCP** | Model Context Protocol — standard way to wire LLMs to tools |
| **Hallucination** | When the LLM confidently makes stuff up |
| **Temperature** | How "creative" the output is (0 = deterministic) |
| **System prompt** | Instructions the model sees but the user doesn't |

### Wed — Practice the assessment topics

- [ ] Skim the Moringa course page again — note any topic that's *completely* new to you
- [ ] For each new one, Google "<term> beginner explanation" and spend 10 minutes understanding it
- [ ] You don't need to *master* anything new — just stop being surprised by the words

### Thu — Take the Moringa assessment

- [ ] Take a walk first. Don't be fried.
- [ ] Take the assessment honestly (no Claude, no Google)
- [ ] **If you pass (≥55%):** enroll. You're ready.
- [ ] **If you don't:** look at which sections you missed. Spend 1–2 more weeks on those before re-taking.

### Fri — Course-prep checklist

- [ ] All tools installed and verified
- [ ] GitHub account looks tidy
- [ ] Resume / LinkedIn quickly updated (the capstone project is now on there)
- [ ] *Atomic Habits* started (you'll want a companion read during the course)
- [ ] Schedule blocks of time on your calendar for the next 14 weeks of course work

### Self-check (final)
1. Can you, without help, explain to a friend what an LLM does, what RAG is, and what an embedding is?
2. Can you go from a blank `.py` file to a working LLM API call in 15 minutes?
3. Could you summarize what you built in your capstone in 3 sentences?

If yes to all three — you're ready. Walk in with a quiet confidence. You earned it.

---

# After the course

If you finish the 13-week ramp **and** the 14-week course, you'll have spent ~6 months going from no technical background to a deployable AI engineer. That's real. Not "I know Python" real — *built and shipped things* real.

The work doesn't stop. Suggested next steps:
- **Open-source contributions** to a LangChain/LlamaIndex/Hugging Face project
- **Build one new AI side project a month** — different domain, different stack pieces
- **Apply for junior AI engineering roles** — your capstone + course certificate + Github graph is a real application package
- **Keep the Atomic Habits journal going** — the habits that got you here will get you the next thing

---

You picked the longer path because you wanted to do it right. Show up. Don't compare. Trust the process. See you on the other side.

— Titus
