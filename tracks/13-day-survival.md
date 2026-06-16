# 13-day ramp-up for the Moringa *Applied AI Engineering* course

**Course start:** Mon 29 June 2026 · **Today:** Tue 16 June 2026 · **Days available:** 13

A focused, self-paced ramp so you walk in less scared and more prepared. No magic — two weeks won't make you a senior engineer, but it can make the first three weeks of the course survivable instead of overwhelming.

---

## First — be honest about what you're walking into

Moringa says outright: *"This course is not intended for: Absolute beginners with no coding or Python experience."* Target audience: working software engineers and data scientists with **2–5 years of experience**.

There's an **entry assessment** — 15 questions across Python, software engineering, Git, ML basics, APIs. You need **55%** to enroll.

Then 14 weeks of: Python, FastAPI, LangChain, LlamaIndex, PyTorch, Hugging Face, Docker, Kubernetes, MLflow, Prometheus, Grafana, and the NVIDIA NCA-GENL exam at the end.

**This ramp-up isn't going to bridge the full 2-year experience gap.** It will:

- Get the tools installed and working
- Give you the *vocabulary* so terms like "function," "API endpoint," "virtual environment," "branch," "prompt" stop sounding alien
- Get you familiar with **Claude Code** and prompt engineering — these become your safety net during the course (lean on AI hard while you learn)
- Get you close to the assessment threshold

**Plan B** — if after these 13 days you genuinely feel underwater, or you don't pass the assessment, take a later cohort. Two months of solid Python practice before the course will serve you better than 14 weeks of feeling lost. There's no medal for forcing it.

---

## How to use this guide

Each day has:

1. **What you're learning** — the topic and *why* it matters for the course
2. **Watch / read** — a small amount, ~30–60 minutes
3. **Do** — hands-on practice. **This is the most important part.** Reading code is not learning code; typing it is.
4. **Mini-exercise** — a small concrete thing to build/solve
5. **Self-check** — questions to answer in your own words

Time budget: **2–3 hours per day**, ideally same time each day. If you skip a day, don't double up — just slide the calendar. Quality beats catchup.

Set up a daily "lab" — physical place, time of day, no Slack/Twitter open. The book *Atomic Habits* calls this an implementation intention: *"I will learn at 7pm at the desk in the living room."* Pick yours.

---

# Week 1 — Foundations (Days 1–7)

## Day 1 — Setup & terminal

You can't write code if you can't talk to your computer. Today is plumbing.

### Install

