# fibcheck

**A lie detector for READMEs and docs.** fibcheck reads a web app's documentation, picks out the claims a browser can test ("click the Admin tab", "the planner shows the next 6 days"), and has [Kane CLI](https://www.npmjs.com/package/@testmuai/kane-cli) check each one in a real browser against the running app. Every result comes with Kane's step screenshots.

It is careful on purpose: a line is only called wrong after Kane has failed it in two separate runs, a control run on the same page has passed, and a person has read the screenshots.

**[Watch the 3-minute demo](https://youtu.be/B0KyQp1jjSk)** · `npx fibcheck` · built for the Kane CLI Hackathon, with Claude Code

## What it found

- **8 popular self-hosted apps, 17 README claims: none were false.** READMEs held up well. ([the index](index/README.md))
- **4 out-of-date steps in their docs pages and wikis**: Linkding (2), Mealie (1) and Uptime Kuma (1), each failed twice by Kane with a passing control. For three of them, Kane also passed the corrected wording.
- **One fix merged:** Mealie's maintainers merged our docs fix ([mealie-recipes/mealie#9212](https://github.com/mealie-recipes/mealie/pull/9212)). A Linkding docs PR is open, and a note is on the Uptime Kuma issue about the same menu.
- **Some checks stay "can't tell", and we say so.** 5 docs claims and 1 README claim were left unconfirmed when the evidence wasn't clear enough, rather than guessed. Every claim, held or not, is listed in [the index](index/README.md) with its screenshot.

<img src="index/cards/mealie-faq-disable-ingredient-amounts.gif" alt="Animated share card for the Mealie FAQ finding: the docs meter swings to 3 of 5 Mealie lines held up, stamped OUTDATED, with the quoted FAQ line, Kane's screenshot, failed in 2 separate runs, control passed, fix merged by the maintainers" width="640">

## How it works

1. **Read and rank.** fibcheck's agent reads the docs and ranks the testable claims, most specific first: named menus, tabs, buttons, settings and step-by-step instructions are what go stale.
2. **Write a check.** Each claim becomes browser steps with explicit assertions. A claim that names a tab, menu, button or link must first assert that exact label, in the place the docs say it is.
3. **Run Kane.** Kane CLI runs the check in a real browser. **Kane alone decides pass or fail.**
4. **Question the result.** The agent reads Kane's steps and asks why. Did Kane miss a step? Was the check wrong? Did a pass reach the result by another route? Only two separate failures plus a passing control make a candidate finding.
5. **A person decides.** Nothing is called false or outdated until someone has read the screenshots.
6. **Attack the fix.** Before a docs fix is suggested, an attacking agent tries lazy shortcuts (delete the line, make it vague, hedge it) and each must be rejected. Across the four findings, all 12 were.

The agent runs on Google Gemini by default, or on any OpenAI-compatible model you choose.

## See it

| | |
|---|---|
| <img src="docs/images/pr-comment.png" alt="fibcheck's pull request comment: line 5 unconfirmed, Kane failed it twice and the control passed, listed for review" width="420"> | <img src="docs/images/kane-settings-no-admin-tab.jpg" alt="Kane screenshot of Linkding's Settings page with no Admin tab" width="420"> |
| The comment on a [demo pull request](https://github.com/Ololadestephen/fibcheck/pull/1) that put back Linkding's old "Admin tab" step (rendered from the comment's text) | Kane's screenshot from that run: the Settings page, with no Admin tab |

## Try it

You need Node.js 22 or newer and a [TestMu AI](https://www.testmuai.com/) account for Kane CLI.

**With no keys at all** (about a minute): clone this repository and rebuild a real report from saved evidence. Nothing calls Kane or a model. Run the second command from the folder that contains the clone, not inside it (inside the clone, npx finds the repository's own unbuilt package).

```sh
git clone https://github.com/Ololadestephen/fibcheck
npx fibcheck report fibcheck/examples/sample-check/check.json
```

Open `fibcheck/examples/sample-check/report.html`: the Linkding check that found the outdated Admin tab step, with both failing Kane runs, the passing control and 55 step screenshots.

**A live check** (needs Docker running and a model key): put `GEMINI_API_KEY=...` in a `.env` file in the folder you run from (a free-tier [Gemini key](https://aistudio.google.com/apikey) works), then:

```sh
npm install -g @testmuai/kane-cli
kane-cli login --oauth
npx fibcheck check sissbruecker/linkding --max-claims 1
npx fibcheck report runs/<run-id>/check.json
```

The check starts Linkding in Docker, tests the top-ranked claim and saves `check.json`; `report` turns it into an HTML report with every screenshot. A run like this uses 1 to 4 Kane runs, about 30 to 50 Kane credits each.

**For judges:** the submission form includes a judges-only Gemini key (never in this repository); put it in `.env` as above. Kane CLI still needs your own TestMu AI sign-in.

## Use it on your own app

1. **Describe the app** in a target file: where the docs are, and either a Docker image to start or nothing (then pass `--url` for an app that is already running). [targets/linkding.json](targets/linkding.json) is a working example.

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

   `{{secret:app_pass}}` generates a fresh password for each run and passes it to Kane as a secret. For an app at `--url`, write your sign-in with `--login "Sign in as {{user}} with password {{pass}}."` and put `FIBCHECK_LOGIN_USER` and `FIBCHECK_LOGIN_PASS` in `.env`.

2. **Check it:** `npx fibcheck check my-app.json --max-claims 5`, then `npx fibcheck report runs/<run-id>/check.json`.
3. **Read the candidates** in the report and decide. fibcheck never calls a line false on its own.
4. **Record a finding you agree with**, with the corrected sentence that passed Kane: `npx fibcheck confirm runs/<run-id>/check.json <claim-id> --verdict outdated --fix "<corrected sentence>" --findings findings.json`.
5. **Attack the fix** before you send it: `npx fibcheck attack <finding-id> --url <app address> --findings findings.json`.
6. **Keep it checked on every pull request** with the [GitHub Action](#github-action).

## Commands

| Command | What it does |
|---|---|
| `check <target.json \| repository>` | Reads the docs, ranks the claims and tests the top ones with Kane. Options: `--max-claims` (default 5), `--max-kane-runs`, `--only <claim-id>`, `--url`, `--login` |
| `report <check.json>` | Writes `report.html` and `badge.svg` from a saved check, with no Kane or model calls |
| `confirm <check.json> <claim-id> --verdict false\|outdated` | Records a reviewed candidate as a finding, with copies of Kane's screenshots. Refuses anything without two failed runs and a passing control |
| `attack <finding-id> --url <address>` | Tries lazy fixes for a finding against the running app; each must be rejected |
| `freeze <docs.md> --out <claims.json>` | Writes a docs file's checks once, for a person to review and commit |
| `card <finding-id \| --all> [--animate] [--no-link]` | Draws a share card from a finding's verdict and Kane screenshot; `--animate` also writes a GIF (needs ffmpeg) |

Run them as `npx fibcheck <command>`, or install with `npm install -g fibcheck`.

## GitHub Action

fibcheck can check a docs page on every pull request that changes it, on GitHub's free runner, and post the result as a comment. [This repository does it on a demo page](https://github.com/Ololadestephen/fibcheck/pull/1).

1. Add repository secrets `GEMINI_API_KEY`, `LT_USERNAME` and `LT_ACCESS_KEY` (your TestMu AI username and access key), and repository variables `KANE_PROJECT_ID` and `KANE_FOLDER_ID` (from `kane-cli config show`).
2. Add a target file to your base branch, such as `.github/fibcheck.target.json`, with the Docker image and port of your app.
3. Copy [the example workflow](examples/readme-check.yml) into `.github/workflows/`.
4. **Recommended:** freeze the checks. A model writes a slightly different check each time, so run `npx fibcheck freeze <docs.md> --out <claims.json>`, read each check, fill in its `reviewed` field and commit the file. Pass it as `claims-file`: the Action then runs exactly those reviewed checks. If a pull request changes a line with a frozen check, the comment lists it under "Needs review" instead of running a new one.

The comment shows a row per checked line and the lines a person should review; it never calls a line false. The job log prints every Kane step. Set `evidence-artifact: 'true'` to keep Kane's screenshots for 7 days (anyone signed in to GitHub can download them on a public repository).

<details>
<summary>More Action details</summary>

- The workflow runs on `pull_request_target`, only for pull requests from branches in the same public repository. It reads the docs file from the pull request as text, and the target and claims files from the trusted base branch. ([GitHub's guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target))
- `docs-file` picks the Markdown file to check (the root `README.md` by default). Set the repository variable `FIBCHECK_PR_COMMENTS` to `true` to turn on the comment job.
- On a dedicated self-hosted runner, pass `env-file` (an absolute path to a private `.env` outside the workspace) with Kane CLI already signed in, instead of the key and sign-in inputs.

</details>

## Models, privacy and cost

**Models.** Gemini's free tier is the default. To use any OpenAI-compatible model instead, set three values in `.env`:

```sh
FIBCHECK_MODEL_BASE_URL=https://api.openai.com/v1   # or NEAR AI, OpenRouter, a local Ollama...
FIBCHECK_MODEL_API_KEY=sk-...
FIBCHECK_MODEL=gpt-4.1-mini
```

<details>
<summary>More model examples and spending limits</summary>

```sh
# NEAR AI Cloud
FIBCHECK_MODEL_BASE_URL=https://cloud-api.near.ai/v1
FIBCHECK_MODEL_API_KEY=...
FIBCHECK_MODEL=google/gemini-2.5-flash-lite

# OpenRouter
FIBCHECK_MODEL_BASE_URL=https://openrouter.ai/api/v1
FIBCHECK_MODEL_API_KEY=sk-or-...
FIBCHECK_MODEL=meta-llama/llama-3.3-70b-instruct

# A local Ollama model (no key needed)
FIBCHECK_MODEL_BASE_URL=http://localhost:11434/v1
FIBCHECK_MODEL=qwen3:8b
```

The model must support JSON output. Every model has call limits (`FIBCHECK_MAX_CALLS_PER_RUN`, 60 by default, and `FIBCHECK_MAX_CALLS_TOTAL`, 1,500), and each call is logged in `.fibcheck/usage-ledger.jsonl` without its prompt. If you add the model's prices in dollars per million tokens (`FIBCHECK_MODEL_PRICE_INPUT`, `FIBCHECK_MODEL_PRICE_OUTPUT`), fibcheck also enforces a dollar cap (`FIBCHECK_MODEL_MAX_USD`, 1 dollar by default). If `NEAR_AI_API_KEY` is set, NEAR AI Cloud is used only when Gemini refuses or is overloaded, with a hard $0.20 cap.

</details>

**Privacy.** Only public material goes to the model: the documentation text, the claim, and a summary of Kane's result. Test passwords, local addresses, the app's own address, file paths and Kane session links are removed first. Login values go to Kane as secret variables and never to the model. On Gemini's free tier, Google may use what it receives to improve its products.

**Cost.** Each Kane run costs Kane credits (about 30 to 50 in our runs). A claim uses at most 4 runs: the first, one rewording, a repeat and a control. Cap a whole check with `--max-kane-runs`; a claim the budget can't finish stays unconfirmed.

## Limits

- **A careful "can't tell" is common.** A claim stays unconfirmed when Kane makes its own mistake, the model can't read the run, or the budget runs out. That is by design, but it means fibcheck finds fewer problems than it checks.
- **Kane can't see everything.** It can't watch new browser tabs or windows, and its typing can bypass editors that convert Markdown as you type, so claims like those are left unconfirmed.
- **Browser agents can pass a check by another route.** fibcheck reads every pass for this, but in our pull-request demo Kane still passed an outdated step through a dropdown menu until frozen, exact-label checks were added.
- **"Outdated" needs history.** fibcheck's automatic loop never says "outdated" on its own; that takes a person finding when the app changed.
- **Only Linkding has a bundled target.** Any other app needs a target file, and Docker or an app already running at `--url`.
- **The attacker's wrong-detail tries are often inconclusive.** On our four findings, all 4 stayed "can't tell", so none is counted as rejected.
- **Code quality.** Some functions are still long (the check runner, the Kane output parser, the built-in Linkding flows), `src/` is one flat folder, and the NEAR AI backup's address is fixed in the source.

## Development

```sh
npm ci
npm test
npm run typecheck
```

The tests run offline with no keys; the live Gemini test runs only with `FIBCHECK_LIVE=1`. Code quality is scanned with Desloppify. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

MIT licensed.
