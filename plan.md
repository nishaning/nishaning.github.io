# Personal Website & Blog — Execution Plan

## Objective

Create a low-maintenance personal website and blog that:

* Is free to host
* Is easy to update (≤ 3 minutes per post)
* Requires no database or server maintenance
* Uses plain text writing
* Is deployable automatically to the public internet

Primary use:
Research notes, investment thoughts, technical learning logs, and long-form writing.

---

## Technology Choice

We will build a **static site blog** using:

| Component      | Purpose                         |
| -------------- | ------------------------------- |
| Astro          | Website generator (blog engine) |
| Markdown (.md) | Writing posts                   |
| Git            | Version control                 |
| GitHub         | Hosting + deployment            |
| GitHub Pages   | Public website                  |

Why static site:

* No backend
* No CMS
* No breakage
* Extremely fast
* Full ownership

---

## Final System Architecture

User writes post → saves `.md` file → commits to Git → pushes to GitHub → GitHub Actions builds site → GitHub Pages publishes website.

No manual deployment.

---

## Initial Setup Tasks

### 1. Install Required Software

#### NodeJS

Download LTS version from:
[https://nodejs.org](https://nodejs.org)

Verify:

```
node -v
```

#### Git

Download:
[https://git-scm.com/downloads](https://git-scm.com/downloads)

Verify:

```
git --version
```

---

### 2. Create Website Project

Run:

```
npm create astro@latest
```

Choose:

* Template: Blog
* TypeScript: No
* Install dependencies: Yes
* Initialize Git: Yes

Enter project folder:

```
cd my-astro-site
```

Start local server:

```
npm run dev
```

Open browser:

```
http://localhost:4321
```

Confirm site loads.

---

## Content Structure

All posts live in:

```
src/content/blog/
```

Each blog post is a Markdown file:

```
post-name.md
```

---

### Post Template

Every post must begin with front-matter:

```
---
title: "Post Title"
pubDate: 2026-02-08
description: One sentence summary.
---

Write content here.
```

Markdown features allowed:

* headings
* bullet points
* code blocks
* images
* links

---

## Publishing to Internet

### 1. Create GitHub Repository

Repository name MUST be:

```
<github-username>.github.io
```

Example:

```
nishantsingh.github.io
```

---

### 2. Connect Local Project to GitHub

Inside project directory:

```
git remote add origin https://github.com/<username>/<username>.github.io.git
git branch -M main
git push -u origin main
```

---

### 3. Enable GitHub Pages

GitHub → Repository → Settings → Pages

Select:
**Deploy using GitHub Actions**

Choose Astro workflow.

Wait ~2 minutes.

Website URL:

```
https://<username>.github.io
```

---

## Normal Update Workflow (Important)

Whenever a new post is written:

1. Create new Markdown file in `src/content/blog/`
2. Write article
3. Save file

Then run:

```
git add .
git commit -m "new post"
git push
```

GitHub automatically rebuilds and publishes the website.

No manual deployment required.

---

## Folder Responsibilities

| Folder           | Meaning             |
| ---------------- | ------------------- |
| src/pages        | Website pages       |
| src/content/blog | Blog posts          |
| public           | Images, PDFs, files |
| src/layouts      | Page templates      |

---

## Adding Images

Place images in:

```
public/images/
```

Use in Markdown:

```
![caption](/images/image-name.png)
```

---

## Future Enhancements (Later Phase)

Planned additions:

* About page
* Research index
* Topic tags (AI, semiconductors, markets)
* PDF downloads
* Charts/figures
* Reading list

---

## Success Criteria

The project is successful when:

1. Local site runs at localhost
2. Website is live on GitHub Pages
3. A new post can be published in under 3 minutes
4. No manual deployment steps are needed
5. Site survives computer restart with no reconfiguration

---

## Maintenance Policy

Never:

* install random plugins
* add a database
* add a server
* migrate to WordPress

Always:

* write posts as Markdown
* push via Git
* keep system minimal

This project should remain a static site permanently.
