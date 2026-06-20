---
name: coverage-run
description: Executa a próxima fase pendente do plano gerado por coverage-analyze. Lê arquivos por fase e threshold diretamente do plano. Lê comandos de teste e diretórios do coverage-config.md. Cria ou melhora os testes da fase, valida por batch, marca a fase como concluída, atualiza o README e acrescenta uma entrada no relatório executivo diário (docs/coverage/coverage-report-YYYY-MM-DD.md). Rode quantas vezes quiser para avançar fase a fase.
---

# Coverage Run

Lê `docs/coverage/coverage-plan.md`, executa a **primeira fase com status `pending`**, valida os testes em batches, atualiza o plano e o README ao final.

**Pré-requisito:** `docs/coverage/coverage-plan.md` e `docs/coverage/coverage-config.md` devem existir. Se não existirem, rode `/coverage-analyze` primeiro.

Os parâmetros de **arquivos por fase** e **threshold** são lidos diretamente do cabeçalho do `coverage-plan.md`. Os **comandos de teste** e demais configurações do projeto são lidos do `coverage-config.md` — não estão hardcoded nesta skill.

## Exclusões — não precisam de arquivo de teste

Consulte o arquivo de padronização de testes indicado em `docs/coverage/coverage-config.md`.

---

## Restrições obrigatórias (nunca violar)

- **Nunca** redirecionar saída de Jest para arquivos (`> arquivo.txt` etc.).
- **Nunca** criar pastas de coverage fora de `/coverage` na raiz do projeto.
- **Nunca alterar código de produção.**
- **Nunca alterar testes existentes** além de adicionar novos `it(...)` — reescrever ou deletar testes existentes exige aprovação explícita.
- **Ao detectar um bug** em qualquer arquivo durante a revisão: descreva o problema encontrado (arquivo, linha, comportamento incorreto, impacto), **registre-o em `docs/coverage/coverage-bugs.md`** seguindo o formato existente (próximo número de sequência, status `🚫 Não corrigir`) e **prossiga automaticamente** sem perguntar ao usuário. Não corrija silenciosamente.
- Subagentes devem seguir a mesma regra: reportar bugs no output final com todos os dados necessários para o orquestrador registrar em `docs/coverage/coverage-bugs.md`.

---

## Execução como subagente e controle de contexto

- **Todo trabalho possível deve ser delegado a subagentes.** O orquestrador apenas coordena: lê o plano e o config, lança subagentes e consolida resultados. Nunca execute diretamente tarefas que possam ser delegadas.
- Esta skill executa **uma fase por vez**. Ao final, o usuário decide se roda novamente para a próxima fase.

---

## Fase 1 — Verificação do plano e carregamento do config

**1. Verifique se `docs/coverage/coverage-plan.md` existe.**

Se não existir:
> "Nenhum plano encontrado. Rode `/coverage-analyze` primeiro para gerar o plano de cobertura."

Encerre imediatamente.

**2. Verifique se `docs/coverage/coverage-config.md` existe.**

Se não existir:
> "Arquivo de configuração não encontrado. Rode `/coverage-analyze` primeiro para gerar a configuração do projeto."

Encerre imediatamente.

**3. Leia `docs/coverage/coverage-config.md` completo** e extraia:
- `DIRS` — lista de diretórios com código de produção
- `TEST_EXT` — extensão dos arquivos de teste (ex: `.test.js`)
- `CMD_COVERAGE` — comando de coverage completo
- `CMD_FILE` — comando de teste por arquivo específico
- `CONVENTIONS_FILE` — caminho do arquivo de padronização de testes (pode ser `null`)

**4. Leia `docs/coverage/coverage-plan.md` completo.**

**5. Extraia os parâmetros do cabeçalho do plano:**

- `FILES_PER_PHASE` — da linha `> Arquivos por fase: N`
- `THRESHOLD` — da linha `> Threshold: branches ≥ T%`

Se as linhas não existirem (plano gerado por versão antiga), assuma `FILES_PER_PHASE = 8` e `THRESHOLD = 95`.

**6. Encontre a primeira `## Fase N — pending`.**

