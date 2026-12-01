# Sebra · Crescimento orgânico · resumo e roadmap

Atualizado em 01/12/2026. Base: o brief `SEBRA_SEO_GROWTH_MASTER_BRIEF_V2.md`, o histórico do Git deste repositório e o código da plataforma (só leitura).

Legenda: **Fato** (verificado, com fonte) · **Hipótese** (plausível, sem prova) · **Recomendação** · **Dado indisponível**.

## 1. Situação em uma página

- **Fato:** o site é Astro 7 estático, publicado manualmente na Hostinger (zip em `public_html`). O brief foi escrito pensando em Next.js; as recomendações de Next.js não se aplicam.
- **Fato:** já existem sitemap com data real de alteração, robots, canonical, breadcrumbs, FAQPage, Organization, SoftwareApplication, Open Graph por guia, 14 guias, RSS e llms.txt. Search Console, Bing, GA4 (G-34KREP915N), Clarity e Pixel estão ligados.
- **Fato:** houve três versões do site (detalhe em `02-historico-e-urls.md`). A que o responsável lembra como a que "trazia clientes" é provavelmente a de junho a agosto de 2026.
- **Fato:** essa versão enviava **uma cópia de cada formulário por e-mail** (EmailJS). Na versão de novembro a cópia estava desligada, então o lead se perdia se a pessoa não tocasse em enviar no WhatsApp. **Corrigido nesta etapa.**
- **Fato:** o GA4 antigo era outro (`G-JTFWMLLGE3`). O histórico de visitas e de contatos anterior a novembro só existe nessa propriedade.
- **Fato:** o WhatsApp comercial mudou de `(47) 98852-5262` / `(47) 99231-1087` para `(47) 99720-2716`.
- **Dado indisponível:** consultas do Search Console (a propriedade de domínio é recente), leads por origem e vendas no CRM. Sem eles não dá para provar quais páginas geravam clientes.

## 2. O que foi implementado nesta etapa

| # | Mudança | Por quê | Arquivos |
|---|---|---|---|
| 1 | Cópia de cada formulário por e-mail ligada de novo (`emailBackup: true`) | Era o comportamento da versão antiga; evita perder o lead que não envia o WhatsApp | `src/data/site.ts`, `src/pages/privacidade.astro` |
| 2 | Origem do lead: o site guarda nesta sessão como a pessoa chegou (Google, Bing, rede social, IA, anúncio, UTM) e a página de entrada | Permite contar no WhatsApp/CRM quantos **clientes** vieram da busca orgânica, que é a meta do brief | `src/layouts/Base.astro`, `src/components/LeadForm.astro` |
| 3 | A mensagem pronta do WhatsApp ganha uma frase natural ("Encontrei vocês pelo Google.") e o formulário ganha a linha "Como encontrou a Sebra" | O vendedor vê a origem sem precisar perguntar | idem |
| 4 | GA4: `lead_source` e `landing_page` nos eventos `generate_lead` e `whatsapp_click`, mais os eventos `form_start` e `tool_use` | Funil medido por canal e por página de entrada, sem dado pessoal | idem + ferramentas |
| 5 | Ferramentas gratuitas: `/ferramentas/`, calculadora de markup e preço de venda (com produto importado em dólar) e calculadora de ponto de equilíbrio | Atraem empresários com intenção de gestão e levam para Importadoras e Financeiro | `src/pages/ferramentas/*`, `src/styles/calc.css` |
| 6 | Links internos para as ferramentas: menu Empresa, rodapé, sitemap, llms.txt, guias de preço e de DRE, página de Importadoras | Rastreamento e relevância | `nav.ts`, `Footer.astro`, `sitemap.xml.ts`, `llms.txt.ts`, 2 guias, `segmentos/[slug].astro` |

Cálculos conferidos à mão e no navegador (exemplos nas próprias páginas). Build com 16 de 16 na auditoria e sem links quebrados.

