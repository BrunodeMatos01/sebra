# Playbook: site que traz cliente (SEO, captação, medição e segurança)

> **Para o chat que vai receber este documento:** isto é o resumo do que foi feito e aprendido no site de outra empresa do mesmo dono (um ERP B2B, site em Astro hospedado na Hostinger). Use como base de conhecimento e checklist para o novo site. Adapte ao produto e à empresa nova, sem copiar textos, números ou funcionalidades. Antes de mexer em qualquer coisa, leia a seção 1, que descreve como o dono gosta de trabalhar.

---

## 1. Como o dono trabalha (respeitar sempre)

- **Commits:** não faça commit nem push. Avise que está pronto que ele mesmo faz.
- **Outros projetos:** se houver o código do produto ou de outra plataforma, ele é **só leitura**. Pode estudar, mas não pode alterar nada.
- **Nada de prometer o que o produto não tem.** Toda funcionalidade, integração ou número citado no site precisa ser conferido no produto ou no código. Na dúvida, não coloque.
- **Visual "limpo":** quando ele pede limpeza, quer **menos texto dentro das páginas** (título e uma linha curta, poucos tópicos, listas longas recolhidas). Nunca remova seções, itens de menu, formulário ou botões sem ele pedir. Já houve uma vez em que a estrutura foi cortada demais e ele pediu para voltar tudo.
- **Visual "fino":** títulos em peso médio (600), ícones pequenos (34–38px), cards baixos, bordas de 1px, sombras leves, números em faixa com divisórias, sem caixas grandes. Ele chama elementos grandes de "gordos".
- **Texto:** frases corridas, com vírgula ("Sim, o sistema faz X, Y e Z"). Ele acha feio texto picado em frases curtas com ponto. Nada de travessão.
- **Pouca leitura:** respostas e relatórios diretos. Ninguém gosta de ler muito.
- **Dados pessoais e de segurança:** não publique o nome do titular do CNPJ, e-mail ou telefone pessoal. Não publique detalhes técnicos de segurança, como algoritmos ou nomes de mecanismos; "criptografia" basta.
- **Confira no navegador antes de dizer que está pronto**, em computador e celular, e com prints quando for visual.

---

## 2. Ordem de trabalho que funcionou

1. **Estudar o site atual e o histórico do Git, só lendo:** versões antigas, URLs que existiam, textos e botões, como o formulário funcionava e quais IDs de analytics eram usados.
2. **Inventário real do produto:** quais funcionalidades existem de verdade, conferidas no código.
3. **Segurança e base técnica** (seções 4 e 5).
4. **Medição** (seção 6): sem isso não dá para saber se vem cliente.
5. **Captação** (seção 7): formulário, WhatsApp, origem do lead.
6. **Conteúdo e páginas de entrada** (seção 8): segmentos, módulos, guias e ferramentas gratuitas.
7. **Gerar o pacote, publicar, limpar o cache e conferir no ar** (seção 9).

---

## 3. Achados que valem para qualquer site

- **O site antigo pode ter algo que convertia.** No caso anterior, o site antigo mandava **uma cópia de cada formulário por e-mail** (EmailJS) e o novo tinha desligado isso: quem preenchia e não tocava em enviar no WhatsApp virava lead perdido. Sempre confira como o lead chegava antes.
- **O analytics antigo pode ser outra propriedade.** O histórico de visitas fica nela. Anote o ID antigo e peça a exportação de Aquisição › Páginas de destino.
- **Página removida continua no Google** por semanas, inclusive na "Visão geral da IA". Resolva com 410 no servidor e com a ferramenta **Remoções** do Search Console.
- **Cache de CDN da hospedagem** (Hostinger): depois de subir, sempre limpe o cache. Isso já causou "sitemap não encontrado" no Google.

---

## 4. Segurança do site (estático)

