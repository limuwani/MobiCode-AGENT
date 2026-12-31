# mobiCode architecture overview

This document summarizes the architecture described in the mobiCode project documentation.

## Main components

- **Android activity:** setup interface, GeckoView-based editor surface, touch shortcuts, and Android file-picker integration.
- **Workspace service:** resumable environment setup, progress reporting, editor lifecycle, and local sign-in coordination.
- **PRoot / Ubuntu:** the app's private Linux userspace, shell, compilers, Git, and Linux-side extension host.
- **code-server:** browser-based workbench, terminal PTYs, and extension installation.
- **mobiCode agent:** provider requests, project file tools, and review flow for edits and commands.

## Environment setup

The APK includes a PRoot launcher. On first setup, mobiCode downloads an Ubuntu Base image and a code-server archive from upstream sources and checks pinned SHA-256 hashes. Ubuntu package management verifies signed metadata.

## Network and session boundary

The editor binds to Android loopback using a randomly selected port. A new password is created for each session, and the GeckoView renderer handles the authenticated local session.

## Agent and secrets

The agent's file tools are limited to the open project and reject common credential paths. Reviewed shell commands run with the workspace's permissions. Provider keys use editor secret storage and are scoped to the configured endpoint.

## Important integration limitation

A separate desktop agent such as Codex, Claude Code, or Cursor does not automatically gain access to mobiCode's private Android workspace. A direct integration would require a separately implemented and security-reviewed bridge or API. Until such a bridge exists, use an explicit export, shared folder, or Git repository workflow.
