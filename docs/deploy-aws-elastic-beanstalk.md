# Deploying to AWS (Elastic Beanstalk + CloudFront + Amplify Hosting)

This sets up the API on AWS, with the React frontend
([journeyplanninguidraft](https://github.com/bilitixi/journeyplanninguidraft)) on AWS Amplify Hosting and the
database on Neon:

```
   https://main.xxxx.amplifyapp.com              https://dxxxx.cloudfront.net
   Amplify Hosting (React app)  ── /api/... ──▶  CloudFront (HTTPS)
   builds from GitHub on push to main                  │ HTTP
                                                       ▼
                                     Elastic Beanstalk (one EC2 instance,
                                     .NET 8 on Amazon Linux 2023)
                                                       │ TLS
                                                       ▼
                                          Neon PostgreSQL (same region)
```

- The single-instance Elastic Beanstalk environment has no load balancer, so no HTTPS of its own. A CloudFront
  distribution in front of it provides the HTTPS address the frontend calls.
- The frontend and the API are on different addresses, so the API's `CORS_ORIGINS` must list the frontend's.
- Amplify builds the frontend itself on every push to `main`. GitHub Actions
  ([deploy-elasticbeanstalk.yml](../.github/workflows/deploy-elasticbeanstalk.yml)) deploys the API, signing in to
  AWS with OIDC, so no AWS keys are stored in GitHub.

Rough monthly cost at low traffic: EC2 t4g.micro/t3.micro about $6–8, its public IPv4 address about $3.65, disk about
$1, CloudFront and Amplify a few cents, Neon free plan $0. **About $11–13/month.** Check current prices for your
region.

Create everything in **the AWS region of your Neon project** (Neon console → project → Settings, e.g. "AWS Asia
Pacific 2 (Sydney)" = `ap-southeast-2`). Every API request makes a few database queries, and crossing regions adds
tens to hundreds of milliseconds to each.

Before starting, merge the deployment changes into `main` in both repos, and if the console says "The security token
included in the request is invalid", sign out and back in.

## 1. IAM roles for Elastic Beanstalk (once per AWS account)

IAM → **Roles** → **Create role** → *AWS service* → service **Elastic Beanstalk**. Do this twice:

| Use case | Policies | Role name |
|---|---|---|
| **Elastic Beanstalk - Compute** (used by the EC2 server) | keep the preselected ones; make sure `AWSElasticBeanstalkWebTier` is included | `aws-elasticbeanstalk-ec2-role` |
| **Elastic Beanstalk - Environment** (used by the Beanstalk service) | keep the preselected ones | `aws-elasticbeanstalk-service-role` |

## 2. Elastic Beanstalk environment

Elastic Beanstalk → **Create environment**:

| Setting | Value |
|---|---|
| Environment tier | Web server environment |
| Application name | `journey-planning` |
| Environment name | `journey-planning-api` |
| Domain | e.g. `journey-planning-api` → `journey-planning-api.<region>.elasticbeanstalk.com` |
| Platform | .NET Core on Linux, branch **.NET 8 running on 64bit Amazon Linux 2023** |
| Application code | Sample application (GitHub Actions deploys the real one) |
| Presets | **Single instance** (it gets a public Elastic IP automatically) |
| Service role | Use an existing service role → `aws-elasticbeanstalk-service-role` |
| EC2 instance profile | `aws-elasticbeanstalk-ec2-role` |
| VPC / subnets | Default VPC, all its (public) subnets |
| Database | Leave off (Neon) |
| Root volume, security groups | Defaults |
| Instance types | `t3.micro`, or architecture `arm64` with `t4g.micro` |
| Health reporting | Enhanced |
| Managed platform updates | Activated |

**Environment properties** (on the *Updates, monitoring, and logging* step, or later under **Configuration →
Updates, monitoring, and logging → Edit**):

| Name | Value |
|---|---|
| `DATABASE_URL` | Neon connection string, from Neon's **Connect** dialog with **connection pooling off** |
| `JWT_SECRET_KEY` | Same value as on Render, so existing logins stay valid |
| `OPENWEATHER_API_KEY` | your key |
| `OPENROUTER_API_KEY` | your key (optional) |
| `MAILGUN_API_KEY` / `MAILGUN_DOMAIN` | for verification and reset emails |
| `CORS_ORIGINS`, `FRONTEND_URL` | set in step 5, once the Amplify address exists |

Don't set `PORT` (the repo sets it to 5000) or any `MYSQL_*` variable (`MYSQL_URL` would win over `DATABASE_URL`).

When the environment is green, `http://journey-planning-api.<region>.elasticbeanstalk.com` shows AWS's sample page.

## 3. CloudFront: HTTPS for the API

CloudFront → **Create distribution** (choose pay-as-you-go if asked about a pricing plan):

| Setting | Value |
|---|---|
| Origin | type **Other** / custom origin; domain `journey-planning-api.<region>.elasticbeanstalk.com` |
| Origin protocol | **HTTP only**, port 80 |
| Origin response timeout | **60** seconds (AI recommendations can be slow) |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed HTTP methods | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE |
| Cache policy | **CachingDisabled** |
| Origin request policy | **AllViewerExceptHostHeader** (passes the `Authorization` header, CORS headers and query strings) |
| Web Application Firewall | Do not enable (costs extra) |

Note the distribution's domain name, `dxxxx.cloudfront.net`. Once it has finished deploying,
`https://dxxxx.cloudfront.net/` shows the sample page over HTTPS.

## 4. Amplify Hosting: the frontend

Amplify → **Create new app** → **GitHub** → authorize Amplify for the `journeyplanninguidraft` repository → branch
`main`.

- Build settings: keep the detected ones (`npm ci`, `npm run build`, output directory `build`).
- **Advanced settings → Environment variables:** `REACT_APP_API_URL` = `https://dxxxx.cloudfront.net` (no trailing
  slash). It's built into the app, so after changing it, redeploy.
- **Save and deploy.**

Then in the app → **Hosting → Rewrites and redirects → Manage redirects → Add rewrite**, so that routes like
`/dashboard` load the app instead of a 404:

- Source address:
  `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json|webp)$)([^.]+$)/>`
- Target address: `/index.html`
- Type: **200 (Rewrite)**

Note the app's address, `https://main.xxxx.amplifyapp.com`.

## 5. Tell the API where the frontend is

Elastic Beanstalk → environment → **Configuration → Updates, monitoring, and logging → Edit → Environment
properties**:

| Name | Value |
|---|---|
| `CORS_ORIGINS` | `https://main.xxxx.amplifyapp.com,localhost` (add your own domain later, comma-separated) |
| `FRONTEND_URL` | `https://main.xxxx.amplifyapp.com` (base of the links in verification and reset emails) |

## 6. Let GitHub Actions deploy the API

1. IAM → **Identity providers → Add provider**: OpenID Connect, URL `https://token.actions.githubusercontent.com`,
   audience `sts.amazonaws.com` (once per account).
2. IAM → **Roles → Create role** → *Web identity*: provider `token.actions.githubusercontent.com`, audience
   `sts.amazonaws.com`, GitHub organization `bilitixi`, repository `JourneyPlanningAPI.NET`, branch `main` →
   permission **`AdministratorAccess-AWSElasticBeanstalk`** → name `github-deploy-journey-planning`. Its trust
   policy should end up as:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
        "StringLike": { "token.actions.githubusercontent.com:sub": "repo:bilitixi/JourneyPlanningAPI.NET:ref:refs/heads/main" }
      }
    }
  ]
}
```

3. In this repo: **Settings → Secrets and variables → Actions → Variables**:

| Variable | Value |
|---|---|
| `AWS_REGION` | e.g. `ap-southeast-2` |
| `AWS_ROLE_ARN` | `arn:aws:iam::<ACCOUNT_ID>:role/github-deploy-journey-planning` |
| `EB_APPLICATION` | `journey-planning` |
| `EB_ENVIRONMENT` | `journey-planning-api` |

The workflow skips itself until `EB_ENVIRONMENT` is set.

## 7. Deploy and check

1. **Actions → Deploy to AWS Elastic Beanstalk → Run workflow** on `main` (about 5 minutes). From then on every push
   to `main` deploys.
2. `https://dxxxx.cloudfront.net/` shows `Hello World!` and `https://dxxxx.cloudfront.net/api/journeys` shows
   `{"error":"Token is missing"}`. The API exits at startup if it can't reach the database, so this also means the
   database connection works.
