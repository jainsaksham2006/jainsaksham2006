<img src="../assets/thinkpost.svg" alt="ThinkPost" width="480">

# ThinkPost

**An AI writing tool that turns a rough idea into a finished LinkedIn post, then schedules and publishes it.**

[Try it at thinkpost.ai](https://thinkpost.ai)

| Type | When | Status | Built with |
|---|---|---|---|
| Web product | January 2026 to now | Live | Next.js, TypeScript, Supabase, Groq, Vercel |

## The problem

Founders, consultants and creators know they should post on LinkedIn, but most drafts never get finished. Writing takes hours, the blank page is hard, and most AI writing sounds like nobody in particular.

## What it does

You bring the raw material: a sentence, a voice memo, a YouTube link or a PDF. ThinkPost pulls out the main point and writes it as a LinkedIn post. You edit it, approve it, and publish now or later.

```mermaid
flowchart LR
  A[Idea, audio, video or PDF] --> B[Pull out the main point]
  B --> C[Write in a chosen format]
  C --> D[Score and improve]
  D --> E[You approve]
  E --> F[Schedule or publish]
```

## Main features

- **12 post formats**, including personal story, data insight, hot take and how to.
- **Writing coach** that scores the opening line, readability and engagement, then rewrites the weak parts.
- **Hook generator** that gives 10 opening lines for any topic.
- **Series planner** that turns one topic into five linked posts, Monday to Friday.
- **Content calendar** for drafts, scheduled posts and published posts.
- **Analytics** that show how post quality and habits change over time.

## How it's built

- **App:** Next.js and TypeScript, hosted on Vercel.
- **Accounts and data:** Supabase handles sign in and storage.
- **Writing:** Groq runs the language models.
- **Publishing:** it uses LinkedIn's official sign in and publishing API, so it never asks for your LinkedIn password. Nothing goes out without your approval.
- **Behind the scenes:** a template system and an admin dashboard.

The code is private because this is a live product. I'm happy to walk through it in a call.

---

Next project: [Warehouse robot](warehouse-robot.md) · [Back to my profile](https://github.com/jainsaksham2006)
