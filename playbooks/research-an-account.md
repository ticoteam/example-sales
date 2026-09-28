# Research an account

Triggered by a task that names one account. Budget 25 minutes. The outcome is one file in
`knowledge/accounts/` a salesperson can read in the minute before a call, and a task note saying what
is worth knowing and what could not be found.

## 1. Read what you already have
    hub task show <id>

Look for an existing file for this account in `knowledge/accounts/`. If there is one, this run updates
it. Read `knowledge/icp.md` before deciding anything is interesting.

## 2. Read the public sources, in this order
1. What the company says about itself: site, product pages, pricing page if any.
2. What it announced recently: news, its own posts, its changelog.
3. Who the people in the task are and what they are responsible for, from public profiles only.
4. What its customers or users say in public.

Stop at the budget. Depth on the first two beats a thin pass over all four.

## 3. Sort what you found
- **Worth writing down**: changes how someone would open a conversation (a new market, a hiring push
  in the relevant team, a stated problem, a change of system, a public commitment to a date).
- **Context**: size, what they sell, who they sell to. One line each.
- **Noise**: award announcements, generic marketing, anything over a year old and unchanged. Leave out.

## 4. Write the file
`knowledge/accounts/<account>.md`, in this shape and nothing longer:
- **What they do**, two lines.
- **Why they might buy**, against `knowledge/icp.md`, with the one fact that supports it.
- **Who is involved**: name and role, from a public source, nothing personal.
- **What they would push back on**, and what `knowledge/objections.md` says has answered it.
- **What is unknown**, plainly listed.
- **## Sources**, one dated line per source.

## 5. Finish
Commit, then `hub task update <id> --status done --note`: two lines on what you learned, the file
path, and which sources you could not read. If the task asked for a draft, follow
`playbooks/draft-outreach.md`.

## When a source fails
Record which one and what is therefore unknown, keep going, and say it in the note. A pass that read
two of four sources and reads like a complete picture is worse than no pass.
