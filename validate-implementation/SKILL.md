---
name: validate-implementation
description: Valida se a implementação não commitada está de acordo com o plano fornecido, com AGENTS.md e com as skills de padrões arquiteturais listadas pelo projeto.
---

## Passo 1 — Obter o plano e documentações adicionais

Se o plano **não foi passado como argumento**, peça ao usuário:

> Por favor, cole o plano de implementação que deve ser validado (lista de tarefas, spec, ou descrição do que deveria ser feito).

Na mesma interação, pergunte também:

> Existe alguma documentação adicional sobre esta implementação que devo considerar na validação? (ex: specs em `docs/`, arquivos `.md` de decisão arquitetural, diagramas de fluxo). Se sim, informe os caminhos ou cole o conteúdo.

Se o plano não tiver sido informado, aguarde a resposta antes de continuar.
Se o usuário informar caminhos, leia cada arquivo com a ferramenta Read antes de continuar.
Se o usuário indicar que não há documentação adicional, prossiga.

## Passo 2 — Coletar as mudanças não commitadas

Execute os seguintes comandos para obter o estado atual:

```bash
git diff HEAD          # mudanças staged + unstaged em arquivos rastreados
git diff --cached      # apenas staged
git status --short     # arquivos novos não rastreados
```

Para arquivos novos (untracked), leia o conteúdo com a ferramenta Read.

Se não houver nenhuma mudança, informe o usuário e encerre.

## Passo 3 — Ler os padrões arquiteturais do projeto

Leia as instruções gerais do repositório em `AGENTS.md`.

Em seguida, procure no `AGENTS.md` se o projeto lista skills de padrões arquiteturais, skills obrigatórias por tipo de arquivo, ou instruções equivalentes para validação de arquitetura.

Se o `AGENTS.md` listar skills arquiteturais e essas skills existirem no ambiente atual, elas são parte obrigatória da validação sem exceção. Não valide apenas contra `AGENTS.md` quando houver uma skill listada e disponível que se aplique ao tipo de arquivo alterado.

Para cada skill arquitetural listada no `AGENTS.md`:

- Identifique pelo nome e pela descrição do `AGENTS.md` quais arquivos modificados ou criados ela cobre.
- Use a skill pelo nome, sem depender do caminho físico onde ela está instalada, para manter a validação portátil entre ferramentas.
- Se a ferramenta atual permitir invocar skills por nome, invoque as skills aplicáveis.
- Se a ferramenta não permitir invocar diretamente, leia ou consulte as instruções disponíveis para essas skills pelo mecanismo equivalente do ambiente.
- Use o conteúdo da skill como fonte de verdade complementar ao `AGENTS.md`.

Se uma skill mencionada no `AGENTS.md` não existir no ambiente atual, registre essa limitação no relatório e valide o arquivo correspondente contra `AGENTS.md`, documentação adicional informada no Passo 1 e padrões observados no código real.

Se um arquivo modificado não se encaixar em nenhuma skill arquitetural listada, valide-o apenas contra `AGENTS.md`, documentação adicional informada no Passo 1 e padrões observados no código real.

## Passo 4 — Validar contra o plano

Compare o que foi implementado com o plano fornecido. Use as documentações adicionais (se houver) como contexto complementar para entender a intenção de cada item. Para cada item do plano, verifique:

- **Implementado?** O item foi coberto pelas mudanças?
- **Completo?** A implementação está completa ou parcial?
- **Fora do escopo?** Existem mudanças que não constam no plano?

## Passo 5 — Validar contra os padrões arquiteturais

Com base no `AGENTS.md` e nas skills aplicáveis identificadas no Passo 3, verifique a conformidade de cada arquivo modificado ou criado. Não invente critérios — use apenas o que está documentado nas instruções gerais do projeto, nas skills aplicáveis disponíveis, na documentação adicional fornecida e nos padrões confirmados no código real.

## Passo 6 — Emitir o relatório

Apresente o resultado estruturado em três seções:

---

### Cobertura do plano

Para cada item do plano, indique `✅ Implementado`, `⚠️ Parcial` ou `❌ Faltando`, com uma breve justificativa.

Se houver mudanças **fora do escopo do plano**, liste-as em uma subseção "Fora do escopo".

---

### Conformidade arquitetural

Liste apenas os **problemas encontrados**, agrupados por arquivo. Para cada problema:
- Qual padrão foi violado
- Trecho de código problemático (linha ou método)
- Como corrigir

Se nenhum problema for encontrado em um arquivo, não o mencione.

---

### Resumo

Uma linha indicando o estado geral:
- `APROVADO` — plano coberto e sem violações arquiteturais
- `APROVADO COM RESSALVAS` — plano coberto, mas com violações menores
- `REPROVADO` — itens do plano faltando ou violações críticas de arquitetura

Inclua o total de itens do plano cobertos (ex: `4/5 itens`) e o total de violações arquiteturais encontradas.
