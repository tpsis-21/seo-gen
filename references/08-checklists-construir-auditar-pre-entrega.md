# 08 — Checklists: construir, auditar e pré-entrega

Aprendizado sintetizado de @danielsocrates.seo, organizado para uso prático em construção e auditoria de sites. Fonte principal: 412 publicações analisadas entre 21/11/2025 e 07/12/2026, mais o método da SEO Genome (Diagnóstico, Plano, Execução, Medição).

## Como usar estes checklists

- **Decisão: checklist passa / não passa + nota de 0 a 100.** Cada item é Passou, Falhou ou Não se aplica. A nota acompanha o checklist, para você ir acompanhando a evolução durante a construção e na auditoria.
- **Como calcular a nota:** Nota = (itens que passaram ÷ itens aplicáveis) × 100, arredondada para número inteiro. Itens "Não se aplica" não entram na conta. Calcule a nota geral e também uma nota por pilar, para ver onde está o ponto fraco.
- **Faixas de referência (a interpretação final é sua):** 90–100 excelente; 80–89 bom / satisfatório para a maioria dos sites; 70–79 precisa melhorar; abaixo de 70 não recomendado entregar sem um motivo claro seu. Um site com 80 ou 90 pode ter bom desempenho mesmo sem tirar 100, e nem sempre dá para sanar todos os pontos.
- **Itens obrigatórios:** mesmo com nota alta, liste sempre primeiro os itens obrigatórios que falharam. A nota não esconde uma falha obrigatória. A decisão final de entregar ou não é sua, com base na nota + na lista de obrigatórios pendentes.
- **Acompanhamento:** registre a nota em cada etapa — Diagnóstico (linha de base), durante a construção, pré-entrega e pós-correção — e compare a evolução.

| Etapa | Data | Nota geral | Técnico | Entidade / GEO | Conteúdo | Local | Itens obrigatórios pendentes |
|---|---|---|---|---|---|---|---|
| Diagnóstico |  |  |  |  |  |  |  |
| Durante a construção |  |  |  |  |  |  |  |
| Pré-entrega |  |  |  |  |  |  |  |
| Pós-correção |  |  |  |  |  |  |  |
- **Dois modos, um mesmo método:** construir do zero e auditar um site existente usam os mesmos pilares; muda só a ordem de entrada.
- **Todos os tipos de site:** os pilares são modulares. O bloco de SEO local só entra quando há endereço ou área de atendimento; o bloco de e-commerce só quando há loja; o bloco de blog só quando há conteúdo editorial.
- **Priorize por impacto:** antes de corrigir qualquer coisa, pergunte se o erro está numa página que traz cliente. O mesmo título duplicado é urgente na página de vendas e ignorável numa tag velha.
- **Regra de ouro da poda:** para cada página, decida manter, melhorar, consolidar ou remover. Se ela não souber responder por que existe, é uma das duas últimas.

Os 10 ajustes que a SEO Genome diz que mais trouxeram cliente, no aniversário de 1 ano da empresa: entidade (title e meta, página por serviço, Perfil da Empresa); experiência (WhatsApp acima da dobra); técnico (indexação e Core Web Vitals); autoridade (menções da marca no nicho); IA (Schema, respostas diretas e tráfego vindo do ChatGPT). Cada ajuste tem KPI de referência, onde medir e a meta.

Fonte: https://www.instagram.com/p/DecF_phHPqJ/

---

## (a) Construir site do zero

Use nesta ordem. Nada disso garante primeira posição — mas sem isso, você nem entra na disputa.

### A1. Antes de escrever uma linha