Cabeçalhos no servidor (`.htaccess`):
- HTTPS obrigatório e endereço sem www (301).
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`. Antes, confirme que **todos** os subdomínios têm HTTPS.
- **CSP rígida**: scripts embutidos liberados por hash sha256 calculado no build; `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`, `script-src-attr 'none'`. Domínios externos só das ferramentas realmente ligadas.
- `X-Frame-Options DENY`, `X-Content-Type-Options nosniff`, `Referrer-Policy strict-origin-when-cross-origin`, `Permissions-Policy` desligando tudo que o site não usa, `Cross-Origin-Opener-Policy`.
- Firewall leve: bloquear sondagens na URL (XSS, SQL, travessia de pastas, `etc/passwd`, `${jndi:`), ferramentas de ataque conhecidas pelo User-Agent, caminhos como `wp-admin`, `.env`, `.git`, `phpmyadmin`, extensões perigosas, e métodos além de GET/HEAD/OPTIONS.
- `/.well-known/security.txt` publicado.
- No build: `npm audit --omit=dev --audit-level=high`, auditoria automática (segredos expostos, source maps, `http://`, `rel=noopener`, eventos inline, `eval`/`innerHTML`, hash de cada script na CSP) e verificador de links quebrados. Se algo falhar, o build para.
- Dependabot no GitHub. **Repositório privado.**

---

## 5. SEO técnico (checklist)

- `title` único (até ~60 caracteres) e `description` (até ~155) por página, com as palavras que o cliente busca.
- Um H1 por página, com hierarquia de títulos coerente.
- Canonical, `robots.txt`, **sitemap gerado no build** com `lastmod` igual à data do último commit do arquivo (o Google ignora datas que mudam a cada build).
- Dados estruturados em JSON-LD: Organization (com CNPJ e endereço), WebSite, BreadcrumbList, FAQPage nas páginas com perguntas, Article nos guias, SoftwareApplication só com preço real. Ferramentas gratuitas: WebApplication com `isAccessibleForFree`.
- Open Graph com imagem por página (geradas no build).
- URLs antigas: **301** para a página equivalente; **410** para o que saiu de vez. Nunca mande tudo para a home e evite cadeias de redirecionamento.
- 404 próprio, `lang="pt-BR"`, imagens com `alt`, fontes locais com preload.
- `llms.txt` e RSS dos guias (opcionais e baratos).

---

## 6. Medição (configurar logo no começo)

| Ferramenta | Para que serve | Como ligar |
|---|---|---|
| **Google Search Console** | Em que buscas o site aparece, cliques, indexação | Propriedade de **domínio**, verificada por registro TXT no DNS. Enviar `sitemap.xml`. |
| **Google Analytics 4** | Visitas, origem e eventos de contato | Usar a conta certa da empresa (já houve ID de outro site por engano). Retenção de 14 meses. Vincular ao Search Console. |
| **Bing Webmaster** | Busca do Bing e do Copilot | Importar do Search Console ou usar a meta tag. Enviar o sitemap. |
| **Microsoft Clarity** | Mapa de calor e gravação de sessões | Vincular ao GA4. |
| **Meta Pixel** | Anúncios no Instagram e Facebook | Eventos PageView, Contact (clique no WhatsApp) e Lead (formulário). Verificar o domínio na Meta por TXT. |
| **Google Ads** | Só quando houver anúncio | Deixar o código pronto e desligado. |

**LGPD:** Google Consent Mode v2 com tudo negado por padrão, banner com "Aceitar" e "Recusar", e Clarity e Pixel carregando só depois do aceite. Link para reabrir o banner no rodapé. Política de privacidade citando cada serviço (WhatsApp, EmailJS, analytics).

**Eventos no GA4:**
- `generate_lead` (formulário enviado) e `whatsapp_click`: marcar os dois com **estrela** (evento principal).
- `form_start`, `instagram_click`, `lead_modal_open` e `tool_use` (uso de calculadora).
- Parâmetros `lead_source` e `landing_page`. Criar no GA4 duas **dimensões personalizadas** de escopo Evento: "Origem do lead" → `lead_source` e "Página de entrada" → `landing_page`. O parâmetro precisa ser digitado à mão, porque não aparece na lista até haver dados.
- Nunca enviar dado pessoal (nome, telefone) para o GA4.

---

## 7. Captação de leads

- **WhatsApp com mensagem pronta** e contextual em cada página ("Olá! Quero ver o módulo X…"), mais um botão flutuante só com o ícone.
- **Formulário que monta a mensagem e abre o WhatsApp**, com:
  - máscara de telefone e CNPJ;
  - campos de qualificação (ramo, o que quer resolver, plano);
  - **cópia por e-mail** (EmailJS) para não perder o lead.
- **Origem do lead, sem cookie de terceiro:** na primeira página da sessão, guardar em `sessionStorage` o canal (Google, Bing, rede social, assistente de IA, anúncio, UTM) e a página de entrada.
  - No clique do WhatsApp, acrescentar uma frase natural ao fim da mensagem: "Encontrei vocês pelo Google."
  - No formulário, incluir a linha "Como encontrou: Google (busca)".
  - Usar `encodeURIComponent`, para os espaços virarem `%20` e não `+`.

  Assim o vendedor sabe quais **clientes** vieram da busca orgânica. O CRM ou a planilha de vendas é a fonte de verdade.
- **Meta de clientes por dia:** clientes = sessões orgânicas × (visita→lead) × (lead→qualificado) × (qualificado→cliente). Use taxas medidas, não chutadas. Exemplo hipotético: 2,5% × 35% × 20% dá cerca de 570 sessões orgânicas por dia para 1 cliente por dia.

---

## 8. Conteúdo e páginas de entrada

- **Página por segmento atendido de verdade**, com dores, funcionalidades reais, perguntas frequentes próprias e tela de demonstração. Não faça páginas iguais trocando só o nome do segmento. Segmento que a empresa não atende não entra.
- **Página por módulo**, com as funções agrupadas: o primeiro grupo aberto e os outros abrindo no clique.
- **Guias** (informativos) com perguntas frequentes, links para as páginas comerciais e CTA. Qualidade antes de quantidade; meta de 2 a 3 por mês.
- **Ferramentas gratuitas:** ímã de busca e de lead.
  - No caso anterior: calculadora de markup e preço de venda (com produto importado: custo na moeda × cotação × (1 + importação e frete%)) e calculadora de ponto de equilíbrio.
  - Regras:
    - fórmulas testadas com casos-limite;
    - antes de digitar, mostrar um exemplo;
    - depois que a pessoa começa a digitar, campo vazio vale zero;
    - aceitar vírgula e ponto;
    - explicação da fórmula e exemplo na página;
    - funcionar bem no celular.
  - **Deixar visível:** item no menu do topo, faixa na home e, na página de ferramentas, a calculadora já funcionando com um botão "Entender como funciona". Escondida num submenu, ninguém acha.
  - Na chamada para o produto, só cite o que o produto faz de verdade.
- **Palavras-chave:** agrupar por intenção, uma página por grupo, preferindo termos específicos de alta intenção ("sistema para importadora com custo em dólar") a termos genéricos ("ERP"). O volume vem do Keyword Planner; nunca invente.
- **Expectativa honesta:** a parte técnica fica pronta em dias; ranquear leva de 3 a 6 meses. O que mais pesa depois disso é **autoridade** (links de parceiros, contadores, associações), **constância de conteúdo** e o **Perfil da Empresa no Google**.

---

## 9. Publicação (Hostinger, site estático)

1. Build completo: `npm run build`, que roda auditoria, build, cálculo da CSP, auditoria de segurança e verificação de links.
2. Gerar o zip **com o `tar.exe` do Windows**; o `tar` do Git Bash gera um arquivo que não é zip. Rode de dentro de `dist`:

   ```
   C:\Windows\System32\tar.exe -a -c -f "C:\Users\...\Desktop\site.zip" * .htaccess .well-known
   ```
3. Na Hostinger: extrair em `public_html`, substituindo os arquivos.
4. **Limpar o cache da CDN** no painel.
5. Conferir no ar: página inicial, sitemap, uma página nova, cabeçalhos de segurança, e o formulário enviando WhatsApp e e-mail.

---

## 10. Armadilhas já vividas

- Testar o site com outro User-Agent (simulando robô) atrás da CDN da Hostinger dá 403 ou 429. Não serve como teste.
- Rodar só `astro build` deixa o marcador da CSP sem substituir. Sempre use o build completo e reinicie o servidor local depois, porque os hashes mudam.
- Arquivos com quebra de linha do Windows (CRLF) quebram buscas por `\n` em scripts de edição. Normalize antes.
- Ao adicionar um item ao menu, confira a largura em 1920, 1440, 1366, 1280 e 1200px. O menu estourou e cortou o botão do WhatsApp.
- Renomear um item do menu pode quebrar o rodapé, se o rodapé procura a coluna pelo nome.
- Não mexa nos ativos da Meta (pixel, catálogo, conversões) sem pedir. O dono prefere não mudar o que já funciona.
