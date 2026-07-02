# Workflow — Triagem por Tese

## Passo 1 — Enquadrar o caso
Réu-tipo + fato-tipo → buscar em `lib/teses-por-reu.md`. Existe tese testada? Qual o `status_vigencia`?

## Passo 2 — Kit probatório mínimo (por fato-tipo)
| Fato | Kit mínimo |
|---|---|
| Negativação indevida | Extrato dos cadastros de proteção (todos), prova de inexistência/quitação da dívida, protocolos |
| Fraude bancária/PIX | BO, extratos, protocolo de contestação no banco, prints |
| Voo (atraso/cancelamento/extravio) | Bilhete, cartão de embarque, comprovantes de gastos, RIB (bagagem), prints do aviso |
| Plano de saúde (recusa) | Pedido médico com justificativa, negativa POR ESCRITO (exigir!), contrato, protocolos |
| Cobrança indevida/serviço não contratado | Faturas, gravações solicitadas, protocolos |

Sem o kit mínimo → **completar antes de ajuizar** (a pressa do lote não paga a improcedência).

## Passo 3 — Testar defesas previsíveis do réu
Culpa exclusiva do consumidor (fraude com senha) · Súm. 385 (negativação preexistente legítima — CONFERIR SEMPRE) · excludentes de aviação (conferir diálogo CDC × Código Brasileiro de Aeronáutica/convenções conforme tese vigente — dano moral segue CDC) · exclusão contratual expressa × abusividade (plano de saúde: rol e Lei 14.454/2022).

## Passo 4 — Ficha de triagem
`{"event":"triagem","payload":{"reu_tipo":"banco","tese":"fraude-pix-responsabilidade-objetiva","vigencia":"verde","kit":"completo","rito":"jec","dano_moral_faixa":"5-10k"}}`