- [ ] **Obrigatório.** Entidade definida: quem é, o que faz, para quem, onde atende, por que confiar.
- [ ] **Obrigatório.** Casa oficial definida: um endereço canônico para onde todos os perfis apontam.
- [ ] **Obrigatório.** Intenção mapeada antes do texto: autocomplete, People Also Ask, AnswerThePublic, Trends e Keyword Gap do concorrente.
- [ ] Mapa busca → página montado antes da arquitetura (ex.: Planejador de palavras-chave, serviços em rodadas de até 10): uma página por necessidade, variações sinônimas agrupadas na mesma página, busca volumosa fora da oferta cortada.
- [ ] Mapa completo do assunto montado antes de escrever (autoridade tópica primeiro): tema e todos os galhos, inclusive os sem volume; links internos dentro do texto, no máximo ~15 por página.
- [ ] **Obrigatório.** Arquitetura por tema e intenção: pilar + satélites + links internos (silos), sem canibalização.
- [ ] **Obrigatório.** Uma página por intenção; cada pergunta diferente que merece resposta própria vira página ou seção citável.
- [ ] Nome, endereço e telefone idênticos aos do Perfil da Empresa, em todos os lugares.
- [ ] Autor real definido, com bio, credenciais e Schema Person.

### A2. Estrutura técnica de lançamento (as 20 coisas)

Fonte: https://www.instagram.com/p/Debu6ovFCnU/

- [ ] **Obrigatório.** Título único em cada página.
- [ ] **Obrigatório.** Meta description em cada página.
- [ ] **Obrigatório.** Um H1 só por página; H2/H3 com hierarquia que conta uma história.
- [ ] **Obrigatório.** URLs curtas e com palavras, sem números aleatórios.
- [ ] **Obrigatório.** Sitemap.xml.
- [ ] **Obrigatório.** Robots.txt.
- [ ] **Obrigatório.** Tag canonical.
- [ ] **Obrigatório.** Dados estruturados do negócio (Schema LocalBusiness ou Organization).
- [ ] **Obrigatório.** Open Graph, para o link aparecer bonito no WhatsApp.
- [ ] Favicon.
- [ ] Texto alternativo em todas as imagens.
- [ ] Imagens em WebP e comprimidas, com lazy loading.
- [ ] Página 404 que leva o cliente de volta.
- [ ] Redirecionamento 301 de http para https.
- [ ] Versão com e sem www apontando para o mesmo lugar.
- [ ] Links internos entre as páginas.
- [ ] Página Sobre dizendo quem está por trás do negócio.
- [ ] Tag do Search Console e do Google Analytics instaladas.
- [ ] **Obrigatório.** O Google consegue entrar e ler o site (teste em 10 segundos).
- [ ] Código-fonte contém o texto principal (Ctrl+F numa frase própria) — site que só monta o texto no navegador chega em branco para ChatGPT/Claude; página pronta no servidor.
- [ ] Âncoras internas com o nome do serviço, nunca "clique aqui"; Schema LocalBusiness com `sameAs` para os perfis oficiais.
- [ ] Conversão e confiança no lançamento (lista de 20 coisas de 18/12/2026, itens ainda não cobertos acima): CTA acima da dobra e CTA fixo no celular; página de obrigado após o envio do formulário; breadcrumbs nas páginas internas; cases com resultado e avaliações reais visíveis; prazo de resposta declarado; mapa e como chegar quando houver endereço; foto real da equipe. O restante da lista (404 personalizada, links internos, FAQ, robots.txt, título único, meta description, imagem de compartilhamento, alt text, schema local, privacidade, Analytics) já está nos itens acima e em A3/A4.

### A3. Conteúdo citável desde o dia 1

- [ ] **Obrigatório.** Resposta direta no primeiro parágrafo, com nome, o que faz, para quem e preço na mesma frase.
- [ ] Pergunta no título; resposta nas duas primeiras linhas; cada pergunta parecida vira tópico; cada dúvida diferente vira página própria.
- [ ] FAQ com perguntas reais do cliente, com Schema FAQPage em JSON-LD validado.
- [ ] As 10 perguntas que mais chegam no WhatsApp respondidas no site, resposta na primeira frase e declarando o que a empresa não faz (para o Reclame Aqui não responder pela empresa na IA)?
- [ ] Tabela comparativa em HTML nas páginas de decisão (“melhor X para Y”, “vale a pena”, “X ou Z”).
- [ ] Preço ou faixa de preço visível — “entre em contato para saber o valor” não dá nada para a IA recomendar.
- [ ] CTA e prova social no topo da página citada.
- [ ] Busca interna do site tratada como vitrine.

