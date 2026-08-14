---
name: makeitlive
description: >
  Deploy the current project to a live, public URL with makeitlive, and redeploy it
  after changes. Use this skill whenever the user wants their project online or
  reachable by other people - "deploy", "redeploy", "ship it", "ship this", "put this
  online", "make it live", "host this", "publish this", "push it live", "give me a
  link", "give me a link to share", "can you get this on the internet", "how do people
  access this", "send this to my friend", or asks for a demo, staging or preview URL -
  even if they never say "makeitlive". Also use it when a previous deploy is still
  running and they ask how it's going.
allowed-tools: Bash(curl:*), Bash(tar:*), Bash(git:*), Bash(shasum:*), Read, Glob, Write, Edit
---

# makeitlive

Deploy a directory. The server analyses, builds, deploys, fixes failures and verifies
the result in a real browser. You package and poll; you do not diagnose builds.

## State

`.makeitlive.json` in the project root: `{ "app_id", "app_token", "api_base" }`.

- **Present** → this is a redeploy of that app. Never create a second app for a
  directory that already has this file.
- **Absent** → first deploy. After the first response returns `app_token`, write the
  file and add `.makeitlive.json` to `.gitignore` (create it if needed). The token
  is returned once and never again; losing it means losing the app.

Default `api_base`: `https://y4ghjxiyofwrjby6fiebc4h3xm0bmuqq.lambda-url.us-east-1.on.aws`

## Package

Clean git tree:
```
git archive --format=tar.gz -o /tmp/ml.tgz HEAD -- . \
  ':(exclude).env*' ':(exclude).makeitlive.json' ':(exclude)node_modules' \
  ':(exclude)dist' ':(exclude)build' ':(exclude).next' ':(exclude)target'
```
The exclude pathspecs are **not optional**: `git archive HEAD` ships everything
committed, and a committed `.env` is common - without them this uploads secrets.

Otherwise:
```
tar --exclude-vcs -czf /tmp/ml.tgz --exclude=node_modules --exclude=.git \
  --exclude='.env*' --exclude=.makeitlive.json --exclude=dist --exclude=build \
  --exclude=.next --exclude=target --exclude=__pycache__ --exclude=.venv .
```

Never upload `.env` files, even if the user asks. Secrets go through the flow below.

## Deploy

```
# 1. allocate  (send -H "Authorization: Bearer $TOKEN" on a redeploy)
curl -sX POST $API/v1/deploys -H 'Content-Type: application/json' \
  -d '{"name":"<dir-name>","message":"<one line: what changed>"}'
# -> deploy_id, upload_url, upload_headers, status_url, app_token (first time only)

# 2. upload  (send exactly the headers from upload_headers - they are signed)
curl -sX PUT --upload-file /tmp/ml.tgz \
  -H 'Content-Type: application/gzip' -H 'x-amz-tagging: pending=true' "$UPLOAD_URL"

# 3. start
curl -sX POST $API/v1/deploys/$DEPLOY_ID/start -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -H "Idempotency-Key: $(shasum /tmp/ml.tgz | cut -c1-16)" -d '{}'

# 4. poll every 5s (jitter ±1s), give up after 15 minutes
curl -s $API/v1/deploys/$DEPLOY_ID -H "Authorization: Bearer $TOKEN"

# 5. after the FIRST verified_live only - the claim link, valid 15 minutes
curl -sX POST $API/v1/apps/$APP_ID/claim -H "Authorization: Bearer $TOKEN"
```

Relay each status change as one short line. Statuses: `queued`, `analysing`,
`building`, `deploying`, `verifying`, `recovering`, `needs_input`, `verified_live`,
`failed`, `expired`.

## Rules

- **Never say it worked unless `verified` is `true`.** "Build finished", "deploying"
  and "succeeded" are not success. Only `verified_live` is.
- On `recovering`, say the build hit a problem and is being fixed automatically. Do
  not offer to fix it yourself; the server is already doing it.
- On `failed`, report `diagnosis.summary_plain` faithfully and stop. Do not speculate
  about causes beyond what `diagnosis` says.
- On `needs_input`, read `needed_from_user.answerable_by`:
  - `agent` → answer it yourself from the repository, then
    `POST /v1/deploys/$ID/answer` with `{"reply":"..."}`. Do not interrupt the user.
  - `human` → give them `secure_input_url` and one plain sentence about what is
    needed. Never ask them to paste a secret into the chat. Keep polling.
- **Never print `app_token`, any secret, or the contents of a `.env` file.**

## Reply format

End every deploy with three short parts: what you did / the result (the URL, and the
screenshot link when verified) / what is next. After a first successful deploy, say
once that the app expires in 48 hours unless claimed, and give them `claim_url` from
step 5. Without that link the app is deleted; do not paraphrase it, print it.
