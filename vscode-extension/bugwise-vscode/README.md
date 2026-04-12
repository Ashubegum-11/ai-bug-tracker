# BugWise VS Code Extension

Report bugs from VS Code directly to your deployed BugWise app.

## Features

- Submit a bug report from the command palette
- Include the active file, workspace, language, and selected text
- Check recent bugs created through the extension
- Open your live BugWise dashboard quickly

## Required server setup

Your deployed BugWise app must define these environment variables:

```env
BUGWISE_EXTENSION_API_KEY=choose-a-long-random-secret
BUGWISE_EXTENSION_USER_ID=extension-user
BUGWISE_EXTENSION_REPORTER_NAME=VS Code Extension
BUGWISE_EXTENSION_REPORTER_EMAIL=extension@bugwise.local
```

Only `BUGWISE_EXTENSION_API_KEY` is required. The rest are optional fallbacks.

## Extension setup

1. Open this folder in VS Code: `vscode-extension/bugwise-vscode`
2. Run `npm install`
3. Press `F5` to launch an Extension Development Host
4. Run `BugWise: Configure Connection` from the command palette
5. Enter:
   - your deployed app URL
   - the same `BUGWISE_EXTENSION_API_KEY` configured on the server

## Commands

- `BugWise: Configure Connection`
- `BugWise: Report Bug`
- `BugWise: Show Recent Bugs`
- `BugWise: Open Dashboard`

## Packaging

You can package and publish it like a normal VS Code extension:

```bash
npm install -g @vscode/vsce
vsce package
```