**Para desfazer:** cada item é independente. O e-mail desliga com `emailBackup: false`; a origem do lead fica toda no bloco "Origem da visita" do `Base.astro`.

## 3. O que depende de você (acessos e dados)

1. **GA4 antigo `G-JTFWMLLGE3`:** abrir em Relatórios › Aquisição › Páginas de destino, de jun a nov/2026, e exportar. É a única prova de quais páginas antigas traziam contatos.
2. **EmailJS:** entrar na conta do site antigo e confirmar que o serviço `service_20obt8c` e o template `template_e00usba` ainda existem e entregam em `atendimento.sebra@gmail.com`. Depois, enviar **um** formulário de teste pelo site no ar.
3. **GA4 atual:** em Administrador › Definições personalizadas, criar as dimensões de evento `lead_source` e `landing_page`. Marcar `generate_lead` como evento principal (já feito) e acompanhar `form_start` e `tool_use`.
4. **CRM / planilha de vendas:** registrar para cada cliente fechado a linha "Como encontrou a Sebra" que agora chega no WhatsApp. É a fonte de verdade da meta de 1 cliente por dia.
5. **Google Keyword Planner** (precisa de conta Google Ads, sem gastar): preencher a coluna de volume em `05-palavras-chave.csv`.
6. **Search Console:** daqui a 4 a 6 semanas, exportar Consultas e Páginas para priorizar as páginas entre as posições 5 e 20.

## 4. Backlog priorizado

| Prioridade | Item | Esforço | Status |
|---|---|---|---|
| P0 | Cópia do lead por e-mail | baixo | feito, falta testar no ar (item 3.2) |
| P0 | Origem do lead no WhatsApp e no GA4 | baixo | feito |
| P0 | Recuperar dados do GA4 antigo | baixo | depende de você |
| P1 | Ferramentas gratuitas (markup e ponto de equilíbrio) | médio | feito |
| P1 | Página "ERP para distribuidoras", se o produto atende bem (cotação, estoque, NF-e com ST, preço por markup) | médio | validar com vendas |
| P1 | Guia "Como calcular o preço de produto importado" ligado à calculadora e a Importadoras | médio | pendente |
| P1 | Teste A/B do texto do botão principal: "Falar com um especialista" × "Agendar demonstração" (a versão antiga usava demonstração) | baixo | pendente, rodar só com volume suficiente |
| P2 | Página "Sistema com IA para atendimento no WhatsApp", que era o posicionamento da 1ª versão; só se o módulo de atendimento estiver maduro | médio | validar |
| P2 | Calculadora de margem de lucro e simulador de fluxo de caixa | médio | pendente |
| P2 | Comparativo "ERP x planilha" (critérios explícitos, sem citar concorrente) | médio | pendente |
| P2 | Perfil da Empresa no Google (Blumenau) | baixo | depende de você |
| P3 | Parcerias com escritórios de contabilidade para links e indicações | alto | pendente |
| P3 | Rotina mensal: exportar GSC e GA4, revisar páginas 5–20 e CTR baixo | baixo | começar em jan/2027 |

## 5. Roadmap de 90 dias

- **Dias 1–15:** subir esta versão, testar o e-mail do lead, criar as dimensões no GA4, exportar o GA4 antigo, começar a anotar a origem de cada cliente.
- **Dias 16–45:** preencher volumes no Keyword Planner, escrever o guia de preço de importado, decidir a página de distribuidoras, primeira leitura do Search Console.
- **Dias 46–90:** otimizar títulos e descrições das páginas com impressão e CTR baixo, nova calculadora, teste do texto do botão, primeiros contatos com contadores.

O que **não** foi feito, de propósito: instalar plugins de SEO de terceiros, contratar Ahrefs/Semrush/DataForSEO, usar APIs com credenciais, publicar conteúdo em massa. Todos dependem de aprovação e de custo.
