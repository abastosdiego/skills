---
name: spec-driven-plan
description: Use quando o usuario quiser criar o plano de implementacao de uma spec driven development, definindo como fazer em detalhes, quais arquivos/camadas alterar, validacoes, riscos e fases quando a mudanca for grande.
---

# Spec Driven Plan

Use esta skill depois que houver uma spec, normalmente em `docs/[nome-tarefa]/spec.md`, ou quando o usuario pedir um plano detalhado de implementacao. O objetivo e documentar **como** implementar a funcionalidade com base no codigo real.

## Resultado esperado

- Ler a spec indicada ou localizar a spec mais provavel em `docs/[nome-tarefa]/spec.md`.
- Criar ou atualizar `docs/[nome-tarefa]/plan.md`.
- Detalhar arquivos, classes, metodos, contratos, migrations, configuracoes, logs e testes provaveis.
- Sugerir fases de implementacao quando o escopo for grande, atravessar muitas camadas ou tocar muitos arquivos.

## Fluxo

1. Obtenha a spec:
   - Se o usuario informou o caminho, leia esse arquivo.
   - Se o usuario informou apenas a tarefa, procure `docs/[nome-tarefa]/spec.md`.
   - Se nao houver spec, peça a spec ou recomende rodar primeiro a skill `spec-driven-spec`.
2. Leia `AGENTS.md` do repositorio atual e siga as instrucoes arquiteturais, operacionais e de validacao definidas ali.
3. Inspecione o codigo real antes de escrever o plano. Use os caminhos, documentacoes e padroes indicados pelo `AGENTS.md` conforme o fluxo afetado.
4. Converta cada requisito da spec em tarefas tecnicas rastreaveis.
5. Aponte lacunas, decisoes pendentes ou riscos quando a spec nao for suficiente.
6. Crie ou atualize `plan.md`.

## Quando sugerir fases

Sugira separar em fases quando qualquer um destes sinais aparecer:

- Mais de uma fronteira importante sera alterada, como API, banco, worker e integracao externa.
- A mudanca tocar muitos arquivos ou varias camadas (`Controller`, `UseCase`, `Service`, `Repository`, `Entity`, `Command`).
- Houver migration ou alteracao de contrato publico junto com mudanca de processamento assincrono.
- A feature tiver risco operacional alto, como retry, dead-letter, criptografia, credenciais, arquivos, sincronizacao entre sistemas ou logs sensiveis.
- A implementacao puder ser entregue com valor incremental e validada por partes.

Quando sugerir fases, descreva cada fase com objetivo, arquivos afetados, criterios de conclusao e validacoes. Se a divisao alterar escopo ou prioridade, confirme com o usuario antes de detalhar alem do necessario.

## Estrutura recomendada para `plan.md`

```markdown
# Plano de implementacao - [titulo]

## Base da especificacao

- Spec: `docs/[nome-tarefa]/spec.md`
- Objetivo resumido:
- Requisitos cobertos:

## Leitura do codigo atual

Liste os arquivos e fluxos verificados, com o comportamento atual relevante.

## Estrategia

Explique a abordagem tecnica escolhida e por que ela se encaixa nos padroes do projeto.

## Fases de implementacao

Use esta secao quando a mudanca for grande. Para mudancas pequenas, substitua por "Etapas de implementacao".

### Fase 1 - ...

- Objetivo:
- Arquivos afetados:
- Mudancas:
- Criterios de conclusao:
- Validacoes:

## Etapas detalhadas

1. ...
2. ...
3. ...

## Arquivos previstos

| Arquivo | Alteracao prevista | Observacoes |
| --- | --- | --- |
| `caminho/do/arquivo` | ... | ... |

## Contratos e compatibilidade

Descreva endpoints, commands, payloads, status, eventos, configuracoes e compatibilidade retroativa.

## Banco de dados e migrations

Indique entidades, colunas, indices, enums, migrations e impactos em dados existentes.

## Logs, seguranca e dados sensiveis

Defina o que sera logado, o que e proibido logar e quais documentos de logging se aplicam.

## Testes e validacoes

Liste testes automatizados, comandos de validacao e cenarios manuais relevantes.

## Riscos e decisoes pendentes

Liste riscos, alternativas rejeitadas e perguntas que precisam de decisao do usuario.
```

## Checklist antes de finalizar

- O plano esta vinculado a uma spec e cobre seus requisitos.
- O plano foi baseado no codigo real, nao em suposicoes.
- Cada arquivo citado tem uma mudanca concreta prevista.
- As instrucoes do `AGENTS.md` foram consideradas.
- Mudancas grandes foram divididas em fases ou tiveram essa divisao recomendada.
- Logs, dados sensiveis, migrations e validacoes foram tratados quando aplicavel.
