---
name: coverage-analyze
description: Analisa cobertura de testes e gera docs/coverage/coverage-plan.md com os arquivos que precisam de testes, agrupados em fases. Suporta modo completo (distribuição balanceada por tamanho), modo prioridade (menos cobertos primeiro) e modo outro (critério livre descrito pelo usuário). Rode antes de usar coverage-run.
---

# Coverage Analyze

Realiza o diagnóstico completo de cobertura e gera `docs/coverage/coverage-plan.md` com todos os arquivos que precisam de testes, agrupados em fases. Os parâmetros de configuração (arquivos por fase e threshold) são escolhidos pelo usuário antes da geração. O plano é consumido pela skill `coverage-run`.

**Esta skill não altera nenhum arquivo de teste ou de produção** — apenas lê, analisa e gera o plano.

---

## Pré-carregamento de arquivos

Antes de iniciar qualquer passo, tente ler e carregar na memória os seguintes arquivos:

| Arquivo | Papel |
|---------|-------|
| `docs/coverage/coverage-config.md` | Configuração principal da skill |
| `docs/coverage/coverage-bugs.md` | Bugs conhecidos e comportamentos intencionais |

Para cada arquivo da lista acima:
- **Se encontrar:** leia o conteúdo integralmente e mantenha-o carregado para uso nos passos seguintes.
- **Se não encontrar:** pergunte ao usuário: *"O arquivo `{arquivo}` não foi encontrado. Isso está correto, ou deseja indicar o caminho correto?"*
  - Se o usuário confirmar a ausência: prossiga (o fluxo da skill trata cada caso de ausência individualmente).
  - Se o usuário indicar outro caminho: leia o arquivo no caminho informado e trate-o como o arquivo esperado.

> `docs/coverage/coverage-plan.md` também é referenciado nesta skill, mas é gerado como **saída** no Passo 5 — não precisa ser pré-carregado.

---

## Exclusões — não precisam de arquivo de teste

Consulte o arquivo de padronização de testes do projeto (caminho em `docs/coverage/coverage-config.md`). Se não existir, aplique apenas exclusões óbvias: arquivos de configuração, ponto de entrada da aplicação (index/main), arquivos sem lógica de negócio.

Se o usuário informar critérios adicionais de exclusão (`USER_EXCLUSIONS`), aplique-os em conjunto com as exclusões padrão. Exclusões do usuário têm prioridade sobre qualquer critério automático.

---

## Estratégias de distribuição

### Modo completo

Todos os arquivos com gap formam um único pool ordenado por **tamanho em bytes decrescente**. A distribuição usa greedy bin-packing (ver Passo 5), garantindo que o peso total (soma dos tamanhos) seja o mais equilibrado possível entre as fases.

### Modo prioridade

Todos os arquivos com gap formam um único pool ordenado por **statements% crescente** (menos cobertos primeiro). Arquivos sem teste equivalem a 0% e ficam naturalmente no início da lista. Em caso de empate no percentual, o desempate é por tamanho em bytes decrescente. As fases são preenchidas sequencialmente nessa ordem, sem balanceamento por peso.

### Modo outro

O usuário descreve livremente o critério de ordenação e/ou distribuição. O agente interpreta a descrição (`PLAN_MODE_DESCRIPTION`), confirma o entendimento com o usuário e, após aprovação, aplica o critério informado para montar o pool e distribuir os arquivos entre as fases.

---

## Restrições obrigatórias

- **Nunca** redirecionar saída de Jest para arquivos (`> arquivo.txt` etc.).
- **Nunca** criar pastas de coverage fora de `/coverage` na raiz do projeto.
- **Nunca** alterar arquivos de teste ou de produção — esta skill é somente leitura e diagnóstico.

---

## Passo 0 — Bootstrap de configuração

Verifique se `docs/coverage/coverage-config.md` existe.

**Se existir:** leia o arquivo e extraia:
- Lista de diretórios com código de produção
- Extensão dos arquivos de teste
- Comando de coverage completo
- Comando de teste por arquivo específico
- Caminho do arquivo de padronização de testes

Exiba um resumo da config carregada e avance para perguntar FILES_PER_PHASE e THRESHOLD.

**Se não existir:** execute o bootstrap a seguir.

### Bootstrap — criar docs/coverage/coverage-config.md

**Etapa 1 — Arquivo de padronização de testes**

Busque em `.cursor/rules/`, na raiz do projeto e em `docs/` por arquivos com extensão `.md` ou `.mdc` cujo nome sugira padronização de testes (palavras como: test, testing, conventions, standards, mandatory).