Se não houver nenhuma fase `pending`:
> "Todas as fases do plano já foram concluídas. Rode `/coverage-analyze` para gerar um novo plano atualizado."

Encerre imediatamente.

**7. Sanity check — verifique se os arquivos da fase ainda existem no disco.**

Para cada arquivo listado na fase selecionada:
- Confirme que o arquivo fonte ainda existe.
- Se não existir: remova-o da fase silenciosamente e registre no Relatório Final como "arquivo não encontrado".
- Se a fase ficar vazia após as remoções: marque-a como `done` no plano e avance para a próxima fase `pending`.

**8. Leitura do coverage-bugs.md** — verifique se existe `docs/coverage/coverage-bugs.md`. Se existir, leia integralmente antes de prosseguir.

**9. Leitura do relatório executivo existente** — determine o nome do arquivo `docs/coverage/coverage-report-YYYY-MM-DD.md` usando a data atual do sistema. Se o arquivo já existir, leia-o para ter contexto do que já foi executado no dia antes de prosseguir. Isso permite que o agente saiba quantas specs foram criadas/melhoradas nas fases anteriores ao consolidar o relatório.

**10. Apresente ao usuário a fase que será executada e prossiga imediatamente:**

```
## Coverage Run — Fase N de F

Parâmetros do plano:
  Arquivos por fase : FILES_PER_PHASE
  Threshold         : THRESHOLD%

Arquivos desta fase:
  1. BS/Auth/validaToken.js — ausente
  2. BS/Auth/verificaPermissao.js — baixa cobertura (br: 60%, fn: 70%)
  ...

Fases concluídas : X
Fases pendentes  : Y (incluindo esta)
```

Não aguarde confirmação — avance diretamente para a Fase 2.

---

## Fase 2 — Execução paralela com validação por batch

Cada subagente é responsável por **exatamente 1 arquivo** (1 arquivo fonte → 1 spec). Isso evita conflitos de edição simultânea e mantém o contexto de cada agente enxuto.

Divida os arquivos da fase em batches de até 5 arquivos cada:
- Com `FILES_PER_PHASE = 5` → Batch 1: arquivos 1–5
- Com `FILES_PER_PHASE = 8` → Batch 1: arquivos 1–5, Batch 2: arquivos 6–8
- Com `FILES_PER_PHASE = 10` → Batch 1: arquivos 1–5, Batch 2: arquivos 6–10
- Fórmula geral: `ceil(FILES_PER_PHASE / 5)` batches, cada um com até 5 arquivos

Lance os subagentes via Task tool, **máximo 5 por batch em uma única mensagem** (`run_in_background: true`, `subagent_type: "generalPurpose"`). Processe um batch por vez — aguarde todos concluírem antes de lançar o próximo.

### Validação obrigatória após cada batch

Após cada batch concluir, rode Jest somente nos arquivos de teste criados ou modificados naquele batch usando o `CMD_FILE` do config (substitua `{file}` pelo padrão dos arquivos do batch):

```
<CMD_FILE com {file} substituído pelos arquivos do batch>
```

- Se algum teste falhar: o orquestrador lê o output do Jest, corrige o erro diretamente e roda a validação novamente até todos passarem.
- Somente avance para o próximo batch após todos os testes do batch atual passarem sem erros.

### Detectar subagente travado

O `Task` tool não tem timeout nativo. Para detectar travamento:
1. Se após ~15 minutos um subagente não concluiu, verifique o transcript via Shell:
   ```
   Get-Item "<caminho>.jsonl" | Select-Object Length, LastWriteTime
   ```
2. Se o arquivo tem poucos bytes e `LastWriteTime` está parado há mais de 15 min, o subagente está travado.
3. Re-lance com `resume: "<task_id>"` e `interrupt: true` para substituí-lo.
4. Se travar novamente, pule o arquivo e registre-o como não processado no Relatório Final.

### Prompt para cada subagente

