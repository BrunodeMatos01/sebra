# Meta: 1 cliente pagante por dia vindo da busca orgânica

É uma meta de negócio, não uma previsão. Os números abaixo são **hipotéticos** até existirem 2 a 3 meses de dados medidos.

## Como medir (a partir desta versão do site)

- **Lead orgânico:** contato cuja mensagem no WhatsApp traz "Encontrei vocês pelo Google" / "Encontrei vocês numa pesquisa", ou cujo formulário traz "Como encontrou a Sebra: Google (busca)". No GA4, `generate_lead` e `whatsapp_click` com `lead_source` = "Google (busca)".
- **Cliente orgânico:** cliente novo pagante cujo primeiro contato foi um lead orgânico, registrado no CRM ou na planilha de vendas. O CRM é a fonte de verdade; o GA4 só mostra o topo do funil.
- **Limitação:** quem chega pelo Google, sai e volta depois digitando o endereço aparece como "Direto". O número orgânico será, portanto, um piso.

## Fórmula

Clientes por dia = sessões orgânicas × (visitante → lead) × (lead → qualificado) × (qualificado → cliente)

## Cenários (taxas hipotéticas, substituir pelas medidas)

| Cenário | Visitante→lead | Lead→qualificado | Qualificado→cliente | Sessões orgânicas/dia para 1 cliente |
|---|---|---|---|---|
| Conservador | 1,5% | 30% | 15% | ≈ 1.480 |
| Base | 2,5% | 35% | 20% | ≈ 570 |
| Ambicioso | 4% | 40% | 25% | ≈ 250 |

Conta do cenário base: 1 ÷ (0,025 × 0,35 × 0,20) ≈ 571 sessões por dia, cerca de 17 mil por mês.

## O que acompanhar todo mês

1. Sessões orgânicas (GA4, canal Organic Search).
2. Leads orgânicos (GA4 `generate_lead` + `whatsapp_click` com `lead_source` de busca).
3. Leads qualificados e demonstrações (CRM).
4. Clientes novos com origem orgânica (CRM).
5. As 10 páginas de entrada que mais geram leads orgânicos (`landing_page`).