Se encontrar mais de um candidato, liste-os ao usuário e pergunte qual usar. Aguarde a resposta antes de prosseguir.

Se encontrar (um único ou após escolha do usuário):
- Registre o caminho encontrado.
- Tente extrair do conteúdo: **diretórios com código de produção**, **extensão de teste** e **comando de teste** documentados nesse arquivo.

Se encontrar mas não tiver todas as informações necessárias:
- Informe ao usuário: *"Não encontrou todas as informações necessárias no arquivo de padronização de testes. Deseja prosseguir sem ele ou interromper?"*
- Se interromper: encerre imediatamente.
- Se prosseguir: registre `null` para o caminho de padronização.

Se não encontrar:
- Informe ao usuário: *"Nenhum arquivo de padronização de testes encontrado nos locais comuns. Deseja prosseguir sem ele ou interromper?"*
- Se interromper: encerre imediatamente.
- Se prosseguir: registre `null` para o caminho de padronização.

**Etapa 2 — Diretórios com código de produção** (só se a Etapa 1 não os forneceu)

Tente extrair via:
1. `jest.config.js` → campo `collectCoverageFrom`
2. `package.json` → campo `jest.collectCoverageFrom`

Se não encontrar: liste subdiretórios de primeiro nível que contenham arquivos de código-fonte (`.ts`, `.js` ou a extensão predominante no projeto) e pergunte ao usuário quais incluir.

**Etapa 3 — Extensão dos arquivos de teste** (só se a Etapa 1 não a forneceu)

Procure arquivos `.test.ts`, `.spec.ts`, `.test.js` ou `.spec.js` já existentes no projeto e use a extensão encontrada. Se encontrar ambas, pergunte ao usuário qual usar.

**Etapa 4 — Comando de teste** (só se a Etapa 1 não o forneceu)

Leia os scripts do `package.json`:
- Prefere `test:cov` → adapta com as flags de coverage necessárias.
- Senão `test` → idem.
- Fallback: `npx jest --coverage --coverageReporters=json-summary --forceExit`

O comando de arquivo específico segue o mesmo runner com `--testPathPattern="{file}" --forceExit`.

**Etapa 5 — Criar pasta e escrever config**

Crie `docs/coverage/` se não existir. Escreva `docs/coverage/coverage-config.md` com o formato abaixo, substituindo cada placeholder pelo valor detectado nas etapas anteriores:

```markdown
# Coverage Skill — Configuração do Projeto

## Diretórios com código de produção
- {dir1}/
- {dir2}/

## Extensão dos arquivos de teste
{.test.js | .spec.js}

## Comandos de teste

- `{comando de coverage completo}` — coverage completo
- `{comando com --testPathPattern="{file}"}` — arquivo(s) específico(s)

## Arquivo de padronização de testes
{caminho relativo ao arquivo encontrado | null}
```

Exiba o config gerado e aguarde confirmação do usuário antes de prosseguir.

---

### Configuração final — PLAN_MODE, FILES_PER_PHASE e THRESHOLD

Após o config estar carregado (existente ou recém-criado), pergunte:

```
## Coverage Analyze — Configuração

Qual modo de geração do plano deseja usar?
  [1] Projeto completo — todos os arquivos com distribuição balanceada por tamanho (greedy bin-packing) em cada fase (padrão)
  [2] Prioridade — menos cobertos primeiro (statements% crescente); fases preenchidas em ordem sequencial
  [3] Outro — descreva o critério de ordenação e distribuição que deseja aplicar

Quantos arquivos por fase deseja trabalhar?
  Sugestão: 5 (pressione Enter para aceitar ou informe outro número)

Qual o threshold mínimo de cobertura?
  Sugestão: 95% (pressione Enter para aceitar ou informe outro valor)
```

Se o usuário escolher `[3]`, exiba imediatamente o sub-prompt:

```
Descreva o critério de ordenação e/ou distribuição que deseja usar:
(ex.: "ordenar por branches% crescente", "agrupar por camada antes de ordenar", "menos funções cobertas primeiro")
```

Aguarde a resposta do usuário e salve-a como `PLAN_MODE_DESCRIPTION`. Em seguida, apresente ao usuário um resumo da sua interpretação do critério e pergunte: *"Minha interpretação está correta? Posso prosseguir?"* Aguarde confirmação antes de avançar.

---

### Critérios adicionais de exclusão — USER_EXCLUSIONS

Após confirmar os parâmetros acima, pergunte:

```
Você tem algum critério adicional de exclusão de arquivos do plano?
(ex.: "ignorar arquivos que já contém testes", "ignorar arquivos de uma determinada pasta/camada", "não incluir arquivos com menos de 100 linhas")
Pressione Enter para pular.
```