- [ ] **Python 3.11+** — [python.org/downloads](https://www.python.org/downloads/)
- [ ] **VS Code** — [code.visualstudio.com](https://code.visualstudio.com/)
- [ ] **Git** — usually pre-installed on macOS/Linux; Windows: [git-scm.com/downloads](https://git-scm.com/downloads)
- [ ] A **GitHub account** at [github.com](https://github.com) — choose a professional-ish username

### Learn

- [ ] *The Missing Semester* — [Lecture 1: Shell](https://missing.csail.mit.edu/2020/course-shell/) (45 min video, free, MIT)
- [ ] Practice 10 terminal commands: `pwd`, `cd`, `ls`, `mkdir`, `touch`, `cat`, `echo`, `cp`, `mv`, `rm`

### Do

Create a folder for your AI prep:
```bash
mkdir ~/ai-prep
cd ~/ai-prep
mkdir notes practice
touch notes/day-1.md
```

Open `~/ai-prep` in VS Code (`code .` from terminal). Open the terminal *inside* VS Code (Ctrl+\`).

### Self-check
1. What does `pwd` do? Why is "current working directory" a useful concept?
2. What's the difference between an *absolute* path and a *relative* path?
3. Can you delete a folder you can't `cd` into? Why or why not?

---

## Day 2 — Python: variables, types, control flow

### Watch / read

- [ ] *Python for Everybody* — [Chapter 2: Variables, expressions, and statements](https://www.py4e.com/lessons/expressions) (free)
- [ ] [Chapter 3: Conditional execution](https://www.py4e.com/lessons/conditional)

### Do

In `~/ai-prep/practice/day-2.py`:

```python
# Variables and types
name = "Pato"
age = 25
height_m = 1.78
is_learning = True

# String operations
greeting = f"Hi {name}, you are {age} years old."
print(greeting)

# Conditionals
score = 72
if score >= 80:
    grade = "A"
elif score >= 60:
    grade = "B"
else:
    grade = "C"
print(f"Your grade is {grade}")
```

Run it: `python practice/day-2.py`. Then change values and re-run. *Break it on purpose* — see what error messages look like. Errors are teachers.

### Mini-exercise

Write a program that takes a number and tells you if it's **even or odd** AND if it's **positive, negative, or zero**.

### Self-check
1. What's the difference between `=` and `==`?
2. What is an `f-string` and why is it nicer than `"Hi " + name`?
3. What does `print()` actually do?

---

## Day 3 — Python: collections (lists, dicts, sets)

LLM applications live and die by manipulating collections. Today is foundational.

### Watch / read

- [ ] *Python for Everybody* — [Chapter 8: Lists](https://www.py4e.com/lessons/lists)
- [ ] [Chapter 9: Dictionaries](https://www.py4e.com/lessons/dictionaries)

### Do

```python
# Lists
fruits = ["apple", "banana", "mango"]
fruits.append("pineapple")
print(fruits[0])           # "apple"
print(len(fruits))         # 4
for fruit in fruits:
    print(fruit.upper())

# Dictionaries — these are EVERYWHERE in AI/LLM work
user = {"name": "Pato", "age": 25, "city": "Nairobi"}
print(user["name"])
user["email"] = "pato@example.com"
for key, value in user.items():
    print(f"{key}: {value}")

# Sets — fast membership checks
seen = set()
seen.add("apple")
print("apple" in seen)     # True
```

### Mini-exercise

Build a tiny **contact book** dictionary. Add 3 people. Write code that:
- Prints everyone's name
- Looks up a phone number by name
- Updates a phone number

### Self-check
1. When would you use a `list` vs a `dict` vs a `set`?
2. What does `"banana" in fruits` return? What does it check?
3. What happens if you do `user["nonexistent"]` vs `user.get("nonexistent")`?

---

## Day 4 — Python: functions and modules

Functions are how you stop writing the same code twice. Modules are how Python projects grow without becoming a mess.

### Watch / read

- [ ] *Python for Everybody* — [Chapter 4: Functions](https://www.py4e.com/lessons/functions)

### Do

```python
def greet(name: str, language: str = "English") -> str:
    """Return a greeting in the chosen language."""
    greetings = {
        "English": "Hello",
        "Swahili": "Habari",
        "French": "Bonjour",
    }
    g = greetings.get(language, "Hello")
    return f"{g}, {name}!"

print(greet("Pato"))
print(greet("Pato", language="Swahili"))
```

### Mini-exercise

Write a function `summarize_scores(scores: list[int]) -> dict` that returns a dict with keys `min`, `max`, `avg`, and `count`. Test it with several lists.

### Self-check
1. What's a *parameter* vs an *argument*?
2. What does `return` do, and what's the difference between `return None` and not having `return` at all?
3. Why do we add type hints (`name: str`)? Do they affect what Python does?

---

## Day 5 — Python: errors, files, and the `requests` library

### Watch / read

- [ ] [Chapter 7: Files](https://www.py4e.com/lessons/files)
- [ ] [Real Python — Python Exceptions: An Introduction](https://realpython.com/python-exceptions/) (skim the first half)

### Do — files

```python
# Write
with open("notes.txt", "w") as f:
    f.write("This is day 5.\n")
    f.write("I'm learning Python.\n")

# Read
with open("notes.txt") as f:
    for line in f:
        print(line.strip())
```

### Do — errors

```python
try:
    number = int(input("Type a number: "))
    result = 100 / number
    print(f"100 / {number} = {result}")
except ValueError:
    print("That wasn't a number.")
except ZeroDivisionError:
    print("Can't divide by zero.")
```

### Do — HTTP (this is huge for the course)

Install the `requests` library:
```bash
pip install requests
```

Then:
```python
import requests

# A free public API for testing
resp = requests.get("https://jsonplaceholder.typicode.com/todos/1")
print(resp.status_code)        # 200 if OK
data = resp.json()             # parses JSON into a Python dict
print(data["title"])
```

### Self-check
1. What is JSON? How is it different from a Python dict?
2. What does the `with` statement do for file handling?
3. What's the difference between a 200, 404, and 500 HTTP status code?

---

## Day 6 — Git & GitHub

You will use Git every day in the course. Today: clone, commit, push, branch, PR.

### Learn — interactive

- [ ] [Learn Git Branching](https://learngitbranching.js.org/) — at minimum levels 1.1 → 1.4 (intro to commits, branching, merging). Spend ~1 hour.

### Do

```bash
# One-time config
git config --global user.name "Pato"
git config --global user.email "your-email@example.com"

# Create a new repo on github.com first (call it "ai-prep"), then:
cd ~/ai-prep
git init
git add .
git commit -m "Initial commit — first week of prep"
git branch -M main
git remote add origin git@github.com:<your-username>/ai-prep.git
git push -u origin main
```

### Mini-exercise

1. Create a branch: `git checkout -b add-day-6-notes`
2. Add a file `notes/day-6.md` summarizing what you learned today
3. Commit and push that branch
4. On GitHub, **open a pull request** from `add-day-6-notes` into `main`. Read the diff. Then merge it.

### Self-check
1. What's the difference between `git add`, `git commit`, and `git push`?
2. What does a "branch" actually let you do?
3. Why do teams use pull requests instead of just pushing to main?

---

## Day 7 — APIs, HTTP, and a tiny real API call

The whole AI engineering course is essentially "calling APIs in elegant ways." Today: solidify the mental model.

### Watch / read

- [ ] [What is an API?](https://www.youtube.com/results?search_query=what+is+an+api+mosh) — pick a 15-minute intro video (Mosh, Fireship, etc.)
- [ ] [HTTP basics — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) (read the first half)

### Do — call a real LLM API

If you have a Groq, OpenAI, or Anthropic key (Groq is free), great. Otherwise sign up for Groq at [console.groq.com](https://console.groq.com) — they give a free key.

```python
import requests
import os

API_KEY = os.environ["GROQ_API_KEY"]   # set this in your shell first
url = "https://api.groq.com/openai/v1/chat/completions"
headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
body = {
    "model": "llama-3.3-70b-versatile",
    "messages": [
        {"role": "user", "content": "Explain what an API is to a 12-year-old in 3 sentences."}
    ],
}

resp = requests.post(url, headers=headers, json=body)
data = resp.json()
print(data["choices"][0]["message"]["content"])
```

This is your *first AI engineering line of code.* From here it's variations on this pattern.

### Self-check
1. What is the difference between `GET` and `POST`?
2. What's a "header" in an HTTP request? What's it for?
3. What did the LLM return — what *shape* was the JSON? Could you change `model` to a different one?

---

### End-of-week-1 review (do this on Sunday)

Write 1 paragraph on each, in your `notes/week-1-review.md`:

1. **What clicked?** What concept feels solid?
2. **What's still fuzzy?** Where do you need to slow down?
3. **What surprised you?** Any "huh, that's actually pretty simple" moments?

Push that review to GitHub. That commit is your evidence of week 1.

---

# Week 2 — Prompts, AI tooling, and pre-course polish (Days 8–13)

The pattern now shifts: less typing, more *thinking with AI as a tool*. You'll write less raw code and more prompts, and you'll use Claude Code to multiply your output.

## Day 8 — Prompt engineering basics

### Watch / read

- [ ] [Anthropic's Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — free, hosted on GitHub, walk through Chapters 1–4
- [ ] [OpenAI Prompting Guide](https://platform.openai.com/docs/guides/prompt-engineering) — skim, focus on "Six strategies for getting better results"

### Do

Open [claude.ai](https://claude.ai) or [chat.openai.com](https://chat.openai.com) — your choice. Try these in order:

1. **Bad prompt:** "Write code"
2. **Better:** "Write Python code"
3. **Better:** "Write a Python function that reverses a string"
4. **Best:** "Write a Python function `reverse_string(s: str) -> str` that takes a string and returns its reverse. Include a docstring and 3 example usages. Don't use the `[::-1]` slicing trick — implement it with a loop so I can see the logic."

Notice: each prompt is more specific → each response is more useful.

### Concepts to internalize

- **Role / system prompt** — set context for the conversation
- **Few-shot examples** — show the format you want with examples
- **Chain of thought** — "think step by step"
- **Output structure** — explicitly say "respond in JSON with keys X, Y, Z"

### Mini-exercise

Pick a real task — e.g., "summarize this article" or "extract the action items from this email." Write **three versions** of a prompt for it: vague, specific, very specific with examples. Compare the outputs. Save the experiment in `notes/day-8.md`.

### Self-check
1. Why does giving examples (few-shot) often work better than just describing what you want?
2. What's the difference between "system" and "user" messages in an API call?
3. When would you ask the model to "think step by step" before answering?

---

## Day 9 — Prompt engineering, deeper

### Watch / read

- [ ] [Anthropic Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — Chapters 5–9
- [ ] [Prompting techniques: ReAct, CoT, self-consistency](https://www.promptingguide.ai/techniques) (skim — concepts you'll see in the course)

### Do — combine prompts with code

Take Day 7's Groq script. Now add **system messages**:

```python
body = {
    "model": "llama-3.3-70b-versatile",
    "messages": [
        {"role": "system", "content": "You are a fintech compliance officer. Be precise, cite rules, and refuse if you're unsure."},
        {"role": "user", "content": "What's the typical KYC requirement for a Tier-2 mobile-money agent?"},
    ],
}
```

Change the system message — be a pirate, be a children's teacher, be a lawyer. Notice how the response changes. **This is prompt engineering.**

### Mini-exercise

Build a small Python script that:
1. Reads a prompt from `prompts/my-prompt.txt`
2. Reads a system message from `prompts/system.txt`
3. Calls the API
4. Saves the response to `outputs/<timestamp>.txt`

This is the kernel of every LLM app you'll write. Master this pattern.

### Self-check
1. What's the difference between editing the prompt vs editing the system message?
2. Why might you want the AI to *refuse* sometimes? What's an example?
3. Could you build a "translation API" with just prompt engineering? How?

---

## Day 10 — Claude Code: your superpower for the course

[Claude Code](https://www.claude.com/product/claude-code) is Anthropic's CLI/IDE tool that turns Claude into a coding pair. You install it in your terminal, point it at your project, and it can read files, run commands, write code, and explain what's happening.

**Why this is gold for you:** during the course, when you're stuck on a Python concept or trying to debug a LangChain error, Claude Code can read your code and walk you through it line by line.

### Install

- [ ] [Claude Code install guide](https://docs.claude.com/en/docs/claude-code/quickstart) — follow the instructions for your OS

You'll need an Anthropic account and either an API key or a Claude Pro subscription. Start with the free tier; upgrade if you find yourself using it heavily.

### Do — the first conversation

```bash
cd ~/ai-prep
claude
```

Then try these prompts inside Claude Code:

1. "Read all the files in `notes/` and tell me what topics I've covered so far."
2. "Look at `practice/day-5.py`. Walk me through it line by line — pretend I'm new to Python."
3. "I want to add a function in `practice/day-10.py` that reads a list of URLs from a file and downloads each one. Help me write it."

Notice what it does. It opens files, suggests code, explains itself, and asks you before making changes.

### Tips for using Claude Code well

- **Be a partner, not a passenger.** Read the code it writes; ask "why" when you don't understand. Otherwise you'll finish the course unable to write anything alone.
- **Ask it to teach.** "Explain this to me like I'm a beginner" works.
- **Iterate.** First draft is rarely the answer. "That's almost right but X is wrong" gets you to the answer.
- **Don't paste secrets.** Don't ever share API keys, passwords, or real personal data in prompts.

### Self-check
1. What's the difference between **using** Claude Code to write code and **understanding** the code it wrote?
2. Why would you ever turn it off?
3. What's one Python concept from earlier in the week you can ask Claude Code to drill you on?

---

## Day 11 — Claude Code on a real little project

### The project

Build a tiny **CLI Q&A bot** that:
1. Reads a `.txt` file (e.g., a Wikipedia article you copy in)
2. Asks the user for a question in the terminal
3. Sends the article + question to an LLM API
4. Prints the answer with the source paragraph

This is a **mini RAG** (retrieval-augmented generation) without the retrieval — exactly the pattern you'll see in week 2 of the Moringa course.

### How to do it

- [ ] Start Claude Code: `claude`
- [ ] Tell it: "Help me build a CLI Q&A bot. Specs: …" (paste the spec above)
- [ ] **Read every line of the code it writes** before accepting it
- [ ] Ask "why?" at least 5 times during the session

### Tips

- Keep iterations small. Build one feature, test it, then add the next.
- Commit often: `git commit -m "add file reader"`, then `git commit -m "add LLM call"`.
- If something fails, tell Claude Code: "I got this error: <paste>." It'll diagnose.

### Self-check
1. Could you re-write the file-reading part of your program *without* Claude Code now? Try it — even slowly.
2. What's a "limitation" of your bot? (e.g., what if the article is huge?)
3. If the API returns an error, does your code handle it gracefully or crash?

---

## Day 12 — Light ML / LLM concepts

You don't need to know how to *train* a model in 2 weeks. But knowing the *vocabulary* makes weeks 1-3 of the course massively less intimidating.

### Watch / read

- [ ] [3Blue1Brown — But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) — 20 min, visual, essential
- [ ] [What are LLMs? — Andrej Karpathy 30-min intro](https://www.youtube.com/watch?v=zjkBMFhNj_g) (or the 1-hour version if you have time)
- [ ] [Hugging Face — What are transformers?](https://huggingface.co/learn/nlp-course/chapter1/1) — Chapter 1 of their free NLP course, read only

### Vocabulary to walk in with

You don't need to *master* these. Just know what they mean.

| Term | One-line definition |
|---|---|
| **Token** | A piece of a word; LLMs read in tokens, not letters |
| **Context window** | How much text the model can "see" at once (e.g., 128K tokens) |
| **Embedding** | A vector (list of numbers) representing the meaning of text |
| **Vector database** | A database that finds the "closest" embeddings (used in RAG) |
| **RAG** | Retrieval-Augmented Generation — give the LLM relevant context before asking |
| **Fine-tuning** | Further training a model on your specific data |
| **Inference** | Running the model to get an answer (vs training, which builds it) |
| **Agent** | An LLM that can call tools (functions) and make decisions |
| **MCP** | Model Context Protocol — a standard way to give models tools/data |
| **Hallucination** | When the LLM confidently makes stuff up |
| **Temperature** | How "creative" / random the output is (0 = deterministic, 1 = creative) |
| **System prompt** | Instructions the model sees but the user doesn't |

### Self-check
1. In your own words, what does an LLM *actually do* when you send it a question?
2. Why does RAG help with hallucination?
3. What's the difference between fine-tuning and prompting?

---

## Day 13 — Take the Moringa assessment + plan the gap

Today is the reality check. Go to the Moringa course page and **take the entry assessment.**

### Before you take it

- [ ] Review what you've covered: skim your `notes/` folder
- [ ] Take a 30-minute walk first. Don't be fried.
- [ ] No external help during the assessment — the goal is honest signal

### After

**If you pass (≥55%):**

- Congratulations. Spend the remaining days before June 29 on:
  - Polish the CLI Q&A bot from Day 11
  - Read the course outline carefully and identify any topic you've never heard of — Google it for context
  - Set up your environment for the course (Python 3.11+, Docker Desktop, GitHub account ready)
  - Buy/borrow a copy of *Atomic Habits* and start it (great companion read for a 14-week intensive)

**If you don't pass:**

- This is **information**, not failure. Two options:
  1. **Re-prep for 2–4 weeks** if there's flexibility on the cohort. Get to 70%+ before enrolling.
  2. **Enroll anyway**, knowing you'll work twice as hard. Use Claude Code aggressively. Find a study buddy from day one.

Either way, finish your `notes/week-2-review.md` reflecting on:
- What still feels shaky
- The concepts you'll need most help with in the course
- A specific plan for the first 3 weeks

---

# Resources beyond the course

When in doubt, these are the highest-quality free resources in the AI engineering space:

- **[DeepLearning.AI short courses](https://learn.deeplearning.ai/)** — free, ~1 hour each, taught by industry leaders. *LangChain for LLM Application Development* and *Building Systems with the ChatGPT API* are gold.
- **[fast.ai — Practical Deep Learning](https://course.fast.ai/)** — best free deep-learning course on the internet. Optional, ambitious.
- **[Anthropic docs](https://docs.claude.com/)** and **[OpenAI docs](https://platform.openai.com/docs/)** — read these like books, not reference manuals.
- **[Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/chapter1/1)** — free, hands-on, well-paced.
- **[Real Python](https://realpython.com/)** — for any Python concept you're stuck on. Search-driven.
- **[Stack Overflow](https://stackoverflow.com/)** — the answer to every error message you'll ever see is here, including yours.

---

# A few principles to carry into the course

1. **Type the code, don't just read it.** Watching someone build something is not the same as building it. Even the AI's code — copy it by hand sometimes, just to wire it into your fingers.
2. **Errors are teachers.** When something breaks, the error message is usually right there telling you the answer. Read it carefully before reaching for help.
3. **Ask after 30 minutes of being stuck — not 5, not 5 hours.** The course is fast-paced; you cannot afford to be silently stuck for days.
4. **Commit small, commit often.** A "today's work" commit at the end of every day. Public on GitHub. The green graph compounds into a portfolio.
5. **Sleep is part of learning.** Cramming the night before the course starts is the worst strategy. The brain consolidates while you sleep.
6. **Beware the "I get it" trap.** Watching the lesson is not the same as being able to do it. After every concept, sit down without help and try to reproduce it. *That's* the test of learning.
7. **You're not stupid for not knowing.** Everyone in that course had a Day 1 once. Some of them just hide it better.

---

You've got 13 days. **Show up daily. Type code. Read errors. Use AI tools as a coach, not a crutch.** That's the whole game.

Good luck — and Titus is one DM away if you get stuck.
