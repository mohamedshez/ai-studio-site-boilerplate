# AI Studio → GitHub → Cloud Run

A starter for company websites. Edit the site in Google AI Studio, push it to GitHub, and it goes live on Google Cloud Run.

![Next.js 16](https://img.shields.io/badge/Next.js-16-4285f4?style=flat&labelColor=3c4043&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-ea4335?style=flat&labelColor=3c4043&logo=react&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-f29900?style=flat&labelColor=3c4043&logo=typescript&logoColor=white)
![Node 22](https://img.shields.io/badge/Node-22-34a853?style=flat&labelColor=3c4043&logo=nodedotjs&logoColor=white)

```mermaid
flowchart LR
    E["✏️ Edit<br/>AI Studio or locally"] -->|"push to dev"| D["🔒 Development site<br/>sign-in, banner,<br/>hidden from search"]
    D -->|"merge to main"| M["main"]
    M -->|"tag v1.2.0"| A{"Approval,<br/>if you add reviewers"}
    A --> P["🌍 Production site<br/>public"]
```

| | Development | Production |
| --- | --- | --- |
| **Updates when** | you push to `dev` | you push a version tag that is on `main` |
| **Who can see it** | people with the sign-in | everyone |
| **Search engines** | told to stay away | welcome |

The contact form sends each enquiry to the inbox for its topic. The example company, Larkfield Labs, is fictional.

## Five minutes: see it locally

You need Node.js 22.18 or later.

```bash
git clone https://github.com/mohamedshez/ai-studio-site-boilerplate.git
cd ai-studio-site-boilerplate
cp .env.example .env.local
npm ci
npm run dev
```

Open <http://localhost:3000> and sign in with the `DEV_AUTH_USER` and `DEV_AUTH_PASSWORD` values from `.env.local`.

The example values are enough to see every page. With `SMTP_HOST` empty, the contact form runs in dry-run mode: nothing is sent, and the page tells you which inbox the message would have gone to.

<details>
<summary>Prefer the container?</summary>

```bash
docker build -t site .
docker run --rm -p 8080:8080 -e SITE_ENV=production -e CONTACT_TO_GENERAL=hello@example.com site
```

</details>

## Launch checklist

- [ ] [Set up Google Cloud](#1-google-cloud)
- [ ] [Set up GitHub](#2-github)
- [ ] Push to `dev` and look at the development site
- [ ] Merge to `main` and [push a version tag](#releasing)
- [ ] [Connect your domain](#3-your-domain)

### 1. Google Cloud

1. Create a Google Cloud project and attach billing.
2. Open Cloud Shell in that project, clone this repository, and run:

   ```bash
   PROJECT_ID=your-project-id GITHUB_REPO=your-name/your-repo bash scripts/gcp-setup.sh
   ```

   The default region is `europe-west1`. Set `REGION` to change it. Cloud Run domain mapping is not available in every region, so check before choosing another.

3. Keep the six values it prints for the next section.

The script creates an image repository, an account the site runs as (with no permissions), an account GitHub deploys as, and a trust link so GitHub Actions can deploy from this one repository without a stored key.

### 2. GitHub

Under **Settings → Secrets and variables → Actions**, add the six values from the script as **repository variables**:

`GCP_PROJECT_ID`, `GCP_REGION`, `GAR_REPOSITORY`, `WIF_PROVIDER`, `DEPLOY_SERVICE_ACCOUNT`, `RUNTIME_SERVICE_ACCOUNT`

Under **Settings → Environments**, create two environments, `development` and `production`, and add these to each:

| Name | Kind | development | production |
|---|---|---|---|
| `SITE_URL` | variable | yes | yes |
| `CONTACT_TO_GENERAL` | variable | yes | yes |
| `CONTACT_TO_SALES`, `CONTACT_TO_CAREERS`, `CONTACT_TO_SUPPORT` | variable | optional | optional |
| `DEV_AUTH_USER`, `DEV_AUTH_PASSWORD` | secret | yes | no |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_FROM` | variable | optional | optional |
| `SMTP_PASSWORD` | secret | optional | optional |

On `production`, add **required reviewers** so each production deploy waits for a named person to approve it.

### 3. Your domain

Cloud Run can serve a subdomain while DNS stays with your registrar:

1. `gcloud domains verify example.com`, then add the TXT record it gives you at your registrar.
2. Create a mapping for each site:

   ```bash
   gcloud beta run domain-mappings create --service site-prod --domain www.example.com --region europe-west1
   ```

3. Add the CNAME record it prints at your registrar and wait for the certificate.
4. Set `SITE_URL` for that environment in GitHub and deploy again.

## Releasing

- **Change something:** commit to `dev` and push. The development site updates in a few minutes.
- **Release:** merge `dev` into `main`, then tag and push:

  ```bash
  git tag v1.2.0
  git push origin v1.2.0
  ```

  The tag must be on `main`. The workflow refuses it otherwise.
- **Check what is live:** open `/api/health` on either site.

Each deploy replaces all settings on the Cloud Run service with the values held in GitHub. Change settings in GitHub, not in the Cloud console, or the next deploy will undo them.

## Reference

### Settings

All settings are read when the site runs, not when it is built, so the same image serves both sites.

| Setting | Purpose |
|---|---|
| `SITE_ENV` | `production` makes the site public and indexable. Anything else is a development site. |
| `SITE_URL` | Public address, used in `robots.txt` and the sitemap. |
| `APP_VERSION` | Reported by `/api/health`. Set by the deploy workflows. |
| `DEV_AUTH_USER`, `DEV_AUTH_PASSWORD` | Development-site sign-in. If either is missing, a development site returns 503 for everything. |
| `CONTACT_TO_GENERAL` | Default inbox. Required. |
| `CONTACT_TO_SALES`, `CONTACT_TO_CAREERS`, `CONTACT_TO_SUPPORT` | Optional inbox per topic. Each falls back to the general inbox. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Mail server. Leave `SMTP_HOST` empty for dry-run mode. |

Never commit `.env.local` or any real value. Real values live in GitHub, as described below.

### Tests

Run `npm test` and `npm run build`. GitHub runs the same checks on pull requests and on pushes to `dev` and `main`.

### Files

| Path | Purpose |
|---|---|
| `src/app/` | Pages, and the `robots.txt` and sitemap rules. |
| `src/app/contact/ContactForm.tsx` | The form. |
| `src/app/api/contact/route.ts` | Receives the form, picks the inbox, sends the mail. |
| `src/app/api/health/route.ts` | Reports the live version. Not behind the sign-in. |
| `src/lib/contact.ts` | Topics, validation and inbox routing, with tests alongside. |
| `src/proxy.ts` | Development-site sign-in and the "do not index" header. Next.js 16 names this file `proxy`, not `middleware`. |
| `next.config.mjs` | Container output and example redirects. |
| `Dockerfile` | Builds the image. |
| `scripts/deploy.sh` | Build, deploy and confirm. Used by both deploy workflows. |
| `scripts/gcp-setup.sh` | One-time Google Cloud setup. |
| `.github/workflows/` | Checks, development deploy, production deploy. |

To add a contact topic, add it to `TOPICS` in `src/lib/contact.ts`, add its `CONTACT_TO_…` name to the list in `scripts/deploy.sh`, and pass it through in both deploy workflows.

### Troubleshooting

> **Every page returns 503.** Set `DEV_AUTH_USER` and `DEV_AUTH_PASSWORD` in `.env.local`, then restart.

> **`npm test` fails on the `.ts` files.** Run `node -v`. You need 22.18 or later.

> **Port 3000 is in use.** Run `npm run dev -- -p 3001` and open <http://localhost:3001>.