Se o usuário informar algo:
- Salve como `USER_EXCLUSIONS`.
- Apresente um resumo da sua interpretação: quais arquivos ou padrões serão excluídos e por qual razão.
- Pergunte: *"Meu entendimento está correto? Posso aplicar essas exclusões?"*
- Aguarde confirmação antes de avançar.

Se o usuário pressionar Enter / não informar nada: `USER_EXCLUSIONS = null`.

---

Salve os valores como:
- `PLAN_MODE` — `completo` se o usuário escolher [1] ou não informar; `prioridade` se escolher [2]; `outro` se escolher [3]
- `PLAN_MODE_DESCRIPTION` — somente quando `PLAN_MODE = outro`; texto livre fornecido pelo usuário após confirmação
- `FILES_PER_PHASE` — default: 5 se o usuário não informar
- `THRESHOLD` — default: 95 se o usuário não informar
- `USER_EXCLUSIONS` — critério livre de exclusão confirmado pelo usuário; `null` se não informado

Use esses valores em todos os passos seguintes e no plano gerado.

---

## Passo 1 — Leitura do coverage-bugs.md

Se o `coverage-bugs.md` já foi carregado no pré-carregamento, este passo está concluído. Caso contrário, verifique se o arquivo existe e leia-o integralmente antes de prosseguir — serve para conhecer bugs já registrados e comportamentos intencionais que possam parecer erros durante a análise.

---

## Passo 2 — Mapear arquivos sem teste

Use os diretórios e a extensão de arquivo de teste definidos em `docs/coverage/coverage-config.md`. Para cada diretório, liste todos os arquivos de código-fonte (excluindo arquivos de teste pela extensão configurada) e identifique aqueles sem arquivo de teste correspondente no mesmo diretório (aplique as exclusões do arquivo de padronização, se disponível).

Se `USER_EXCLUSIONS` não for `null`, aplique também os critérios informados pelo usuário, removendo da listagem os arquivos que se enquadrarem. Esses arquivos não entrarão no plano nem como tipo `ausente`. (A mesma exclusão será aplicada novamente no Passo 4 para remover arquivos de `baixa cobertura` que venham do `coverage-summary.json`.)

---

## Passo 3 — Coverage atual

Rode via Shell o comando de coverage completo definido em `docs/coverage/coverage-config.md` (sem redirecionamento de saída, sem flags `--coverageDirectory`).

Leia `coverage/coverage-summary.json` (está na raiz do projeto).

> **Verifique se o JSON foi atualizado:** compare o campo `"total"` com o que o terminal Jest exibiu. Se qualquer valor diferir (mesmo que mínimo), o json-summary não reflete o run atual — rode novamente.

---

## Passo 4 — Montar tabela de diagnóstico

Colete o **tamanho em bytes** de cada arquivo com gap. Ordene a tabela por tamanho **decrescente** (maior primeiro) para visualização — a ordenação definitiva para geração das fases é aplicada no Passo 5 conforme o modo escolhido (ver Estratégias de distribuição).

Monte a tabela com a coluna `Camada` incluída:

| Camada | Arquivo | Tamanho (B) | br% | st% | fn% | ln% | Tipo |
|--------|---------|-------------|-----|-----|-----|-----|------|

`Tipo`: **ausente** (sem arquivo de teste) ou **baixa cobertura** (teste existe, mas métricas abaixo do threshold).

Inclua apenas arquivos que ainda não atingiram `THRESHOLD` em pelo menos uma métrica. Arquivos acima do threshold em todas as métricas não entram no plano.

Se `USER_EXCLUSIONS` não for `null`, remova da tabela qualquer arquivo que se enquadre nos critérios informados pelo usuário, mesmo que esteja abaixo do threshold.

---

## Passo 5 — Gerar `docs/coverage/coverage-plan.md`

Escreva o arquivo `docs/coverage/coverage-plan.md`. Se já existir, **sobrescreva completamente** — o plano é sempre regerado do zero com dados atuais.

**Formato obrigatório do cabeçalho:**

```markdown
# Coverage Plan

> Gerado em: YYYY-MM-DD
> Modo: completo | prioridade | outro — "{PLAN_MODE_DESCRIPTION}"
> Total de arquivos com gaps: N
> Arquivos por fase: FILES_PER_PHASE
> Fases: F (última fase: L arquivo(s), onde L = N − (F − 1) × FILES_PER_PHASE)
> Threshold: branches ≥ THRESHOLD%, statements ≥ THRESHOLD%, functions ≥ THRESHOLD%, lines ≥ THRESHOLD%
```

