# create-commit-msg

Gera uma mensagem de commit em inglês a partir de uma frase em português descrevendo o que foi feito.

## Trigger

`/create-commit-msg <frase em português>`

## Instructions

The user has provided a Portuguese phrase describing what was done. Your job is to produce a conventional commit message in English.

Rules:
1. Use the Conventional Commits format: `<type>: <description>` — no scope.
2. Choose the type based on the change described:
   - `feat` — new feature or behavior
   - `fix` — bug fix
   - `refactor` — code restructuring without behavior change
   - `test` — adding or fixing tests
   - `chore` — maintenance, deps, config, build
   - `docs` — documentation only
   - `perf` — performance improvement
   - `style` — formatting, whitespace, no logic change
3. The description must be:
   - In English
   - Imperative mood ("add", "fix", "remove" — not "added", "fixed")
   - Lowercase
   - No period at the end
   - Max 72 characters for the full first line
4. If the change warrants it, add a short body (one or two sentences) after a blank line explaining the why or the what in more detail.
5. Output ONLY the commit message — no explanation, no markdown fences, no preamble.

## Example

Input: "adicionei validação de CPF no serviço de proposta"

Output:
feat: add CPF validation to proposal service

Input: "corrigi bug que fazia o cálculo de prêmio retornar zero quando a cobertura era opcional"

Output:
fix: return correct premium when coverage is optional

Premium calculation was incorrectly returning zero for optional
coverages due to a missing fallback in the pricing logic.
