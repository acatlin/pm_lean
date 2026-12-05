# RefDesk: pivot or persevere?

Starter kit for the lean thinking assignment. Full instructions:
https://acatlin.github.io/pm_lean/assignment.html

## The case

RefDesk is a (fictional) startup founded by two machine learning engineers. Its product is an
AI agent for academic writing. Its headline feature, **Full Review**, takes a research question,
searches the literature, reads the sources and writes a complete literature review with citations.
Three smaller features were added along the way because they were easy to build:

| Task type        | What the agent does                                                        |
|------------------|----------------------------------------------------------------------------|
| `full_review`    | Writes a complete literature review with citations. The landing-page hero. |
| `quick_summary`  | Summarises one paper or topic in a paragraph.                              |
| `find_sources`   | Returns a ranked list of relevant papers for a question.                   |
| `citation_check` | Checks a reference list the user already has: does each paper exist, are the details right, does it say what the user claims. |

RefDesk has just finished an eight-week free pilot at one university. The founders are delighted
with the numbers in `founder_dashboard.md` and want to spend the next quarter building
"Deep Research Mode", a more autonomous version of Full Review.

You joined last week as RefDesk's first product manager. The founders have asked you to
approve the roadmap. You have asked for a week to look at the evidence first.

## What is in this folder

| Path                        | Contents                                                              |
|-----------------------------|-----------------------------------------------------------------------|
| `founder_dashboard.md`      | The founders' week-8 update and proposed roadmap. Read this first.    |
| `PREDICTIONS.md`            | Template. Fill it in **before** you open the data.                    |
| `data/users.csv`            | One row per pilot user.                                               |
| `data/tasks.csv`            | One row per task a user asked the agent to run.                       |
| `data/support_tickets.csv`  | One row per support ticket.                                           |
| `interviews/`               | Notes from ten customer interviews carried out by the founders.       |
| `DECISION_MEMO.md`          | Template for your recommendation.                                     |
| `CLAUDE.md`                 | Standing instructions for Claude Code in this project.                |
| `.claude/agents/lean-skeptic.md` | A reviewer subagent you will run on your memo.                   |

## Data dictionary

**users.csv**

| Column        | Meaning                                                                 |
|---------------|-------------------------------------------------------------------------|
| `user_id`     | Unique user                                                             |
| `signup_week` | Pilot week (1 to 8) in which the user signed up                         |
| `segment`     | Role chosen at signup: `masters_coursework`, `phd_thesis`, `research_staff`, `faculty` |
| `department`  | Academic department                                                     |
| `channel`     | How the user heard about RefDesk                                        |

**tasks.csv**

| Column                  | Meaning                                                              |
|-------------------------|----------------------------------------------------------------------|
| `task_id`               | Unique task                                                          |
| `user_id`               | Who ran it                                                           |
| `week`                  | Pilot week (1 to 8) in which it ran                                  |
| `task_type`             | One of the four task types above                                     |
| `completed`             | 1 if the agent finished and returned an output                       |
| `accepted`              | 1 if the user exported, copied or saved the output (they used it)    |
| `agent_citations`       | Number of citations the agent produced in the output                 |
| `agent_citations_wrong` | Of those, how many a later manual audit found to be fabricated or materially wrong |
| `cost_usd`              | Model and search cost of the task                                    |
| `latency_min`           | Minutes from request to output                                       |
| `rating`                | Optional 1 to 5 star rating. Blank when the user did not rate.       |

**support_tickets.csv**: `ticket_id`, `user_id`, `week`, `category`, `text`.

A user is *active* in a week if they ran at least one task that week.

All data is synthetic and was generated for this assignment. Any resemblance to a real product is accidental.