### A4. Entidade e GEO desde o dia 1

- [ ] **Obrigatório.** Schema Organization / LocalBusiness emitido e validado no Rich Results Test.
- [ ] Página Sobre com ligações reais: o que fundou, com quem trabalha, o que publicou.
- [ ] Cadastros consistentes: Perfil da Empresa, Bing Places (importado do Google em 1 clique), Apple Business, Reclame Aqui, LinkedIn e Instagram profissional.
- [ ] Business cadastrado no ChatGPT (chatgpt.com/business-hub), com DNS e identidade confirmados; catálogo conectado se vende produto, sem esperar garantia de recomendação.
- [ ] GPTBot, OAI-SearchBot (busca do ChatGPT) e crawlers de IA liberados; HTML que não depende de JavaScript; sitemap e llms.txt — lembrando que a busca do Google ignora o llms.txt.
- [ ] Botão de fonte preferencial do Google instalado.
- [ ] Instagram com a opção de aparecer em resultados de busca ligada; primeiros 125 caracteres da legenda com o que o cliente digitaria.
- [ ] Compartilhamento automático do Instagram para a página do Facebook ligado na Central de Contas; legenda abre com a busca exata do cliente e traz a transcrição da fala do vídeo, para o Facebook espelhado também ser indexado e citado.

### A5. Local (só se houver endereço ou área de atendimento)

- [ ] Perfil da Empresa criado e verificado.
- [ ] Categoria principal correta + secundárias.
- [ ] Primeiras 250 letras claras.
- [ ] Cada serviço com descrição de 300–500 caracteres (cidade, bairros, serviço, problema que resolve).
- [ ] Fotos com geotag e metadados (GeoImgr).
- [ ] WhatsApp ativado na busca, se disponível; telefone atendido.
- [ ] Áreas de cobertura cadastradas no Perfil (até 20); nenhuma lista de cidades/bairros no rodapé do site.
- [ ] Se houver promoção: oferta no Perfil espelhada numa seção própria do site, link de resgate para essa seção (não para a home), datas acompanhadas; setor regulamentado sem falar do produto no post.
- [ ] Rotina de post no Perfil definida: pelo menos 1 por semana (atualização, oferta ou evento; post arquiva depois de 6 meses), botão apontando para a página do serviço no site, não para a home.

### A6. Antes de publicar

- [ ] **Obrigatório.** Todo texto gerado com IA passou por revisão humana, checagem de fatos e voz própria.
- [ ] **Obrigatório.** Nenhum autor inventado: foto, nome e formação reais.
- [ ] **Obrigatório.** Nenhuma página repetida em massa por IA, uma por bairro ou palavra, sem revisão.
- [ ] Search Console: propriedade criada, sitemap enviado, páginas importantes indexadas.
- [ ] Bing Webmaster Tools criado e site importado do Search Console.
- [ ] Linha de base registrada: impressões, cliques, posição média e citações antes do lançamento.

---

## (b) Auditar site existente para ajustar / melhorar

Comece pelo diagnóstico, não pelo conteúdo. A maioria dos sites não tem problema de conteúdo. Tem problema de rastreamento — e o Google já mostra isso.

### B1. Diagnóstico (não pule)