```
You are improving test coverage for a project.

Source file  : {caminho relativo ao workspace}
Test file    : {caminho esperado com TEST_EXT}
Test exists  : {yes | no}
Gaps         : {lista de métricas abaixo do threshold}
Config file  : docs/coverage/coverage-config.md
Conventions  : {CONVENTIONS_FILE ou "none"}

Setup steps (do these first, in order):
1. Read docs/coverage/coverage-config.md to understand the project structure.
2. If CONVENTIONS_FILE is not "none": read that file in full. Follow its conventions strictly.
3. If CONVENTIONS_FILE is "none": read 2–3 existing test files in the same directory to infer
   patterns (mock style, require usage, assertion shape). Follow those patterns.

Instructions:
4. Read BOTH the source file and the test file in full (if it exists).
5. Identify which branches, functions, and statements are not exercised.
6. If test is MISSING: create it from scratch following the patterns identified above.
   - Cover every exported function: happy path + expected errors.
7. If test EXISTS: append new it(...) cases only — do NOT rewrite or delete existing tests.
8. Do NOT call the `log` method on the global `console` object (the CI/CD pipeline blocks it). Do NOT add comments explaining what the code does.
9. If you detect a bug (wrong behavior, not just missing coverage): describe it (file, line,
   behavior, impact) and report it in your output — do NOT fix it silently.

Target: branches ≥ {THRESHOLD}%, statements ≥ {THRESHOLD}%, functions ≥ {THRESHOLD}%, lines ≥ {THRESHOLD}%

Output format (return ONLY this — no reasoning, no file contents, no generated code):
File   : {source file path}
Status : ok | erro
Bugs   :
  - BUG: {file} linha {line} — {description} — Impacto: {impact}
  (or "none" if no bugs found)

CRITICAL: Do NOT include test code, file contents you read, or step-by-step explanations in your output.
```

---

## Fase 3 — Verificação final de coverage

Após todos os subagentes concluírem e os batches serem validados, rode o `CMD_COVERAGE` do config uma única vez:

```
<CMD_COVERAGE>
```

Leia `coverage/coverage-summary.json` e monte a tabela de resultado para os arquivos processados nesta fase.

---

## Fase 4 — Marcar fase como concluída no plano

Após a verificação final, atualize `docs/coverage/coverage-plan.md`:

- Substitua `## Fase N — pending` por `## Fase N — done`.
- Não altere nenhuma outra linha do arquivo.

---

## Relatório Final

Apresente ao encerrar:

```
## Coverage Run — Resultado final

Fase executada   : N de F
Specs criadas    : X
Specs melhoradas : Y

| Módulo | Arquivo | br% | st% | fn% | ln% | Status |
|--------|---------|-----|-----|-----|-----|--------|
| ...    | ...     | ... | ... | ... | ... | ✅/❌  |

Total do projeto:
  Branches   : X.X%
  Statements : X.X%
  Functions  : X.X%
  Lines      : X.X%
```

Use ✅ quando a métrica atingir `THRESHOLD`%; use ❌ caso contrário.

Se ainda houver fases `pending` no plano, apresente:

```
Ainda há X fase(s) pendente(s).

Para continuar:
  1. Digite /clear para limpar o contexto da conversa.
  2. Digite /coverage-run para executar a Fase N+1.
```

Se todas as fases estiverem `done`:
> "Plano concluído! Todos os arquivos foram processados. Rode `/coverage-analyze` para gerar um novo plano atualizado se necessário."

---

## Fase 5 — Atualizar README.md

**Obrigatório após o Relatório Final** (sucesso ou falha): atualize a tabela de cobertura no bloco `## Cobertura de testes` do `README.md` com os dados reais da última execução de coverage.

### Como obter os dados

Reutilize o resultado da execução feita na Fase 3 — não rode coverage novamente. Leia `coverage/coverage-summary.json` e extraia apenas os totais do projeto (chave `"total"`).

### Como atualizar o README

Antes de qualquer edição, verifique se o heading `## Cobertura de testes` existe no README:
- Se **existir**: use `StrReplace` para substituir as linhas da tabela dentro do bloco.
- Se **não existir**: insira a seção completa (heading + tabela) antes do último heading `##` do arquivo, ou ao final do arquivo caso não haja outro heading.

