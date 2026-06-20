# Skills

Repositório de skills customizadas.

Cada pasta contém um `SKILL.md` que encapsula instruções especializadas invocadas via chat.

---

## Skills disponíveis

### coverage-analyze
Analisa a cobertura de testes do projeto e gera `docs/coverage/coverage-plan.md` com os arquivos agrupados em fases de execução. Suporta os modos `completo`, `prioridade` e `outro`. Deve ser executado antes do `coverage-run`.

### coverage-run
Executa a próxima fase pendente do plano gerado pelo `coverage-analyze`. Lê arquivos, cria ou melhora testes por batch, marca a fase como concluída e atualiza o relatório executivo diário em `docs/coverage/`.

### coverage-auto-run
Executa todas as fases pendentes do `coverage-plan.md` automaticamente, uma por vez, delegando cada fase a um subagente com contexto limpo. Equivalente a rodar `/coverage-run` em loop sem intervenção manual.

### create-commit-msg
Gera uma mensagem de commit no formato Conventional Commits em inglês a partir de uma frase em português descrevendo o que foi feito.

**Uso:** `/create-commit-msg <frase em português>`

### spec-driven-spec
Cria uma especificação funcional (`docs/[nome-tarefa]/spec.md`) descrevendo o que uma feature deve fazer, antes de discutir detalhes de implementação.

### spec-driven-plan
Cria o plano de implementação de uma spec driven development, definindo quais arquivos e camadas alterar, validações, riscos e fases quando a mudança for grande.

### tlc-spec-driven
Planejamento e implementação de projetos com 4 fases adaptativas — Specify, Design, Tasks, Execute. Auto-dimensiona a profundidade pela complexidade. Cria tarefas atômicas com critérios de verificação, commits atômicos e rastreabilidade de requisitos. Agnóstico de stack.

**Gatilhos:** `initialize project`, `map codebase`, `specify feature`, `discuss feature`, `design`, `tasks`, `implement`, `validate`, `verify work`, `UAT`, `quick fix`, `quick task`, `pause work`, `resume work`.

### validate-implementation
Valida se a implementação não commitada está de acordo com o plano fornecido, com `AGENTS.md` e com as skills de padrões arquiteturais listadas pelo projeto.

---

## Estrutura

```
.skills/
├── coverage-analyze/
│   └── SKILL.md
├── coverage-auto-run/
│   └── SKILL.md
├── coverage-run/
│   └── SKILL.md
├── create-commit-msg/
│   └── SKILL.md
├── spec-driven-plan/
│   └── SKILL.md
├── spec-driven-spec/
│   └── SKILL.md
├── tlc-spec-driven/
│   ├── SKILL.md
│   ├── README.md
│   └── references/
└── validate-implementation/
    └── SKILL.md
```
