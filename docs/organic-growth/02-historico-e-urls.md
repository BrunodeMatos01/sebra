# Histórico das versões do site e mapa de URLs

Fonte: `git log` e `git show` deste repositório (somente leitura), 01/12/2026.

## Versões

| Versão | Commits | Stack | Posicionamento (H1 / title) | Conversão |
|---|---|---|---|---|
| 1ª (jun/2026) | `05c364d` a `57fb1bd` (09–10/06) | HTML estático (`index.html` + CSS/JS) | Title: "Sistema completo com IA para atendimento e gestão comercial". H1: "Sua empresa atendendo melhor, vendendo mais e decidindo com dados." | Botões "Agende sua demonstração" e formulário "Solicitar demonstração" |
| 2ª (jun–ago/2026) | `b7603f1` "Novo site" (20/06) a `62209e4` (23/08) | Astro | H1: "A empresa inteira num só lugar, com inteligência artificial" | "Agende uma demonstração", formulário com cópia por e-mail (EmailJS), 2 números de WhatsApp, GA `G-JTFWMLLGE3` |
| 3ª (nov/2026) | `61f5443` (17/11) em diante | Astro | H1: "Sistema de licitação e ERP para a sua empresa crescer." | WhatsApp único, formulário que abre o WhatsApp, GA `G-34KREP915N` |

**Hipótese:** a versão que "trazia clientes" é a 2ª, que ficou mais tempo no ar (jun–nov). Para confirmar, é preciso o GA4 `G-JTFWMLLGE3` (páginas de destino e eventos) ou o histórico de contatos do e-mail comercial.

## Elementos antigos e decisão

| Elemento | Versão antiga | Versão atual | Decisão |
|---|---|---|---|
| Cópia do formulário por e-mail | Ligada (EmailJS) | Estava desligada | **Recuperado** (`emailBackup: true`) |
| CTA "Agende uma demonstração" | Botão principal | "Falar com um especialista" | **Testar** (A/B quando houver volume) |
| Posicionamento IA no atendimento | Tema central da 1ª versão | Módulo `/solucoes/atendimento/` | **Adaptar** se o módulo estiver maduro |
| Segmentos varejo, indústria, construção, salão | Páginas próprias | Removidos por decisão do responsável | **Não recuperar** (redirect ou 410) |
| Página de IA `/solucoes/ia/` | Existia | Virou Atendimento | Preservada via 301 |
| GA antigo | `G-JTFWMLLGE3` | `G-34KREP915N` | **Exportar o histórico** |

## Mapa de URLs antigas

| URL antiga | Destino atual | Tipo | Onde está |
|---|---|---|---|
| `/segmentos/licitacoes/` | `/licitacoes/` | 301 | `.htaccess` e `astro.config.mjs` |
| `/solucoes/ia/` | `/solucoes/atendimento/` | 301 | idem |
| `/solucoes/rh/` | removida | 410 | `.htaccess` |
| `/segmentos/distribuidor/` | `/segmentos/importadoras/` | 301 | idem |
| `/segmentos/construcao/`, `/salao/`, `/eventos/` | `/segmentos/servicos/` | 301 | idem |
| `/segmentos/varejo/`, `/segmentos/industria/` | removidas | 410 | `.htaccess` |
| `/blog/` | `/guias/` | 301 | `.htaccess` |
| Âncoras da 1ª versão (`#contato`, `#produto`…) | `/` | sem ação | página única, mesmo endereço |

Sem cadeias de redirecionamento: todos apontam direto para o destino final. Se o Search Console mostrar outra URL antiga com cliques, ela entra nesta tabela.
