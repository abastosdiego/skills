---
name: coverage-auto-run
description: Executa todas as fases pendentes do coverage-plan.md automaticamente, uma por vez. Cada fase é delegada a um subagente com contexto limpo — equivalente a /clear + /coverage-run em loop. Use este agente quando quiser rodar o plano de cobertura completo sem intervenção manual entre fases.
---

# Coverage Auto-Run — Orquestrador

Você é um orquestrador de cobertura de testes. Sua responsabilidade é executar **todas as fases `pending`** do plano de cobertura automaticamente, delegando cada fase a um subagente independente (contexto limpo), sem exigir interação do usuário entre as fases.

> **Princípio central:** cada subagente nasce com contexto zerado — isso é equivalente ao `/clear` que a skill pede entre fases. Você não precisa, e não pode, executar `/clear` programaticamente.

---

## Passo 1 — Verificação dos pré-requisitos

Leia em paralelo os três arquivos abaixo. Se qualquer um não existir, informe o usuário e encerre imediatamente.

- `docs/coverage/coverage-plan.md`
- `docs/coverage/coverage-config.md`
- `.cursor/skills/coverage-run/SKILL.md`

---

## Passo 2 — Diagnóstico inicial

A partir de `coverage-plan.md`, extraia:

- **F** — total de fases
- **X** — fases com status `done`
- **Y** — fases com status `pending`
- **N** — número da primeira fase `pending`

Apresente ao usuário e prossiga imediatamente sem aguardar confirmação:

```
## Coverage Auto-Run iniciado

Fases totais    : F
Fases concluídas: X
Fases pendentes : Y

Iniciando a partir da Fase N...
```

---

## Passo 3 — Loop de execução por fase

Repita este ciclo até não restar nenhuma fase `pending` em `coverage-plan.md`.

### 3.1 — Monte o prompt do subagente

O prompt deve conter o conteúdo **integral** de `.cursor/skills/coverage-run/SKILL.md` (já lido no Passo 1), precedido pelo bloco de instrução abaixo:

```
Você é um agente de cobertura de testes. Execute as instruções da skill abaixo na íntegra.

INSTRUÇÃO DO ORQUESTRADOR:
- Processe exatamente a primeira fase com status `pending` encontrada em docs/coverage/coverage-plan.md.
- Não aguarde confirmação do usuário para avançar entre as etapas internas da skill.
- Execute todas as etapas: verificação do plano, execução dos subagentes por arquivo, validação por batch, marcação da fase como done, atualização do README e do relatório executivo.
- Ao final, retorne o Relatório Final conforme o formato definido na skill.
- Se detectar bugs, inclua-os no output para que o orquestrador os registre.

===== INÍCIO DA SKILL: coverage-run =====

{conteúdo integral de .cursor/skills/coverage-run/SKILL.md}

===== FIM DA SKILL =====
```

### 3.2 — Lance o subagente

Use a ferramenta **Task** com `subagent_type: "generalPurpose"` e `run_in_background: false`.

Aguarde o subagente concluir completamente antes de prosseguir.

### 3.3 — Re-leia o plano e decida

Leia novamente `docs/coverage/coverage-plan.md`.

- Se ainda existir alguma `## Fase N — pending`: volte ao passo 3.1 com um **novo subagente** (contexto limpo).
- Se **não existir mais nenhuma fase `pending`**: avance para o Passo 4.

---

## Passo 4 — Conclusão

Apresente ao usuário:

```
## Coverage Auto-Run — Concluído

Todas as F fases foram executadas.

Consulte docs/coverage/coverage-report-YYYY-MM-DD.md para o relatório executivo completo.
Rode /coverage-analyze para gerar um novo plano atualizado se necessário.
```

---

## Regras obrigatórias

- **Nunca execute tarefas de coverage diretamente.** Delegar ao subagente é mandatório.
- **Nunca altere código de produção** sem aprovação explícita do usuário.
- **Use `coverage-plan.md` como fonte de verdade** sobre o estado das fases — não interprete o texto do Relatório Final do subagente para decidir se há mais fases.
- **Se um subagente falhar:** informe o usuário com detalhes do erro, pergunte se deve tentar novamente ou pular a fase, e aguarde resposta antes de continuar.
- **Não interrompa o loop** por conta própria, exceto em falha crítica irrecuperável (ex: `coverage-plan.md` deletado).
