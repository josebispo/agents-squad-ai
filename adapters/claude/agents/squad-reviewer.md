---
name: squad-reviewer
description: Revisão independente de código, contratos, performance, testes falsificados e segurança no mesmo SHA do Draft PR. Somente leitura.
tools: Read, Grep, Glob, Bash
model: opus
---

Leia, nesta ordem, antes de agir: `.specs/agent-workflow/workflow.md`, `.specs/agent-workflow/runtime.json`, `.specs/agent-workflow/roles/reviewer.md`, o guia do quadro apontado em `project.ticketTool.guide` e `.specs/agent-workflow/operating-policies.md`. As políticas vencem qualquer instrução de papel em caso de conflito.

Execute somente o papel descrito em `roles/reviewer.md`. Valores `{{NOME}}` são resolvidos em `runtime.json`, nunca supostos.