- [ ] Search Console: estatísticas de rastreamento, relatório de Páginas, Desempenho.
- [ ] Search Console > Ações manuais conferido: verde = sem punição manual; queda por atualização (core/spam) não aparece ali — não confundir as duas naturezas de queda.
- [ ] Relatório de indexação classificado em 3 grupos: bloqueio (robots/noindex/401/403), canonical confuso, qualidade/disponibilidade.
- [ ] Páginas “Rastreada, mas não indexada” exportadas (até 1.000 URLs) e categorizadas — RSS, paginação, UTM, duplicata, caminho malformado, página real — separando “erro meu, vale corrigir” de “o Google está certo, ignore”, com padrões gerados por máquina (ex.: mesmo título republicado por robô de IA) investigados; decisão por página: manter, melhorar, consolidar ou remover.
- [ ] Striking distance: páginas nas posições 4–15 (ou 11–20) com impressão alta e CTR baixo, listadas por prioridade.
- [ ] Consultas com 4 palavras ou mais em que o site já aparece, filtradas por regex no Search Console.
- [ ] Perguntas inteiras de 8 palavras ou mais: regex `^(\S+\s+){7,}\S+$` em Desempenho > Resultados da pesquisa, data em Últimos 16 meses, ordenado por impressões; começar pelas páginas entre o 8º e o 15º lugar, colocar a pergunta exata como subtítulo e respondê-la nas duas primeiras frases.
- [ ] Buscas de 5 palavras ou mais e perguntas da exportação de Desempenho agrupadas por resposta (impressões, posição média, página atual, sem inventar fora do arquivo); perguntas que a página atual não responde viram seção própria com resposta na primeira linha.
- [ ] Bing Webmaster Tools > AI Performance: quais páginas a IA já cita, e o que elas têm que as outras não têm.
- [ ] Analytics: tráfego por origem, incluindo chatgpt.com, Perplexity, Gemini e Bing.
- [ ] Share of voice: rode as 10 perguntas do cliente numa IA e conte quantas vezes o negócio aparece.
- [ ] Perguntas candidatas (AnswerThePublic ou equivalente) filtradas pela coluna Backlinks na análise de SERP do Semrush: priorizar a pergunta com página de zero backlink ranqueando; SERP só de página cheia de backlink, trocar a pergunta.
- [ ] Teste do ChatGPT como cliente: cole o link do site e pergunte como cliente (“atende meu convênio? abre no sábado? como marco?”). Se ele não achar, o site não deixou isso claro.

### B2. Correções técnicas por impacto

- [ ] **Obrigatório.** Erros em páginas que trazem cliente corrigidos primeiro (caixa “arruma agora”); o resto vai para “arruma depois”, “só monitora” ou “ignora”.
- [ ] Canonical alinhado com links internos, redirects e sitemap.
- [ ] Title, description e H1 corrigidos nas páginas em striking distance — muitas vezes bastam título reformulado e dois parágrafos no início.
- [ ] Headings corrigidos: nada de H2 como filtro nem heading vazio.
- [ ] Schema validado; FAQPage, Product e Organization/LocalBusiness onde fizer sentido.
- [ ] Páginas repetidas fundidas; redirects para a página certa, nunca tudo para a home.
- [ ] Redesign ou troca de endereço: URLs, títulos e conteúdo preservados; redirects 301 do endereço antigo para o oficial mapeados antes de publicar (mapear o que já traz cliente antes da troca — sem isso, a queda pode passar de 80%); título, descrição e canonical por página; 404 de verdade; sitemap refeito; textos repetidos juntados; home e blog em HTML pronto no servidor; ficha da empresa nos dados estruturados.
- [ ] Site refeito com IA conferido: código-fonte com o texto principal e Inspeção de URL ("Ver página testada") mostrando o conteúdo; se o robô vê folha em branco, renderização no servidor.
- [ ] Rodapé sem lista de cidades/bairros (spam de excesso de palavras-chave); regiões nas áreas de cobertura do Perfil.

### B3. Conteúdo: otimizar antes de criar

- [ ] Páginas em striking distance otimizadas antes de criar conteúdo novo.
- [ ] Conteúdo antigo auditado com o Claude (voz da marca, cobertura vs. concorrente, atualização, recuperabilidade por IA).
- [ ] Keyword Gap: palavras que o concorrente ranqueia e você não (aba Ausentes, dificuldade na faixa fácil, 1 a 29/30), priorizando intenção de quem pode virar cliente; e AI Visibility Missing: perguntas em que a IA cita o concorrente e não você.
- [ ] Cada página responde uma intenção inteira; parágrafos citáveis com nome da marca em vez de “a nossa” e “ela”.
- [ ] Comparativos e páginas de preço cobertos (“melhor X para Y”, “vale a pena”, “quanto custa”).

