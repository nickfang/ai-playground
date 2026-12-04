---
name: blog-post
description: Turn something the user just learned into a draft post for their coding-experience blog (~/workspace/coding-experience), with a title, description, tags, related-post links and external references. The source can be a Cortex codex page, a repo, or a plain description. Use whenever the user says they learned something worth a blog post, asks to write up a codex page or a project as a post, or says "blog this", even if they don't name the blog.
---

# Blog post

The blog is a SvelteKit markdown blog at `~/workspace/coding-experience`.
Posts live in `src/posts/`. **Read `docs/post-format.md` there before
anything else.** It holds the conventions: filename, frontmatter, the first
tag as topic, drafts, the two shapes, and links. This skill is the workflow
around those conventions and does not repeat them.

A good post is not a copy of its source. A codex page is already a summary,
and a post made from it alone reads like the docs. What makes a post worth
reading is the user's own angle: what surprised them, what broke, what they
would tell themselves before starting. So ask for that angle, and use it.

## 1. Gather

- **Codex page**: read the page, plus the sources in its `sources:`
  frontmatter where they hold detail the page dropped.
- **Repo**: read its README, the recent `git log`, and the files the user
  points at. Ask which part of the repo the post is about if that's unclear.
- **Plain description**: use what the user said and ask for what's missing.
- **The blog**: `docs/post-format.md`, the frontmatter of every post in
  `src/posts/` (titles, tags, `draft`), and the exemplar post for the shape
  you expect to write.

## 2. Ask

Ask a few short questions aimed at first-hand detail. Always include the
first two:

- What did you find interesting about this topic?
- Does this apply to anything else you're working on?
- What surprised you, or what did you get wrong at first?
- What broke, and what fixed it?
- What would you tell yourself before you started?

Use whatever the user answers. If they skip the questions, carry on without
it; never refuse to draft.

The answers pick the shape. A story (what was built, what broke, what was
tried) makes a first-person walkthrough. Without one, write an explainer.

Whatever the shape, the user's angle goes into the post:

- What they found interesting belongs in the lead.
- Where it applies to their other work gets its own `##` section, or a
  paragraph near the end.

A post is about what the user took from the topic, not only about the
topic. Leave a part out if the user gave nothing for it; don't invent an
angle.

## 3. Propose

Show the plan in one short block and wait for the user to confirm or edit it:

- **Shape**: explainer or walkthrough, with one line on why.
- **Angle**: what the user found interesting, and where it applies to their
  other work, in a line each, along with where each goes in the post.
- **Title, description, tags**: per the format doc. The first tag is the
  topic. Reuse existing tags, and mark any tag that would be new.
- **Related posts**: 0–2 existing posts without `draft: true` that a reader
  of this post would actually want next. Zero is a fine answer. Don't link
  posts just because they share a language.
- **References**: 1–4 external links, preferring official docs, specs and
  source repos. Fetch each one first and drop any that don't resolve or
  don't say what the post claims.

## 4. Write

- Create `src/posts/YYYYMMDD-<topic>-<subject>.md` using today's date, with
  `draft: true`. Don't overwrite an existing file.
- Write the body in the chosen shape, following the exemplar post. Claims
  must trace to the source, the user's answers, or a reference you fetched.
  If you're unsure of a technical claim, check it or leave it out.
- Then run these from the blog repo:

  ```bash
  cd ~/workspace/coding-experience && npx prettier --write src/posts/<file>
  ```

- Check that every `/blogs/<name>` link points to an existing
  `src/posts/<name>.md` that is not a draft.

## 5. Check and hand off

```bash
cd ~/workspace/coding-experience && source ~/.nvm/nvm.sh && nvm exec 26 npx prettier --check src/posts/<file> && nvm exec 26 npm run check
```

The repo needs Node 26 (`.nvmrc`). Fix anything that fails. Then reply with:

- The file path.
- `npm run dev` to preview it; drafts show with "(DRAFT)".
- A reminder that publishing means removing the `draft` line.

Don't commit or push. The user reviews the draft first.
