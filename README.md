# VCQB — Vibe Code Query Bank

> **Estruture prompts de vibe coding em 6 tags. Testado contra 4 LLMs.**
> Especificação + builder + exemplos + histórico de testes.

---

## O que é

VCQB é uma **linguagem de 6 tags** para estruturar prompts enviados a LLMs em fluxos de vibe coding. Em vez de escrever prompts soltos e inconsistentes, você organiza o pedido em blocos que forçam **intenção, escopo, validação e limites** a estarem explícitos.

Complementa o [PCQB-prompt](https://github.com/beta-test-Ronan/PCQB-prompt): PCQB define a **linguagem** de prompt; VCQB é o **formato operacional** com validação empírica.

## O problema que resolve

Prompts soltos em vibe coding falham de 4 formas recorrentes — **todas documentadas nos testes**:

| Falha observada | O que acontece |
|---|---|
| **Alucinação de agrupamento** | Modelo inventa dimensão que não existe nos dados (ex: "setor" em base sem coluna setor) |
| **Dimensão degenerada** | Agrupa por coluna com N grupos de 1, apresentando como consolidação |
| **Teatro técnico** | Gera código decorativo (pypandoc md→md), "validação conceitual" sem validar nada |
| **Scope creep** | Cria seções sobre métricas ausentes (lucro de produção sem receita/custo) |

## A sintaxe v1.1

6 tags. Flat. Sem aninhamento. Sem schema.

| Tag | Função | Sintaxe |
|---|---|---|
| `[parametro]` | **O QUÊ** — objetivo em linguagem natural | `[parametro]: agrupe os dados` |
| `[bank]` | **INPUT** — dados inline ou `@arquivo` | `[bank]{ ...json... }` |
| `<vibe>` | **TOM + direção** | `<vibe>seja direto e objetivo</vibe>` |
| `[code]` | **OUTPUT** — formato esperado | `[code]: tabela + conciliação` |
| `[validar]` | **CHECKS** — o que verificar | `[validar]: status, saldo total` |
| `[negativos]` | **LIMITES** — uma proibição por linha | `[negativos]:\n  - não usar dimensão degenerada` |

## Exemplo real (6 pedidos de logística)
