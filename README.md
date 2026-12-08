# CRDLE website mockup: deploy to Vercel (free)

This folder is the complete review site: all 9 pages, animations, header dropdowns,
accessibility assistant, quiz and role builder, in one `index.html`.
It is set to `noindex`, so search engines will not list the review link.

## Option A: Vercel website + GitHub (no installs, about 5 minutes)
1. Sign in at https://github.com (free) and click **New repository**. Name it `crdle-review`, keep it Private, click **Create repository**.
2. On the new repo page, click **uploading an existing file**, drag in `index.html`, `vercel.json` and `README.md`, then click **Commit changes**.
3. Sign in at https://vercel.com with your GitHub account (free Hobby plan).
4. Click **Add New… → Project**, pick `crdle-review`, then **Deploy**. Leave all settings as they are.
5. You get a link like `https://crdle-review.vercel.app`. Send that to reviewers. They don't need an account.

To update later, upload the new `index.html` to the repo; Vercel redeploys automatically.

## Option B: Vercel command line (about 2 minutes, needs Node.js)
1. Open a terminal in this folder.
2. Run `npx vercel` and follow the prompts (log in with email or GitHub, accept the defaults).
3. Run `npx vercel --prod` to publish. The command prints your `.vercel.app` link.

## Page links for reviewers
Add one of these to the end of your link to open a page directly:
`#sales-support` · `#custom-roles` · `#enterprise` · `#white-label` · `#resources` · `#case-study` · `#about` · `#careers`

Note: forms and the quiz show confirmation messages but do not send data yet.
