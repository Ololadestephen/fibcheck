# fibcheck

fibcheck is a lie detector for READMEs and docs. It reads a web app's documentation, picks the claims a browser can test, and has [Kane CLI](https://www.npmjs.com/package/@testmuai/kane-cli) check each one in a real browser against the running app. Every result is kept with Kane's step screenshots, and nothing is called wrong until Kane has failed it twice, a control has passed, and a person has read the evidence.

Built for the Kane CLI Hackathon, with Claude Code.

**[Watch the 3-minute demo](https://youtu.be/B0KyQp1jjSk)**: one outdated line in Mealie's docs, followed from Kane's first failed run to the fix the maintainers merged.

## What it found

- **[The fibcheck index](index/README.md):** 8 popular self-hosted web apps checked. 0 of 17 README claims were false. In their docs pages and wikis, 4 wrong or stale instructions were confirmed across 3 projects (Linkding 2, Mealie 1, Uptime Kuma 1), each with two failing Kane runs, a passing control and screenshots. For three of them, Kane also passed a fresh run that followed the corrected wording.
- **A fix merged upstream:** Mealie's maintainers merged our docs fix ([mealie-recipes/mealie#9212](https://github.com/mealie-recipes/mealie/pull/9212)). A docs PR to Linkding is open, and a note is on the Uptime Kuma issue about the same menu.
- **Live on pull requests:** in [this demo pull request](https://github.com/Ololadestephen/fibcheck/pull/1), the GitHub Action started Linkding in Docker on GitHub's free runner, Kane failed an outdated "Admin tab" step twice while the control passed, and the comment flagged the line for review ([run log and screenshots](https://github.com/Ololadestephen/fibcheck/actions/runs/44762871602)).
- **Share cards** for each finding are in [index/cards](index/cards): a meter with how many of the app's checked lines held up (a "fib meter" only for our own projects; other projects get a neutral docs meter), a verdict stamp and caption, the quoted line, Kane's own screenshot (only scaled) and the evidence. `fibcheck card <id> --animate` also writes an animated GIF of the card.

## See it

The comment fibcheck posted on the [demo pull request](https://github.com/Ololadestephen/fibcheck/pull/1), after a change put back Linkding's old "click the *Admin* tab" step (rendered from the comment's text):

<img src="docs/images/pr-comment.png" alt="fibcheck's pull request comment: line 5 unconfirmed, Kane failed it twice and the control passed, listed for a person's review" width="600">

Kane's own screenshot from that run, at the moment the check failed: the Settings page, with no menu open and no Admin tab in its content.

<img src="docs/images/kane-settings-no-admin-tab.jpg" alt="Kane screenshot of Linkding's Settings page with no Admin tab" width="600">

The HTML report for a saved check (`fibcheck report examples/sample-check/check.json`), and an animated share card drawn from a finding (`fibcheck card <id> --animate`):

<img src="docs/images/report.png" alt="fibcheck HTML report for the Linkding check: one outdated claim, with its Kane runs" width="600">

<img src="index/cards/mealie-faq-disable-ingredient-amounts.gif" alt="Animated share card for the Mealie FAQ finding: the docs meter needle swings to 3 of 5 Mealie lines held up, stamped OUTDATED, with the quoted FAQ line, Kane's screenshot, failed in 2 separate runs, control passed, fix merged by the maintainers" width="600">

## How it works

1. **Read and rank.** fibcheck's agent reads the README and docs, quotes each claim a browser can test, and ranks the most specific first: named menus, tabs, buttons and settings, defaults, shortcuts and step-by-step instructions, because those go stale when an interface changes.
2. **Write the check.** For each claim it writes a Kane check: browser steps and explicit assertions. A claim that names a tab, menu, button, link or dropdown must start with an assertion of that exact label, in the place the docs name.
3. **Run Kane.** `kane-cli run` executes the check in a real browser. Kane alone decides whether the run passed or failed; fibcheck reads its NDJSON result, steps and evidence pack.
4. **Question the result.** The agent reads Kane's run and says whether it really tested the claim as written. A pass through a different menu does not count. A failure is reproduced in a separate run, and a control that should pass rules out a test mistake. Kane's own blame label is a hypothesis, overruled with evidence when the screenshots disagree.
5. **A person decides.** Two failures, a reason the test was not at fault, and a passing control make a candidate finding. A person reads the screenshots before anything is called false or outdated.
6. **Attack the fix.** Before a docs fix is suggested, an attacking agent tries the shortcuts a hurried editor might take, and each one must be rejected (see [below](#the-attacking-agent)).

fibcheck's agent runs on Google Gemini by default, or on any OpenAI-compatible model you choose. Kane CLI is the only judge of whether a browser run passed.

## For judges

There are three ways to try fibcheck:

1. **With the judges' Gemini key.** The submission form includes a Gemini API key for judging. It is never in this repository. Put it in `.env` as `GEMINI_API_KEY=...` and follow the quick start. Kane CLI needs your own TestMu AI account (`kane-cli login`).
2. **With your own model.** Set `FIBCHECK_MODEL_BASE_URL`, `FIBCHECK_MODEL_API_KEY` and `FIBCHECK_MODEL` as shown in [Use your own model](#use-your-own-model), then follow the quick start.
3. **With no keys at all.** In a clone of this repository, run `npx fibcheck report examples/sample-check/check.json`. It rebuilds `report.html` and `badge.svg` from a real saved check, without calling Kane or any model: the Linkding check that found the outdated Admin tab step, with both failing Kane runs, the passing control and their 55 step screenshots. The [fibcheck index](index/README.md) links every other claim to its screenshots.

## Quick start

fibcheck is on npm as [`fibcheck`](https://www.npmjs.com/package/fibcheck). Use Node.js 22 or newer with Git, Docker, Kane CLI, and a model for fibcheck's agent. Start Docker and put `GEMINI_API_KEY` in `.env` in the directory where you run fibcheck (use a Gemini project on the free tier), or choose another model as described in [Use your own model](#use-your-own-model).

```sh
npm install -g @testmuai/kane-cli
kane-cli login --oauth
npx fibcheck check sissbruecker/linkding --max-claims 1
```

The check prints the path to its `check.json`. Pass that path to `report` to write `report.html` and `badge.svg` beside it.

```sh
npx fibcheck report runs/<run-id>/check.json
```

To work on fibcheck itself, clone this repository and run `npm ci && npm run build`; `node dist/cli.js` then runs the same commands from your copy.

The Linkding GitHub clone URL also selects the bundled target. For another public web app, create a target JSON describing its repository, Docker image, port, and any login steps. Use `targets/linkding.json` as an example and pass your file to `check`. `--only` selects a claim by ID. fibcheck ranks the testable claims by how specific they are: named menus, tabs, buttons and settings, default values, shortcuts and step-by-step instructions come first, because those are the lines that go stale when an interface changes. The top `--max-claims` claims are tested (5 by default; 5 to 10 is a good range), and the rest are listed in the report as not tested, in ranked order, with the reasons for each score in `check.json`.

To check an app that is already running somewhere, with no Docker, pass its address with `--url`. Use `--login` to describe your own sign-in, writing `{{NAME}}` for each value, and put the values in `.env` as `FIBCHECK_LOGIN_NAME=...`. They are passed to Kane as secret variables and are never sent to Gemini.

```sh
npx fibcheck check sissbruecker/linkding --url https://bookmarks.example.org \
  --login "If the login form is shown, sign in as {{user}} with password {{pass}}." --max-claims 2
```

Use `--max-kane-runs 12` to cap Kane invocations per check, including retries and controls. If the budget runs out before a required follow-up, the claim stays unconfirmed. The report lists claims that were never started. Use `--max-kane-runs 0` to extract claims without starting the app or Kane.

## Use it on your own project

Run fibcheck with `npx fibcheck <command>`, or install it with `npm install -g fibcheck` and run `fibcheck <command>`. Run it from the folder that holds your `.env`.

1. **Describe your app** in a target file. Point `repo` at your repository (a Git URL or a local folder) and list any docs beyond the README. Either give a Docker image to start, or leave `app` out and pass `--url` for an app that is already running:

   ```json
   {
     "name": "my-app",
     "repo": "https://github.com/me/my-app",
     "docs": ["docs/getting-started.md"],
     "app": {
       "image": "me/my-app:1.4.0", "port": 8080, "containerPort": 80, "readyPath": "/",
       "env": { "ADMIN_USER": "demo", "ADMIN_PASSWORD": "{{secret:app_pass}}" }
     },
     "login": "If a login form is shown, sign in as demo with password {{app_pass}}."
   }
   ```

   `{{secret:app_pass}}` makes fibcheck generate a fresh password for each run, pass it to the container, and give it to Kane as a secret variable. With `--url`, write `{{pass}}` in `--login` instead and put `FIBCHECK_LOGIN_PASS=...` in `.env`. [targets/linkding.json](targets/linkding.json) is a working example.

2. **Run a check:** `npx fibcheck check my-app.json --max-claims 5`. fibcheck ranks the claims, Kane tests the top five, and `report` turns the saved `check.json` into an HTML report with every screenshot.
3. **Read the candidates.** A line that Kane failed twice while a control passed is a candidate finding. Open its screenshots and decide. fibcheck never calls a line false on its own.
4. **Confirm it, fix the docs, then attack the fix.** Once you have read the screenshots, record the finding with `npx fibcheck confirm runs/<run>/check.json <claim-id> --verdict outdated --fix "<the corrected sentence>" --findings findings.json`. It refuses anything without two failed Kane runs and a passing control, and copies Kane's screenshots beside the findings file. Then run `npx fibcheck attack <finding-id> --url <app address> --findings findings.json`: the attacker must fail to make the old check pass with a shortcut before you send the fix, and `card` draws a share card from the same entry.
5. **Keep it checked on every pull request.** Freeze the checks with `npx fibcheck freeze docs/getting-started.md --out docs/fibcheck.claims.json`, review each one, and add the [GitHub Action](#check-docs-changes-in-github-actions) with that file as `claims-file`.

## Commands

| Command | What it does |
|---|---|
| `fibcheck check <target.json \| repository>` | Reads the docs, ranks the claims and runs the top ones with Kane. Options: `--max-claims`, `--max-kane-runs`, `--only`, `--url`, `--login` |
| `fibcheck report <check.json>` | Writes `report.html` and `badge.svg` from a saved check, without calling Kane or any model |
| `fibcheck freeze <docs.md> --out <claims.json>` | Writes the checks for a docs file once, for a person to review and commit (see [frozen checks](#check-docs-changes-in-github-actions)) |
| `fibcheck confirm <check.json> <claim-id> --verdict false\|outdated` | Records a candidate finding you have reviewed in a findings file, with Kane's screenshots, for `card` and `attack` |
| `fibcheck attack <finding-id> --url ADDRESS` | Tries lazy fixes for a recorded finding against the running app |
| `fibcheck card <finding-id \| --all> [--animate] [--no-link]` | Draws a share card for a recorded finding from its verdict and Kane screenshot; `--animate` also writes a GIF (needs ffmpeg), `--no-link` leaves the repository address off |

Run them with `npx fibcheck <command>`, or as `fibcheck <command>` after `npm install -g fibcheck`.

## Use your own model

Gemini's free tier is the default. To use any OpenAI-compatible model instead, set three values in `.env`. fibcheck then uses that model for every step, and no Gemini key is needed.

```sh
# OpenAI
FIBCHECK_MODEL_BASE_URL=https://api.openai.com/v1
FIBCHECK_MODEL_API_KEY=sk-...
FIBCHECK_MODEL=gpt-4.1-mini

# NEAR AI Cloud
FIBCHECK_MODEL_BASE_URL=https://cloud-api.near.ai/v1
FIBCHECK_MODEL_API_KEY=...
FIBCHECK_MODEL=google/gemini-2.5-flash-lite

# OpenRouter
FIBCHECK_MODEL_BASE_URL=https://openrouter.ai/api/v1
FIBCHECK_MODEL_API_KEY=sk-or-...
FIBCHECK_MODEL=meta-llama/llama-3.3-70b-instruct

# A local Ollama model (no key needed on this machine)
FIBCHECK_MODEL_BASE_URL=http://localhost:11434/v1
FIBCHECK_MODEL=qwen3:8b
```

Use one block at a time. The model must support JSON output; a model that cannot follow the JSON format leaves claims unconfirmed rather than guessing.

The same call limits apply to every model (`FIBCHECK_MAX_CALLS_PER_RUN`, 60 by default, and `FIBCHECK_MAX_CALLS_TOTAL`, 1,500), and every call is recorded in `.fibcheck/usage-ledger.jsonl` without its prompt. If you know the model's prices, add them in dollars per million tokens, and fibcheck enforces a dollar cap across all runs (1 dollar unless `FIBCHECK_MODEL_MAX_USD` says otherwise):

```sh
FIBCHECK_MODEL_PRICE_INPUT=0.4
FIBCHECK_MODEL_PRICE_OUTPUT=1.6
FIBCHECK_MODEL_MAX_USD=0.5
```

Without prices, only the call cap limits use, and the report says that the dollar cost was not tracked. If the model's reply is not usable JSON, that part of a document gives no claims, or the claim stays unconfirmed, and the report lists it. Unusable output never makes a claim false.

## Check docs changes in GitHub Actions

The [example workflow](examples/readme-check.yml) checks a docs file (the root `README.md` by default, or any Markdown file set with `docs-file`) in same-repository pull requests on public GitHub repositories. It runs on GitHub's free `ubuntu-latest` runner, which has Docker and Chrome. It reads the docs file at the PR head commit, as text, and the target JSON at the trusted base commit. The browser checks exercise the Docker image configured in that base target. [GitHub Actions security guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)

1. Add repository secrets `GEMINI_API_KEY`, `LT_USERNAME` and `LT_ACCESS_KEY` (your TestMu AI username and access key), and repository variables `KANE_PROJECT_ID` and `KANE_FOLDER_ID` (from `kane-cli config show`). The Action installs Kane CLI, signs in with them, and writes the model key to a private `.env` outside the workspace.
2. Add `.github/fibcheck.target.json` to the base branch, using `targets/linkding.json` as a shape example. Set the image and port for the public app you want to check.
3. Copy the example into `.github/workflows/` in the consumer repository and pin the `uses:` line to the approved fibcheck commit. Set `FIBCHECK_PR_COMMENTS` to `true` to enable the separate comment job.

**Frozen checks (recommended).** The model writes a slightly different check each time it reads a sentence, so a pull request check can pass one day and not the next. To avoid that, generate the checks once with `fibcheck freeze <docs.md> --out <claims.json>`, read each one, fill in its `reviewed` field, and commit the file to the base branch. Pass it as `claims-file`: the Action then runs exactly those checks and never writes new ones in CI. If a pull request changes a line that has a frozen check, or a check was edited after review, the comment lists it under "Needs review" and Kane does not run it. Every check for a sentence that names a tab, menu, button, link or dropdown must start with an exact-label assertion (for example "the Settings page content shows a tab labelled 'Admin'"); fibcheck does not run a check without one.

This repository runs the same Action on its own [demo docs page](examples/linkding-demo/README.md) with [this workflow](.github/workflows/docs-check.yml): a pull request that changes the page starts Linkding in Docker, checks the page with Kane, and posts the result.

The comment lists counts, a row per checked line with its result and every Kane run, and the line numbers a person should review: a line Kane failed twice while a control passed, or a line whose behaviour held under different visible wording. It never calls a line false on its own. The job log prints every Kane run's steps and observations, with test passwords and local paths removed. Set `evidence-artifact: 'true'` to upload Kane's step screenshots as a workflow artifact for 7 days; on a public repository any signed-in GitHub user can download it. Otherwise the raw Kane output stays in the runner's temporary directory and is deleted with the runner. On a dedicated self-hosted runner, pass `env-file` (an absolute path to a private `.env` outside the workspace) with Kane CLI already signed in, instead of the key and sign-in inputs. [GitHub comment permissions](https://docs.github.com/en/rest/issues/comments#create-an-issue-comment)

## The attacking agent

A failing check can be made to pass without fixing anything. Before fibcheck suggests a docs fix, its attacker plays a hurried editor and proposes four shortcuts: delete the line, make it vague, hedge it ("usually at the top left"), or swap in a confident wrong detail. Each must be rejected. Deletions, vaguer lines and hedges are rejected by fixed rules: they have fewer checkable details than the proven fix. A wrong detail goes to Kane, and it only counts as rejected when Kane fails it in the exact place it names.

On the four index findings, all 12 delete, vague and hedge attempts were rejected. The 4 wrong-detail attempts stay "can't tell": Kane failed them, but none of those runs tested the wrong sentence in the place it names, so none is counted. Every attempt is recorded in [index/attacks](index/attacks), and the index explains [what we learned](index/README.md#lazy-fixes-we-tried-and-rejected).

The attacker ships with fibcheck as the `attack` command. It works on a finding a person has already confirmed (verdict false or outdated) with a proven fix recorded, against the running app at `--url` (add `--login` if it needs a sign-in). It uses two model calls, one to write the shortcuts and one to read Kane's run, and at most one Kane run, for the wrong-detail attempt. It saves every attempt next to the findings file in `attacks/<finding-id>.json` and records the rejected count on the finding.

## What the evidence means

fibcheck's agent (Gemini by default, or your chosen model) extracts claims from the selected documentation, so use public source material. Kane executes the browser checks and records step screenshots. fibcheck can then question a failure and run a control. A confirmed outdated verdict requires two distinct Kane failures of the documented assertion, a passing control that rules out a test mistake, and historical evidence of the old behavior. Claims with insufficient evidence stay unconfirmed.

The verified Linkding example checks an old instruction to click an Admin tab within Settings. Two independent runs found no in-page tab. A third run used the same account to find the Admin item in the top navigation's Settings dropdown and open Site administration. The control evidence overruled Kane's account diagnosis. After a documentation patch described the dropdown route, a fresh Kane run passed that route.

Linkding's Admin-tab and tag-management claims have hand-reviewed flows. Every other claim goes through the general diagnosis. After each Kane run, the model reads the claim and Kane's result, says whether the run tested the claim as written, and names the likely cause of a failure: a Kane misstep, a wrong check, a setup problem, something Kane cannot do, or a real contradiction. It can reword the check once, except for frozen checks, which run exactly as reviewed with their reviewed control. When two separate Kane failures both read as contradictions, with a written reason the test was not at fault and a passing control, the claim becomes a candidate finding. It stays unconfirmed until a person who has read the evidence decides; fibcheck never calls a claim false on its own. The general diagnosis never reports "outdated", because it does not check the project's history. Each claim uses at most 4 Kane runs. Without `--max-kane-runs`, a check is capped at 4 runs per tested claim. If the model is unavailable or its reply is unusable, the claim stays unconfirmed. Where the model disagrees with Kane's own blame label, the report shows the override and its evidence.

Only public material goes to the model: the documentation text, the claim, and a summary of Kane's result. Test passwords, local and private addresses, the address of the app under test, file paths and Kane session links are removed before sending. Public example addresses such as https://example.com are kept, because checks type them into forms. On Gemini's free tier, Google may use that content to improve its products. If `NEAR_AI_API_KEY` is set, the same public content goes to NEAR AI Cloud (model `google/gemini-2.5-flash-lite`) only when Gemini refuses or is overloaded, with a hard $0.20 spending cap.

Use `report` on saved checks to render evidence without calling any model or Kane again.

## Known limits

- Some code is still long and branchy (the check runner, the Kane output parser and the built-in Linkding flows), `src/` is one flat folder of 29 files with mixed file-name styles, one helper name is reused with different shapes, and the NEAR AI backup's address is written into the source instead of being configurable. Desloppify's subjective design reviews have not been run yet.

## Development checks

```sh
npm test
npm run typecheck
```

The tests run offline with no keys. The suite includes a readiness check on the loopback interface. The live Gemini extraction test runs only when `FIBCHECK_LIVE=1` is set. Code quality is also scanned with Desloppify.
