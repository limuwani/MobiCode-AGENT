# mobiCode workspace guide

## First-time setup

1. Install mobiCode from its official GitHub releases page: https://github.com/limuwani/mobiCode/releases
2. Open the app and choose **Download and set up**.
3. Use a reliable Wi-Fi connection and allow roughly 2 GB of free storage for setup.
4. Once setup completes, open the editor and create or open a project.

Setup details can change between releases; follow the current in-app instructions if they differ from this guide.

## Projects

The Ubuntu workspace stores projects under:

```text
~/Projects
```

Use **File → Open Folder** in the editor to open a project folder.

The workspace is app-private. Before uninstalling or clearing app data, export important work or push it to Git. Do not assume Android's ordinary Downloads folder contains the workspace project.

## Running code

- For the bundled C++ example, use the app's **Run task** workflow.
- For Python, Java, or web preview tasks, use the task runner available from the terminal/editor.
- For an existing project, inspect its README and build files first and follow the documented commands.

Do not assume every project has the same build command or that all dependencies are installed.

## Git

Use the terminal's Git tooling or the editor's source-control interface. Before making changes, check status. Before committing, inspect the diff and ensure no secrets or generated build artifacts are included.

A safe general sequence is:

```bash
git status
git diff
```

Only commit or push when the user has asked for it or clearly approved it.

## AI provider configuration

1. Open **Agent → Provider** in mobiCode.
2. Enter a compatible chat-completions base URL and model ID.
3. Add an API key if the provider requires one.
4. Choose a model that supports tool calls.

The exact provider fields may vary by release. Check the provider's documentation for its endpoint format and model capabilities.

Project files and output included in an agent request may be sent to the configured provider. Review its privacy terms and pricing; remote usage may incur charges.

## Troubleshooting

- **Setup stalls or fails:** check connectivity, free storage, and the error shown in the app. Retry only after understanding whether the download or extraction failed.
- **Editor does not open:** restart the workspace and capture the non-secret error details.
- **A command is missing:** check whether the required package/toolchain is installed in the Ubuntu workspace.
- **Project seems missing:** verify the project path under `~/Projects` and whether it was exported or committed before app data was cleared.
- **AI agent fails:** verify provider URL, model ID, API-key validity, tool-call support, and provider availability. Never paste the key into chat or logs.

For support, provide the app version and exact non-secret error text.
