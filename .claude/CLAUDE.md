# CLAUDE.md
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo holds **Bicep** IaC used by an Azure manager to provision resources for the AI & Data team. Requests arrive as **tickets** (resource type, requested roles, duration, purpose, estimated cost). The manager wants to bypass slow Azure portal work and instead drive everything from `az deployment group create`.

Each ticket flows through four stages: **review → plan → apply → verify**. Do not skip stages.

## Ticket workflow

When the user pastes a ticket, resolve it with the **`resolve-azure-ticket`** skill (`.claude/skills/resolve-azure-ticket/SKILL.md`). The skill owns the full procedure — review, price check, plan, Bicep deploy, verify, destroy-on-expiry — and bootstraps the operator identity/authority from `az login` into `.claude/.azure-user.json` on first use.
