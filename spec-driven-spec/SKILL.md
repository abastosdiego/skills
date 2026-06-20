---
name: spec-driven-spec
description: Use quando o usuario quiser iniciar spec driven development criando uma especificacao funcional do que uma feature deve ter, em docs/[nome-tarefa]/spec.md, antes de discutir detalhes de implementacao.
---

# Spec Driven Spec

Use esta skill quando a tarefa for montar uma especificacao funcional. O objetivo e documentar **o que** a funcionalidade precisa fazer, nao **como** o codigo sera alterado.

## Resultado esperado

- Sugerir um nome curto de pasta em kebab-case para a tarefa.
- Criar ou atualizar `docs/[nome-tarefa]/spec.md`.
- Manter a spec focada em comportamento, regras, contratos esperados, criterios de aceite e limites de escopo.
- Nao criar plano de implementacao detalhado nesta etapa.

## Fluxo

1. Entenda o pedido do usuario e identifique a funcionalidade ou problema.
2. Se o nome da tarefa nao foi informado, proponha um nome de pasta em kebab-case baseado no objetivo principal, por exemplo `docs/retry-dead-letter`.
3. Verifique se `docs/[nome-tarefa]/` ja existe.
4. Leia documentacao e codigo somente o suficiente para ancorar a spec no comportamento atual, evitando detalhar alteracoes linha a linha.
5. Crie `spec.md` com uma especificacao clara e revisavel.
6. Se houver duvidas que mudam o comportamento da feature, registre-as em uma secao `Perguntas em aberto`; pergunte ao usuario antes de inventar regra de negocio critica.

## Limites

- A spec nao deve prometer arquivos, classes, migrations ou comandos especificos a alterar.
- Evite pseudo-codigo, snippets PHP, nomes de metodos novos e passos de refatoracao.
- Pode citar entidades, endpoints, commands ou fluxos existentes quando isso ajuda a delimitar o comportamento esperado.
- Separe explicitamente o que esta fora do escopo.
- Preserve os padroes arquiteturais do projeto descritos em `AGENTS.md`, mas sem transformar a spec em plano tecnico.

## Estrutura recomendada para `spec.md`

```markdown
# [Titulo da funcionalidade]

## Objetivo

Descreva o resultado esperado para o usuario ou para o sistema.

## Contexto

Explique o fluxo atual, a dor ou a necessidade que motivou a mudanca.

## Escopo

Liste o que a funcionalidade deve cobrir.

## Fora do escopo

Liste o que nao sera tratado nesta entrega.

## Requisitos funcionais

- [RF-001] ...
- [RF-002] ...

## Regras de negocio

- [RN-001] ...
- [RN-002] ...

## Fluxos esperados

Descreva os fluxos principais e alternativos em linguagem de produto/sistema.

## Contratos observaveis

Descreva entradas, saidas, endpoints, commands, status, mensagens ou eventos esperados quando forem parte do comportamento publico.

## Dados, seguranca e logs

Descreva restricoes de dados sensiveis, auditoria, logs e privacidade quando aplicavel.

## Criterios de aceite

- [CA-001] Dado..., quando..., entao...
- [CA-002] ...

## Perguntas em aberto

- ...
```

## Checklist antes de finalizar

- A pasta escolhida em `docs/` representa bem a tarefa.
- `spec.md` descreve comportamento verificavel.
- Implementacao detalhada ficou fora da spec.
- Criterios de aceite cobrem sucesso, erro esperado e limites importantes.
- Perguntas em aberto nao foram mascaradas como decisoes.
