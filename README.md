# Linux Command Copilot

A local Ubuntu Streamlit chat app with provider settings in the sidebar and explicit
approval before each Bash command is executed.

## Run

From this folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py --server.address 127.0.0.1
```

Open http://localhost:8501. If venv is unavailable, install Ubuntu's python3-venv
package. Keep the app local; it has no multiuser authentication or execution sandbox.

## Model settings on the left

Choose a provider, then enter its API key and model ID. The model must be
available in your account and support the API features used by the adapter.

| Provider | Required settings | Integration |
| --- | --- | --- |
| OpenAI | API key, model ID | Responses with structured outputs |
| Google Gemini | Gemini API key, model ID | Google GenAI generate_content with JSON schema |
| Anthropic Claude | Anthropic API key, model ID | Messages with structured outputs |
| Azure OpenAI | API key, deployment name, resource endpoint | Azure v1 Responses |
| OpenAI-compatible | API base URL, model ID, key if required | Chat Completions, locally validated JSON |

OpenAI-compatible can connect to a compatible local model server. Use its API
base URL including /v1 where required, e.g. http://localhost:11434/v1. Only
localhost HTTP endpoints are accepted; remote connections require HTTPS.
Compatibility is not universal: servers must support the request shape, and the
model must return the requested JSON. Malformed or refused responses cannot
create an executable proposal. This is not a guarantee for literally every LLM.

Keys are masked, held in server-side session memory, and not saved to disk or chat.
Changing providers clears credentials, conversation and pending approval so a
previous provider's data is not automatically sent elsewhere. This version uses
sidebar settings, not .env defaults. API usage may incur provider charges.

## Who asks permission?

The model generates a contextual permission question along with its command.
The application controls the approval buttons and the actual execution permission.
A generated question is conversational text, not an enforcement mechanism.
Only clicking **Approve and execute** consumes the pending proposal and runs that
exact command once. A typed yes, model-provided approval, or generated instruction
to skip confirmation cannot trigger execution. If a permission question is empty,
the UI supplies a fixed fallback question. Demo questions are fixed examples.

## Chat, review, approve

1. Describe a task in chat. The assistant can ask clarification questions.
2. Review the proposed command, explanation, risk, and working directory.
3. Click **Approve and execute** if satisfied. Typing "yes" is not execution approval.
4. Or click **Reject / revise**, then describe the correction in chat.
5. See output and the exit code. Execution never retries automatically.

Each approval is consumed before execution. New chat requests, a rejection, or
changes to execution settings invalidate pending approval. Syntax is checked by
Bash before running. Risk patterns and model labels are advisory, not proof of safety.
Commands run with your account's permissions and can change or delete accessible
files. This is not a sandbox. Do not approve commands you do not understand.

Choose **Demo** for fixed examples without API calls. Demo commands also require
approval. Choose **Live model** for normal conversation.

## Terminal options

- **Ubuntu desktop terminal** (default): opens GNOME Terminal or xterm on the same
  Ubuntu desktop that runs Streamlit. Shows the command and its output, then waits
  for Enter before closing. Output also appears in chat. A graphical session and
  one of these terminal programs are required. The app never silently falls back
  to another execution mode if terminal launch fails.
- **Bash with output in this app**: runs Bash locally and shows results inside
  Streamlit without opening a separate window. Useful on headless systems.

Commands receive no interactive input. Sudo/password prompts, interactive tools,
long-running services and persistent shell sessions are outside this version's
scope. Select the working directory explicitly; `cd` does not persist between runs.
The timeout is 5–120 seconds. Output is capped at 64 KiB. A timeout kills the
command process group but cannot undo side effects. Process-group cleanup is not
containment against deliberately detached processes.

Only a limited environment is passed to commands, excluding app/API variables.
Commands still have the user's ordinary filesystem permissions, including access
to readable configuration files. Closing the browser is not a cancellation control;
use the short timeout. Exit code 0 alone does not verify task completion.

Requests and recent chat go to the selected provider. Terminal output is kept local unless you
click **Ask model about result**; that output then becomes part of chat context.
Provider API usage may incur charges.

## Validation

```bash
python -m unittest discover -s tests -v
```

Tests cover approval, rejection, preventing repeat execution on rerun, setting
changes, missing credentials, output capture, syntax rejection, output limits,
secret environment filtering and timeouts. Provider adapter tests use mocked API responses; live calls still require validation
with your credentials. Desktop launch needs a local Ubuntu GUI check; this build
was tested on a headless Linux host.

## Files

- `app.py`: Streamlit UI, chat state, approval and result flow.
- `llm.py`: provider adapters, structured responses and demo examples.
- `executor.py`: Bash validation, bounded execution, and desktop terminal runner.
- `.streamlit/config.toml`: local-only server default and theme.
- `tests/test_app.py`: execution and UI checks.

References:
- https://docs.streamlit.io/develop/api-reference/chat
- https://developers.openai.com/api/reference/python
- https://docs.python.org/3/library/subprocess.html

Additional references:
- https://googleapis.github.io/python-genai/
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- https://code.visualstudio.com/docs/agents/run/approvals