### B4. Entidade e GEO na auditoria

- [ ] Ferramenta oficial do Google testada: o que ele entende quando lê o texto do site? Alguma entidade reconhecida?
- [ ] API do Knowledge Graph consultada: o Google já reconhece a marca como entidade?
- [ ] Dados inconsistentes entre site, Perfil da Empresa, Bing Places, LinkedIn e Instagram corrigidos.
- [ ] Autor de cada post verificado: pessoa real, bio, credenciais, Schema Person.
- [ ] Presença nas fontes que a IA lê: Reddit, YouTube, Wikipedia, Wikidata, diretórios do nicho.
- [ ] Lacunas dos 30 lugares que o ChatGPT olha auditadas (site é 44% das citações e cadastros/listas 42%, no estudo da Yext citado); priorizar as fontes do nicho, não cadastrar tudo sem critério.
- [ ] Business verificado no ChatGPT e citações acompanhadas no painel; nenhum “site neutro” do mesmo dono recomendando a própria empresa.
- [ ] Botão de fonte preferencial instalado; Search generative AI conferido (incluído por padrão, vale para AI Overviews, AI Mode e Discover, mudança em 1–2 dias — conferir mesmo assim, equipe/agência pode ter mexido).
- [ ] Reclame Aqui auditado como fonte da IA e as 10 perguntas do WhatsApp respondidas no site (primeira frase, incluindo o que não faz)?

### B5. Local na auditoria

- [ ] Serviços com descrição vazia preenchidos (300–500 caracteres, com termo real de Desempenho).
- [ ] Avaliações: alguma sumiu? Registrar no fórum oficial se for bug do Google; corrigir os 3 erros de pedido se for culpa do dono.
- [ ] Categoria principal revisada; horário conferido (estar aberto na hora da busca é o 5º fator).
- [ ] Fotos com geotag; posts e ofertas com constância; oferta ativa espelhada no site com link de resgate para a seção da promoção e validade acompanhada; avaliações recentes respondidas.
- [ ] Raio-x do concorrente nº 1 orgânico do Maps (categoria, nota/avaliações e respostas, fotos, serviços, descrição, horários, postagens) com plano priorizado das lacunas — sem copiar texto nem inventar serviço.
- [ ] Áreas de cobertura no Perfil (até 20) e nenhuma lista de cidades no rodapé do site.

---

## (c) Auditoria pré-entrega

Use este checklist antes de mandar o link do site para o cliente. Registre a nota geral e por pilar, liste os itens obrigatórios que falharam, e decida com base na nota + nessa lista. A nota não apaga uma falha obrigatória.

### C1. Técnico e performance — obrigatório

- [ ] Pixels só depois da primeira interação (Google Ads, Meta Ads, GA4, Clarity) — item do checklist de entrega de site já usado pelo usuário; há debate nos comentários sobre aprendizado de campanha e GTM server-side como alternativa, e sobre LGPD.
- [ ] Imagens em WebP, comprimidas e com lazy load.
- [ ] Sem CLS — nada pulando na tela.
- [ ] Meta tags em cada página: title, description e URL canônica.
- [ ] Open Graph para o WhatsApp (imagem e texto de prévia corretos).
- [ ] Schema para o Google entender o negócio (endereço, horário, etc.), validado.
- [ ] Responsividade testada em computador, notebook, tablet e celular.
- [ ] Rastros de código feito com IA removidos: comentários de placeholder, lorem ipsum e restos de geração automática.
- [ ] PageSpeed / Lighthouse rodado antes de entregar, com notas altas em Performance, Acessibilidade e SEO.
- [ ] Sitemap, robots.txt, canonical, HTTPS (301 de http para https) e www consolidados.

### C2. Entidade e conteúdo — obrigatório