> Para `completo` e `prioridade`, omita a descrição livre na linha de Modo. Para `outro`, use o formato `outro — "{PLAN_MODE_DESCRIPTION}"`.

---

### Modo completo — regras de geração

Um único pool com todos os arquivos com gap, ordenado por tamanho decrescente.

- Aplique greedy bin-packing: crie `F = ceil(N / FILES_PER_PHASE)` fases com peso acumulado inicial = 0 e contador de arquivos = 0. Para cada arquivo (do maior ao menor), atribua-o à fase com menor peso acumulado **que ainda tenha vagas** (menos de `FILES_PER_PHASE` arquivos alocados). Em caso de empate de peso, prefira a fase de menor número.
- Cada fase contém exatamente `FILES_PER_PHASE` arquivos, exceto a última.

```markdown
## Fase 1 — pending

| Camada | Arquivo | Tipo | br% | st% | fn% | ln% |
|--------|---------|------|-----|-----|-----|-----|
| services | services/proposal/Proposal.service.ts | ausente | 0% | 0% | 0% | 0% |
| ... | ... | ... | ... | ... | ... | ... |

## Fase 2 — pending

| Camada | Arquivo | Tipo | br% | st% | fn% | ln% |
|--------|---------|------|-----|-----|-----|-----|
| ... | ... | ... | ... | ... | ... | ... |
```

---

### Modo prioridade — regras de geração

Ordene todos os arquivos com gap em um único pool por **statements% crescente** (menos cobertos primeiro; arquivos sem teste = 0%). Em caso de empate no percentual, desempate por tamanho em bytes decrescente. Preencha as fases sequencialmente nessa ordem.

- `F = ceil(N / FILES_PER_PHASE)`
- Fase 1 recebe os primeiros `FILES_PER_PHASE` arquivos da lista ordenada, Fase 2 os próximos, e assim por diante.
- Cada fase contém exatamente `FILES_PER_PHASE` arquivos, exceto a última.

```markdown
## Fase 1 — pending

| Camada | Arquivo | Tipo | br% | st% | fn% | ln% |
|--------|---------|------|-----|-----|-----|-----|
| services | services/proposal/Proposal.service.ts | ausente | 0% | 0% | 0% | 0% |
| ... | ... | ... | ... | ... | ... | ... |

## Fase 2 — pending

| Camada | Arquivo | Tipo | br% | st% | fn% | ln% |
|--------|---------|------|-----|-----|-----|-----|
| ... | ... | ... | ... | ... | ... | ... |
```

---

### Modo outro — regras de geração

Aplique o critério descrito em `PLAN_MODE_DESCRIPTION` (já confirmado pelo usuário no Passo 0) para:
1. **Ordenar** o pool de arquivos com gap.
2. **Distribuir** os arquivos entre as fases (sequencial ou com balanceamento, conforme o critério descrever).

Se o critério não especificar explicitamente a forma de distribuição, use preenchimento sequencial (como no modo prioridade).

Registre no cabeçalho do plano:
```
> Modo: outro — "{PLAN_MODE_DESCRIPTION}"
```

---

### Regras comuns a todos os modos

- O status ao gerar é sempre `pending` — nunca escreva `done` ou `skipped` no plano inicial.
- `Camada` deve refletir o diretório de primeiro nível do arquivo (ex: `services`, `BS`, `DAO`, `utils`, `infra`, `main`).
- `Tipo` deve ser exatamente `ausente` ou `baixa cobertura`.
- Percentuais com uma casa decimal (ex: `82.4%`). Arquivos sem teste: `0.0%` em todas as métricas.

---

## Passo 6 — Apresentar resumo ao usuário

Após gerar o plano, apresente:

```
## Coverage Analyze — Plano gerado

Modo                       : {PLAN_MODE}
Total de arquivos com gaps : N
Fases criadas              : F
Arquivos por fase          : FILES_PER_PHASE (última fase: L arquivo(s), onde L = N − (F − 1) × FILES_PER_PHASE)
Threshold configurado      : THRESHOLD%

Distribuição:
  Testes ausentes    : X arquivo(s)
  Cobertura baixa    : Y arquivo(s)

Coverage atual do projeto:
  Branches   : X.X%
  Statements : X.X%
  Functions  : X.X%
  Lines      : X.X%

Plano salvo em: docs/coverage/coverage-plan.md

Rode `/coverage-run` para executar a Fase 1.
```

> Em todos os modos, exiba apenas a contagem simples na linha de Distribuição.
