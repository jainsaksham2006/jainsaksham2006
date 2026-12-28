<img src="../assets/strata.svg" alt="Strata Hub" width="480">

# Strata Hub

**One place to run an apartment building: residents, fees, repairs and notices.**

| Type | When | Built with |
|---|---|---|
| Full stack web platform | March to June 2025 | PHP, PostgreSQL, AWS, Vercel |

## The problem

In Australia, most apartment buildings are run as a strata scheme. Owners share the cost of the building and pay regular fees called levies. Someone has to track who lives where, who has paid, what is broken and who needs to be told. Much of that is repetitive admin.

## What it does

- **Resident directory:** who lives in the building, in one list.
- **Levy tracking:** a record of the fees for each owner.
- **Maintenance:** repair requests followed from start to finish.
- **Notices:** messages that go out automatically.

## How it works

```mermaid
flowchart LR
  A[Manager signs in] --> B[PHP app]
  B --> C[(PostgreSQL)]
  B --> D[API Gateway]
  D --> E[AWS Lambda]
  E --> F[SNS sends the notice]
```

- **App:** PHP with session sign in, hosted on Vercel.
- **Database:** PostgreSQL on Neon.
- **Automation:** AWS Lambda, API Gateway and SNS run only when needed, so there is no extra server to look after.

The automation cuts the number of steps a building manager has to do by hand.

---

Next project: [ThinkPost](thinkpost.md) · [Back to my profile](https://github.com/jainsaksham2006)
