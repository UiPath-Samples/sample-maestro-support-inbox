<!-- AGENTS.md and CLAUDE.md are kept identical: Claude Code reads CLAUDE.md, other coding
agents read AGENTS.md. In testing, an @AGENTS.md import in CLAUDE.md didn't load when the
agent started in a subfolder, so CLAUDE.md carries the full text. Edit both together. -->

# Notes for coding agents

This repo is a tutorial. People paste the prompts in `prompts/` into a coding agent and build
the workflow themselves, starting from the empty `start-here/` folder.

## When you're building from a prompt

If you were started in `start-here/` or in a step folder under `SupportInbox/`, or asked to
build what one of the prompts describes:

- Work only in the folder you were started in. That folder is the workflow the prompt
  builds or changes, even if another step in `SupportInbox/` already holds this prompt's
  result. Don't ask where the work should go. Build from the prompt you were given, the
  UiPath skills and the user's own tenant and accounts.
- Don't read or copy from the other steps in `SupportInbox/`, from `fixtures/` or from the
  other prompts in `prompts/`,
  unless the prompt you were given names them (the evals prompt uses `fixtures/tickets`
  as its test cases). `SupportInbox/` holds the finished builds and `fixtures/` holds the answers
  the evals score against, so using them otherwise skips the exercise and makes the evals
  meaningless. `company-data/` is the company's own data, and fine to read when a prompt
  points you there.
- Test against the emails already in the user's inbox. Seeding the inbox is the user's step,
  not part of the build.
- Don't hardcode user or account IDs, such as a Jira reporter. The Jira connector marks
  Reporter as required, and an empty value fails with "Reporter is required", so read the
  connection's own account at run time (Jira's current user, the `myself` object) and pass its
  account ID as the reporter.
- Before you finish, run `uip solution resources refresh` and check that every connection
  the flow uses is listed in the solution. Debug runs work without them, but deploying and
  importing the solution don't.

When you're maintaining the repo itself (fixtures, prompts, docs), these limits don't apply.
Running a prompt is never maintenance: a maintainer copies a step first, following
[MAINTAINING.md](MAINTAINING.md), and runs the prompt in the copy under the rules above.

## Notes for building flows

These apply to every flow in this repo, whichever folder you're working in. Follow all of
them. Some reflect how the current Flow tooling behaves and may change in later versions.

These notes and the eval notes below were tested with `uip` 1.208.0 and
`@uipath/maestro-builder-sdk` 6.141.14. On a later version, apply them anyway, and tell the user
if one of them no longer matches what the tooling does.

- Loop over the bare path `$vars.getEmail.output.Attachments`, behind a decision on
  `$vars.getEmail.output.HasAttachments`. An email with no attachments has no list to loop
  over, and a loop over a missing list faults.
- The attachment download step fails now and then with a 502 even when it's set up correctly,
  and connector steps have no retry setting in the SDK. If a run faults there, run it again on
  the same email before changing the flow.

- Pass inline agents text, apart from the attachments for the Analyze Files tool. A number or
  an object in an agent's inputs makes the agent fail at startup with "Input validation
  failed". Turn them into strings in a script step before the agent.

- An inline agent that reads attachments with the Analyze Files tool needs them in its prompt,
  not only in its inputs. The model passes each attachment's ID to the tool; if the IDs aren't
  in front of it, it makes one up and the run faults with "Invalid attachment id" (or the
  agent reports the files as unreadable). Put the attachment objects (ID, FullName, MimeType,
  as the download step returns them) in the agent's user prompt, and check that the prompt in
  the compiled `agent.json` refers to the input by its actual name.

- On Windows, run `uip` from Git Bash, not Windows PowerShell. PowerShell 5.1 strips the
  quotes from JSON arguments, so commands that take JSON (eval test cases, debug inputs) fail
  or receive mangled values.

## Notes for building evals

These apply when you build evals for a flow in this repo. Without them the eval sets look
fine, but the runs fail or every step reads an empty output.

- Run the sets yourself once they're ready:
  `uip maestro flow eval runs start --set <name> --path <project folder> --wait`. Read the
  results with `uip maestro flow eval runs results <run ID> --set <name> --path <project folder>
  --verbose`; `eval runs list --set <name> --path <project folder>` gives the run IDs.
- The solution must be in Studio Web before `eval runs start`, or the run refuses with "was
  not found in Studio Web". A `flow debug` run puts it there. If the flow was never debugged,
  ask the user before running `uip solution upload`.
- Wrap every connector simulation's mock value in `response`, for example
  `--mock-value '{"response": {"key": "SUP-EVAL"}}'`. A connector step reads its output from
  the response, so an unwrapped mock leaves the step's output empty and the next step that
  reads it fails.
- Give each test case its expected output with `--expected`, using all of the workflow's
  outputs (`category`, `replyText` and `refundRequested`). Each evaluator reads its own key
  from it. Use `--criteria` only for an evaluator that scores something the workflow
  doesn't output.
- Never leave an expected value empty. An empty string counts as missing, and the run won't
  start. For a spam email, write out that no reply is expected.
- Pass evaluators to `eval sets create --evaluators` by the ID `eval evaluators create`
  returns, not by name. A name is saved as is and doesn't match the evaluator.
- Keep any helper scripts you write outside the repo, in a temporary folder. Scripts left in
  the repo show up as untracked files in the user's clone.
- Run results give each test case's scores and the judges' reasons, but not the workflow's
  actual outputs. Read those from the run's instances: `uip maestro flow instances list`
  gives each instance's ID and folder key, and `uip maestro flow instances variables <ID>
  --folder-key <key>` its outputs. `instances global-variables` returns 404 for eval runs.
