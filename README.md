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
    [parâmetro [1]]: validar status ,saldo total , lucro de produção
    [parâmetro [2]]: agrupe todos os dados impotente e mostre organizado;
    [bank]{
    [
      {
        "id_pedido": "PED-9041",
        "cliente": "Mariana Costa",
        "endereco": "Rua das Acácias, 142 - Centro, Belford Roxo - RJ",
        "status": "Entregue",
        "data_postagem": "2026-11-25T09:15:00",
        "previsao_entrega": "2026-11-27T18:00:00",
        "data_entrega_real": "2026-11-27T14:22:00",
        "transportadora": "Loggi Express",
        "peso_kg": 1.2,
        "valor_frete": 18.50,
        "observacoes": "Recebido pelo próprio destinatário."
      },
      {
        "id_pedido": "PED-9042",
        "cliente": "Carlos Eduardo Silva",
        "endereco": "Av. Governador Roberto Silveira, 890 - Centro, Nova Iguaçu - RJ",
        "status": "Em trânsito",
        "data_postagem": "2026-11-28T11:30:00",
        "previsao_entrega": "2026-11-30T18:00:00",
        "data_entrega_real": null,
        "transportadora": "Jadlog",
        "peso_kg": 4.8,
        "valor_frete": 32.90,
        "observacoes": "Objeto em transferência entre centros de distribuição."
      },
      {
        "id_pedido": "PED-9043",
        "cliente": "Fernanda Oliveira",
        "endereco": "Rua Coelho Branco, 55 - Areia Branca, Belford Roxo - RJ",
        "status": "Atrasado",
        "data_postagem": "2026-11-20T16:40:00",
        "previsao_entrega": "2026-11-24T18:00:00",
        "data_entrega_real": null,
        "transportadora": "Correios SEDEX",
        "peso_kg": 0.5,
        "valor_frete": 24.00,
        "observacoes": "Atraso operacional na rota de distribuição local."
      },
      {
        "id_pedido": "PED-9044",
        "cliente": "Roberto Mendes",
        "endereco": "Estrada Retiro da Imprensa, 310 - Farrula, Belford Roxo - RJ",
        "status": "Tentativa de entrega falha",
        "data_postagem": "2026-11-26T08:00:00",
        "previsao_entrega": "2026-11-28T18:00:00",
        "data_entrega_real": null,
        "transportadora": "Total Express",
        "peso_kg": 2.3,
        "valor_frete": 21.75,
        "observacoes": "Destinatário ausente na 1ª tentativa. Nova tentativa programada."
      },
      {
        "id_pedido": "PED-9045",
        "cliente": "Juliana Almeida",
        "endereco": "Rua Barão de Tinguá, 412 - Centro, Nova Iguaçu - RJ",
        "status": "Cancelado",
        "data_postagem": "2026-11-27T14:10:00",
        "previsao_entrega": "2026-11-29T18:00:00",
        "data_entrega_real": null,
        "transportadora": "Azul Cargo",
        "peso_kg": 8.0,
        "valor_frete": 54.00,
        "observacoes": "Cancelamento solicitado pelo remetente antes da saída para entrega."
      },
      {
        "id_pedido": "PED-9046",
        "cliente": "Lucas Pereira",
        "endereco": "Rua Dona Clara, 78 - Heliópolis, Belford Roxo - RJ",
        "status": "Entregue com avaria",
        "data_postagem": "2026-11-24T10:05:00",
        "previsao_entrega": "2026-11-26T18:00:00",
        "data_entrega_real": "2026-11-26T17:50:00",
        "transportadora": "Loggi Express",
        "peso_kg": 3.1,
        "valor_frete": 27.40,
        "observacoes": "Embalagem externa amassada; cliente assinou ressalva no recebimento."
      }
    ]
    }
    <vibe>quero você analise os grupos seja direto e objetivo</vibe>
    [code]:tabela; concordancia local com bank=bd.txt