3. `https://main.xxxx.amplifyapp.com/`: log in (or register and check the verification email) and create a journey.

If the deploy fails or the environment turns red: Elastic Beanstalk → environment → **Logs → Request logs → Last 100
lines**, `web.stdout.log`. `Could not initialise the database` means a wrong `DATABASE_URL`. If the site loads but
every request fails, open the browser's developer console: a CORS error means `CORS_ORIGINS` doesn't exactly match
the Amplify address.

## 8. Optional

- **Your own domain** (e.g. `journeyplanningapp.bilitixi.org`): Amplify → **Hosting → Custom domains** issues the
  certificate and shows the DNS records to add. Then add the domain to `CORS_ORIGINS` and set `FRONTEND_URL` to it.
  For a custom API domain too (e.g. `api.bilitixi.org`), request a certificate in **ACM in us-east-1** (CloudFront
  only uses certificates from there), add it to the distribution's alternate domain names, add a CNAME to
  `dxxxx.cloudfront.net`, and change `REACT_APP_API_URL` in Amplify.
- **Only allow traffic through CloudFront:** in the environment's security group (EC2 → Security Groups →
  `awseb-...`), change the inbound HTTP rule's source from `0.0.0.0/0` to the managed prefix list
  `com.amazonaws.global.cloudfront.origin-facing`. Otherwise the API can also be reached over plain HTTP at the
  `elasticbeanstalk.com` address.
- **Turning it off:** terminating the Elastic Beanstalk environment stops the EC2 and IP charges; delete the
  CloudFront distribution and the Amplify app separately.

The frontend repo also contains a workflow for hosting it on S3 + CloudFront instead of Amplify
(`.github/workflows/deploy-aws.yml`); it stays inactive unless its `S3_BUCKET` variable is set.