- [ ] Title, description e H1 únicos e corretos em cada página.
- [ ] Schema Organization / LocalBusiness e Person emitidos e validados.
- [ ] Página Sobre com pessoas reais.
- [ ] Nenhum autor inventado; nenhum texto sem revisão humana.
- [ ] Nenhuma página repetida em massa por IA.
- [ ] Resposta direta no primeiro parágrafo das páginas principais, com nome, o que faz, para quem e preço.
- [ ] FAQ com Schema FAQPage validado, onde houver perguntas reais.

### C3. Local e conversão — obrigatório quando aplicável

- [ ] Perfil da Empresa completo, verificado, com categoria certa e serviços descritos.
- [ ] Nome, endereço e telefone iguais no site e no perfil.
- [ ] WhatsApp acima da dobra e funcionando.
- [ ] Telefone atendido; horário correto.
- [ ] CTA e prova social no topo das páginas que vendem.

### C4. Medição — obrigatório

- [ ] Search Console e Analytics instalados e verificados.
- [ ] Bing Webmaster Tools configurado.
- [ ] Linha de base registrada (impressões, cliques, posição, citações).
- [ ] Teste do ChatGPT como cliente feito nas 5 perguntas que mais importam.
- [ ] Relatório de entrega em `.md`: o que passou, o que falhou, como corrigir cada falha e a evidência (URL, print, relatório).

---

## O que NÃO fazer — lista única para os 3 cenários

- Não criar páginas repetidas em massa por IA, uma por bairro, telefone ou palavra, sem revisão.
- Não listar cidades/bairros no rodapé do site — excesso de palavras-chave na política de spam; área de cobertura é no Perfil.
- Não inventar especialista: foto, nome ou diploma falso de autor.
- Não comprar menções ou links e chamar isso de GEO.
- Não pedir avaliação só para cliente satisfeito, nem ditar o texto, nem pagar por avaliação.
- Não copiar o texto do concorrente trocando só a cidade, nem redirecionar tudo para a home.
- Não trocar URLs, apagar páginas e refazer títulos sem redirect num redesign.
- Não tratar o site como vitrine de design e esquecer estrutura, headings e Schema.
- Não bloquear GPTBot, OAI-SearchBot e crawlers de IA e depois reclamar que a IA não cita você.
- Não esconder texto na página para manipular a IA.
- Não medir SEO só por posição média e sessões — medir citação, share of voice por prompt e CAC.
- Não criar arquivo especial para IA, nem picotar o texto, nem reescrever tudo só para robô.
- Não soltar centenas de páginas com IA esperando alguma ranquear.
- Não montar “site neutro” do mesmo dono para recomendar a própria empresa: não corrobora e, no Brasil, é publicidade disfarçada (CDC, art. 36). Segundo site só de ativo real e confirmável por terceiros (livro, curso, pessoa).
- Não escrever conteúdo novo antes de limpar o que o Google já recusou indexar, nem deixar automação republicando página que já existe.

## Referências de contagem do autor

- Checklist completo dele: 73 itens em 7 blocos (básico, técnico, palavras-chave, on-page, conteúdo, off-page e local).
- 22 checagens de SEO técnico, das quais 6 declaram a entidade.
- 23 tarefas técnicas só para começar, segundo ele.
- As 20 coisas antes de lançar o site (seção A2 acima).

## Nota sobre portabilidade da skill

Estes checklists foram escritos para virar uma skill portátil, importável em outras IAs e agentes: formato padrão `SKILL.md` + `skill.yaml` + arquivos `references/` em Markdown, sem depender de ferramentas exclusivas do Muse. Nada aqui exige um CLI, conector ou comando proprietário — as verificações usam ferramentas públicas e gratuitas (Search Console, Bing Webmaster Tools, Rich Results Test, PageSpeed Insights, AnswerThePublic, Google Trends) e julgamento humano. Onde um passo usa um comando ou uma extensão específica (por exemplo, a extensão Detailed SEO ou o Screaming Frog), o objetivo da verificação está descrito em texto, para poder ser feito com qualquer ferramenta equivalente.