**Formato obrigatório — tabela resumida** (apenas os totais do projeto, sem tabela por arquivo):

```markdown
## Cobertura de testes

| Métrica | Descrição | Cobertura |
|---------|-----------|:---------:|
| **Branches** | Caminhos de decisão testados | ✅ X% |
| **Statements** | Instruções executadas | ✅ X% |
| **Functions** | Funções testadas | ✅ X% |
| **Lines** | Linhas executadas | ✅ X% |

```

Regras:
- Use ✅ quando a métrica atingir o threshold definido no plano (`THRESHOLD`%); use ❌ caso contrário.
- Substitua `X%` pelo valor real arredondado para uma casa decimal (ex: `99.3%`).
- Preserve **uma linha em branco** entre o heading `## Cobertura de testes` e o início da tabela.
- Preserve **uma linha em branco** entre o fim da tabela e o próximo heading `##`.
- Não inclua tabela por arquivo — apenas o resumo com as 4 métricas globais.
- Não altere nenhuma outra seção do README.
- Se o Jest retornar erro e não gerar cobertura, mantenha o conteúdo anterior e registre a falha no Relatório Final.

---

## Fase 6 — Atualizar relatório executivo

**Obrigatório após cada execução** (independente de sucesso ou falha): acrescente uma entrada no relatório executivo diário.

### Como determinar o arquivo

Use a data do sistema no formato `YYYY-MM-DD` para montar o caminho: `docs/coverage/coverage-report-YYYY-MM-DD.md`.

### Se o arquivo não existir

Crie-o com o seguinte cabeçalho antes de adicionar a entrada da fase:

```markdown
# Relatório Executivo de Cobertura — YYYY-MM-DD

> Plano: `docs/coverage/coverage-plan.md`  
> Threshold: THRESHOLD%  
> Arquivos por fase: FILES_PER_PHASE  

---
```

### Entrada por fase

Acrescente ao **final** do arquivo (nunca sobrescreva conteúdo anterior):

```markdown
## Fase N — HH:MM

**Resumo da execução**

- Arquivos processados: N
- Specs criadas: X
- Specs melhoradas: Y
- Bugs registrados: Z
- Arquivos não encontrados: W

**Cobertura do projeto após esta fase**

| Métrica | Cobertura |
|---------|:---------:|
| **Branches** | ✅/❌ X% |
| **Statements** | ✅/❌ X% |
| **Functions** | ✅/❌ X% |
| **Lines** | ✅/❌ X% |

**Arquivos processados**

| Módulo | Arquivo | br% | st% | fn% | ln% | Status |
|--------|---------|-----|-----|-----|-----|--------|
| ...    | ...     | ... | ... | ... | ... | ✅/❌  |

---
```

### Revisão final — quando todas as fases estiverem `done`

Após registrar a entrada da última fase, **leia o relatório integralmente** e acrescente ao final uma seção de conclusão consolidando todo o trabalho realizado:

```markdown
## Conclusão

Plano concluído em HH:MM. Todas as N fases foram executadas.

**Cobertura final do projeto**

| Métrica | Cobertura |
|---------|:---------:|
| **Branches** | ✅/❌ X% |
| **Statements** | ✅/❌ X% |
| **Functions** | ✅/❌ X% |
| **Lines** | ✅/❌ X% |

**Consolidado geral de todas as fases**

| Item | Total |
|------|-------|
| Specs criadas | X |
| Specs melhoradas | Y |
| Bugs registrados | Z |
| Arquivos não encontrados | W |

**Observações**

_(liste aqui qualquer ponto relevante: arquivos pulados, bugs críticos, fases com falha de coverage etc.)_
```

### Regras

- Use ✅ quando a métrica atingir `THRESHOLD`%; use ❌ caso contrário.
- O horário (`HH:MM`) é o horário local do sistema no momento da execução.
- Nunca reescreva seções anteriores — apenas acrescente ao final.
- Se o Jest não gerou cobertura, use `N/A` nos campos de métrica e descreva a falha na seção "Observações" da entrada.
- O arquivo de relatório deve ser criado na pasta `docs/coverage/`. Se a pasta não existir, crie-a.
