# Daniel Sócrates — Revisão completa do conteúdo (foco no aprendizado)

**Fonte principal:** @danielsocrates.seo, no Instagram
**Data da coleta:** 7 de dezembro de 2026
**Foco deste arquivo:** o conteúdo e o aprendizado aplicável a construir e auditar sites. O perfil biográfico aparece só como contexto curto, no início.

---

## Perfil em resumo (só contexto)

Daniel Sócrates, SEO & IA, conta verificada, CEO da SEO Genome, 25 anos de SEO desde outubro de 2001. Em 7 de dezembro de 2026: 59.669 seguidores, 441 publicações. Autor de *SEO de Entidade* (12 de agosto de 2026, 319 páginas). Site da empresa: https://seogenome.com/ — site do livro: https://seodeentidade.com

A tese que atravessa todo o conteúdo: o Google não ranqueia texto, ele escolhe quem responde; ser citado pela IA vale mais do que ser listado; entidade é o que faz a máquina confiar em você.

Os arquivos temáticos detalhados estão em `~/workspace/your_files/daniel-socrates-aprendizados/`:

- `01-seo-tecnico-e-indexacao.md`
- `02-seo-de-entidade-e-geo.md`
- `03-seo-semantico-e-conteudo.md`
- `04-seo-local-e-perfil-da-empresa.md`
- `05-autoria-confianca-e-eeat.md`
- `06-ia-claude-chatgpt-e-prompts.md`
- `07-atualizacoes-google-e-busca-sem-clique.md`
- `08-checklists-construir-auditar-pre-entrega.md`

---

## Cobertura alcançada

| Item | Resultado |
|---|---|
| Publicações no perfil em 07/12/2026 | 441 |
| Publicações únicas analisadas nesta revisão | 412 (93,4%) |
| Publicações já analisadas na 1ª etapa | 132 (17/12/2025 a 07/12/2026) |
| Publicações novas nesta revisão | 280 |
| Período total coberto | 21/11/2025 a 07/12/2026 |
| Formato das 412 | 195 carrosséis, 172 vídeos/reels, 45 imagens |
| Curtidas somadas nas 412 | 223.698 |
| Comentários somados nas 412 | 64.174 |
| Autoria | 408 de @danielsocrates.seo; 4 colaborações/reposts (Polly Melo, João Guirunas, SEO Genome, Headcore Digital) |
| Meses com mais posts | nov/2026: 69; jul/2026: 69; ago/2026: 59; out/2026: 58; set/2026: 49 |

### Como foi feita a paginação

Foram 6 páginas via `instagram-cli posts`, a partir do cursor da 1ª etapa. Páginas 2 a 6 trouxeram 109, 103, 101, 70 e 13 posts, com 98, 71, 63, 35 e 13 posts novos, respectivamente. Na 6ª página o cursor seguinte veio vazio, embora `has_next_page` ainda fosse verdadeiro — a cadeia parou aí, sem erro 429 ou 500.

### O que ficou de fora

- **29 publicações (441 − 412) não foram alcançadas** por essa cadeia de cursores. Não dá para saber, a partir daqui, se são posts antigos, arquivados, colaborações ou apenas um limite da paginação.
- **Conteúdo dentro de vídeos e slides:** muitas legendas são curtas e o aprendizado está no vídeo ou no carrossel. Foram lidas as legendas completas das 412 e, para 3 carrosséis-chave, a descrição armazenada via `media-understanding`. O áudio/vídeo em si não foi transcrito nesta revisão.
- **Comentários:** os totais foram somados, mas os comentários não foram lidos um a um.
- **Posts anteriores a 21/11/2025:** fora do alcance desta coleta.
- **Números de cases de clientes** são os publicados pela SEO Genome e não foram auditados de forma independente aqui.

---

## O método dele, em uma página

A SEO Genome trabalha em 4 fases, nesta ordem: Diagnóstico, Plano, Execução e Medição. Antes de mexer, medir o que a máquina já entende, o que o site já responde e o que as IAs já dizem. O diagnóstico vira prioridade declarada. A execução é silos, entidade, conteúdo por intenção e correções técnicas. A medição usa linha de base, Search Console, Analytics e instrumentos de citação em IA, cada número com fonte e data.

A busca, na visão dele, se fragmentou em 5 frentes que se alimentam do mesmo SEO semântico bem feito:

- **SEO** — autoridade tópica via entidades e intenção, não densidade de palavra-chave.
- **AEO** — ser a resposta extraída em snippets, People Also Ask, voz e AI Overviews.
- **GEO** — ser citado quando ChatGPT, Perplexity e Gemini sintetizam respostas.
- **SXO** — SEO + UX + CRO num fluxo só, do clique à conversão. Ranking é vaidade, receita é sanidade.
- **AIO** — garantir que a marca esteja correta no treino e no grounding das IAs.

Em outro post ele resume em 4 frentes (SEO, AEO, AIO, GEO) e insiste: não é escolher uma, é estruturar as quatro. O que conecta todas é significado.

---

## Novos aprendizados — o que a 2ª etapa acrescentou

A 1ª etapa já cobria bem SEO local, avaliações, Search Console básico e a tese de entidade. A paginação completa acrescentou, sobretudo, o período de março a setembro de 2026, com os temas abaixo. Cada tema está desenvolvido no seu arquivo próprio.

### 1. SEO técnico: as 6 checagens que declaram quem você é

Das 22 checagens técnicas que ele lista, só 6 dizem ao Google quem você é: dados estruturados e Schema, links internos, canonical, diretivas de indexação, gestão de conteúdo duplicado e robots.txt. As outras 16 melhoram desempenho e experiência, mas não declaram a entidade. Detalhe no arquivo 01.

Também é novo aqui: o teste da ferramenta oficial do Google que mostra o que ele entende quando lê um texto — texto genérico de empresa (“líder de mercado, soluções inovadoras”) devolveu nenhuma entidade reconhecida; texto com nome, número e relação foi reconhecido com 88% de confiança no assunto.

### 2. Poda de páginas: menos página, mais tráfego

O aprendizado mais repetido da 2ª etapa, com números: um site foi de 90 mil para 554 mil cliques orgânicos em seis meses, sem conteúdo novo, só apagando e fundindo páginas. Impressões de 1,15 milhão para 6,55 milhões, posição média de 8,5 para 6,9. Um escritório tinha 19 páginas de bairro, fundiu em uma e ganhou 232 posições. Outro caso: páginas de cidade apagadas e tráfego multiplicado por 6. A regra de decisão e os dois erros clássicos (copiar o texto trocando só a cidade; redirecionar tudo para a home) estão no arquivo 01.

### 3. Striking distance: o tráfego mais barato do site

Páginas entre as posições 4 e 15 (ou 11 e 20, conforme o post) já foram validadas pelo Google. Muitas vezes bastam título reformulado e dois parágrafos no início: um caso saiu da posição 8 para a 2 em oito dias. O Search Console ganhou ainda uma configuração com IA que monta esses filtros em linguagem natural, e um filtro de consultas com 4 palavras ou mais para achar perguntas que o Modo IA responde. Arquivo 01.

### 4. Indexação em 3 grupos

“Rastreada, mas não indexada”, “Detectada, mas não indexada” e erro 5xx caem, na organização dele, em bloqueio de acesso (robots, noindex, 401/403), canonical confuso (alternada, duplicada sem canonical, Google escolhendo outro canonical) e qualidade/disponibilidade (conteúdo raso, soft 404, 404, 410/451, redirecionamento). Nem todo status é erro: alternada com canonical correto ou URL removida de propósito não precisam de ação. Arquivo 01.

### 5. GEO medido, não adivinhado: Bing AI Performance

Em fevereiro de 2026 a Microsoft liberou o AI Performance dentro do Bing Webmaster Tools — o primeiro relatório oficial de uma big tech mostrando quantas vezes o conteúdo aparece como fonte numa resposta gerada por IA. Ele cobre Copilot, resumos do Bing e parceiros, não o ChatGPT diretamente, mas o índice do Bing é pré-requisito de recuperação para o ChatGPT (numa análise citada, 87% de 500 citações batiam com o top 20 orgânico do Bing). Configuração em minutos, importando o site do Search Console. Arquivo 02.

### 6. O que a IA cita, e de onde ela copia

A IA não inventa a resposta, ela copia de um punhado de sites: 15 domínios concentram cerca de 68% de tudo que ChatGPT, Claude, Gemini, Perplexity e AI Overviews citam. As citações do Reddit no ChatGPT caíram de perto de 60% para cerca de 10% entre agosto e meados de setembro de 2025; o YouTube passou o Reddit e leva 22,9% das citações nas AI Overviews. E 92% do tráfego que a IA manda para sites vem do ChatGPT, segundo estudo com 6,77 milhões de sessões citado por ele. Arquivo 02 e 07.

### 7. Query fan-out e o teste do ChatGPT por dentro

A IA quebra uma pergunta em várias buscas menores e recomenda uma marca só: a que responde todas de uma vez. Ranquear em uma palavra-chave não garante nada. Ele também ensina a ver, no Network do navegador, as perguntas paralelas que o ChatGPT fez e os sites usados como fonte, e a extrair daí a estrutura H1/H2/H3 que a IA espera. Arquivo 02 e 06.

### 8. Preferred Sources: o botão que dobra cliques

Quem é marcado como fonte preferencial recebe cerca do dobro de cliques na mesma posição. O recurso funciona em português desde 30 de abril de 2026 e entrou nas AI Overviews e no AI Mode em 27 de maio, com selo visível. Não é fator de ranqueamento: vale só para o leitor que escolheu você. O Google publica o botão pronto no Search Central. Arquivo 02.

### 9. Search generative AI: a caixinha que inclui ou exclui o site das respostas do Google

Em Configurações do Search Console, seção Search generative AI: incluir nas AI Overviews e no AI Mode, ou excluir. Já vem incluído por padrão. Excluir não derruba o ranking, só tira o site das respostas de IA do Google. Não é o mesmo que Google-Extended (treinamento) e não afeta ChatGPT, Gemini, Claude ou Perplexity. Arquivo 01 e 07.

### 10. Redes sociais viraram busca — e dá para medir

O Google liberou no Search Console a propriedade de rede social: dá para adicionar Instagram, TikTok, X ou YouTube e ver cliques vindos da busca do Google, sem precisar ter site. Post de rede social já aparece como fonte dentro de AI Overview. Para o Instagram, é preciso ligar a opção de permitir que fotos e vídeos públicos apareçam em resultados de busca; os primeiros 125 caracteres da legenda viram o título na busca. Arquivo 02.

### 11. A IA liga para o negócio local no lugar do cliente

O recurso Ask for Me / agentic calling: o cliente pede orçamentos com IA, a IA liga para os negócios da região, pergunta preço e disponibilidade, se identifica como sistema automático do Google e devolve tudo por e-mail — incluindo uma seção com os estabelecimentos que não conseguiram ser contatados. Dois filtros: estar bem posicionado na busca local e atender o telefone. Por enquanto nos EUA, sem data anunciada para o Brasil. Arquivo 04.

### 12. Avaliações: o sinal que some e o pedido que suja o sinal

Dois alertas novos: o filtro anti-spam do Google ficou agressivo e passou a apagar avaliações legítimas (o Google reconheceu o erro e prometeu devolver as apagadas) — e, no sentido oposto, três erros do próprio dono fazem avaliações sumirem: pedir só para cliente satisfeito, ditar o texto (“me dá 5 estrelas”, citar funcionário) e dar desconto ou brinde em troca. Avaliação com texto vale mais que estrela seca, e avaliação recente pesa mais que o total acumulado. Arquivo 04.

### 13. O clique grátis no telefone sumiu nos EUA

No pacote local, só o resultado patrocinado ainda vem com Ligar, Rotas, Site e Agendar; os orgânicos aparecem sem botão. Tudo passa pelo clique que abre o perfil. Clique, ligação e pedido de rota valem cerca de 7% do peso do pacote local, e 92% das buscas locais acontecem no celular. Arquivo 04 e 07.

### 14. Redesign derruba tráfego — e não é o layout

Dois negócios refizeram o site e caíram 44% e 58% (outro par de casos: de 765 mil para 426 mil e de 413 mil para 172 mil visitas orgânicas). Os culpados de sempre: URLs trocadas sem redirect, conteúdo cortado, títulos refeitos, páginas que sumiram. Arquivo 01.

### 15. E-commerce: a página que mais vende não é a de produto

AI Overviews já aparecem em 14% das buscas de compra (eram 2,1% quatro meses antes, segundo estudo citado). A recomendação dele: uma página respondendo a dúvida que o cliente mais faz antes de comprar, com a pergunta no título, resposta direta logo abaixo, tabela comparativa em HTML e marcação FAQPage + Product. Um e-commerce citado foi de 2.500 para 79.873 visitas orgânicas em 22 meses com técnico + semântico — e caiu para 18.855 cinco meses depois, quando a estratégia mudou e o que estava construído foi desfeito. Arquivo 03.

### 16. SEO antigo x SEO novo, em 6 degraus

Os 6 degraus de autoridade que ele lista: decidir aparecer, publicar, repetir, criar consistência, ganhar autoridade e virar referência. Ninguém pula degrau. E o checklist completo dele tem 73 itens em 7 blocos: básico, técnico, palavras-chave, on-page, conteúdo, off-page e local. Arquivo 03 e 08.

### 17. O caso Chemours: como ser citado em 8 de cada 10 respostas

Uma indústria americana juntou 12 sites regionais em um só, com URL padronizada e Schema de Organização e Produto em toda página de produto; publicou ficha com dado de teste, comparativo e FAQ; assinou cada material com especialista identificado e buscou citação em publicação do setor. Resultado relatado pela agência do projeto: 89% de citação no ChatGPT, 84% nas visões gerais do Google, 78% no Perplexity, share of voice de 8% para 34%, leads +187%. Arquivo 02.

### 18. Agentes de IA vão abrir o site no lugar do cliente

O Muse, da Meta, abre navegador próprio, pesquisa, preenche formulário e compra com aprovação do usuário. O navegador do agente lê a árvore de acessibilidade da página, não o visual: título, botão, campo e rótulo precisam fazer sentido sem o design, e produto com dado estruturado vira atalho. O Dots, da OpenAI, é um agente com computador próprio na nuvem que visita sites, e bloquear robô no servidor deixou de resolver quando o usuário libera o próprio computador para o agente. Arquivo 01 e 07.

### 19. Ferramentas gratuitas: a lista que mais engajou

O post mais curtido do perfil inteiro é a lista de 20 sites gratuitos (17.291 curtidas, 11 de agosto de 2026), incluindo AnswerThePublic, Photopea, Ahrefs Webmaster Tools, Archive.org, remove.bg, WolframAlpha, Screaming Frog, Squoosh, Soovle, Siteliner, AlternativeTo, GTmetrix, Have I Been Pwned, Detailed, Keyword Tool, Copyscape e TechnicalSEO. O segundo maior é o Pomelli, do Google Labs (11.366 curtidas, 3.434 comentários): cola-se o link do site e ele lê tom de voz, cores, fontes e estilo, gera anúncios e posts, fotos de produto em estúdio e manual de marca — grátis em beta, limite de 300 imagens por mês. As 10 ferramentas gratuitas do Google que ele mais cita: Analytics, Search Console, Trends, Keyword Planner, Lighthouse, Looker Studio, Tag Manager, Gemini, AI Studio e NotebookLM. As 8 de SEO técnico: Search Console, Screaming Frog, Semrush, Ahrefs, PageSpeed Insights, Sitebulb, SE Ranking e Rich Results Test. Arquivo 06 e 01.

### 20. O que o Google publicou sobre aparecer nas respostas de IA

O manual oficial do Google, segundo ele: ponto de vista único com experiência que só você tem; conteúdo útil e confiável, feito para pessoas; texto organizado; imagem e vídeo de qualidade; foco no que o público quer, sem exagero. Pode usar IA para escrever, seguindo as regras de qualidade. E o que parar de fazer: criar arquivo especial para IA (o Google ignora), picotar o texto, reescrever tudo só para robô e correr atrás de menção falsa. Arquivo 05 e 07.

---

## Posts com mais engajamento (412 analisados)

| Curtidas | Data | Tema (resumo) | Link |
|---|---|---|---|
| 17.291 | 11 ago 2026 | 20 sites gratuitos que substituem serviços pagos | https://www.instagram.com/p/Db5kcmDHLuD/ |
| 11.366 | 10 ago 2026 | Pomelli, do Google Labs: posts, anúncios e fotos de produto de graça | https://www.instagram.com/p/Db20qbVnOkO/ |
| 9.924 | 06 jun 2026 | Dica de SEO no Google Maps | https://www.instagram.com/reel/DZQTnofPI4K/ |
| 5.936 | 13 set 2026 | 20 sites gratuitos (republicação) | https://www.instagram.com/p/DdOiGQ-nBcv/ |
| 3.948 | 17 out 2026 | 20 sites gratuitos (republicação) | https://www.instagram.com/p/DemFRLlnI4g/ |
| 3.709 | 01 dez 2026 | Ei Claude, meu concorrente está em primeiro. Resolve. | https://www.instagram.com/reel/DgaAHSmz8yN/ |
| 3.694 | 14 abr 2026 | O truque para a posição 1 não é tráfego pago nem repetir palavra-chave | https://www.instagram.com/reel/DXH9m4lD5jv/ |
| 3.296 | 07 jun 2026 | Vídeo — SEO e IA | https://www.instagram.com/reel/DZS9h7rP_kb/ |
| 3.083 | 21 abr 2026 | Agências cobram R$ 2.000 por um ajuste de 2 minutos no Maps | https://www.instagram.com/reel/DXZIexrDmbU/ |
| 2.974 | 26 jun 2026 | Mesmo ajuste de 2 minutos no Maps (republicação) | https://www.instagram.com/reel/DaDQOGAOBXG/ |

Comentários altos fora dessa lista: o post sobre o Pomelli teve 3.434 comentários; um vídeo de abril de 2026 sobre o ajuste de Maps teve 4.024; outro vídeo de maio de 2026 teve 3.432.

---

## O que NÃO fazer — resumo geral (detalhe no arquivo 08)

- Não criar páginas repetidas em massa por IA, uma por bairro, telefone ou palavra, sem revisão.
- Não inventar especialista: foto, nome ou diploma falso de autor.
- Não comprar menções ou links e chamar isso de GEO.
- Não pedir avaliação só para cliente satisfeito, nem ditar o texto, nem pagar por avaliação.
- Não copiar o texto do concorrente trocando só a cidade, nem redirecionar tudo para a home num redesign.
- Não tratar o site como vitrine de design e esquecer estrutura, headings e Schema.
- Não medir SEO só por posição média e sessões — medir citação, share of voice por prompt e CAC.

---

## Limites e honestidade sobre os números

- Seguidores, ranking Favikon, preços do livro e números de cases mudam com o tempo; as datas de captura estão indicadas nos arquivos.
- Números de estudos citados por ele (SparkToro, Pew, Fractl, Previsible, Whitespark, Sterling Sky) são os que ele cita, com a fonte indicada por ele; não foram revalidados aqui.
- O post sobre o Pomelli gerou ceticismo nos comentários sobre disponibilidade no Brasil e qualidade das saídas — vale testar antes de recomendar.
- A dica do slug com “reddit” e a ideia de aparecer ao lado do Reddit são táticas apresentadas por ele; não são garantia de citação e dependem de conteúdo genuíno.

---

## Fontes

- Perfil @danielsocrates.seo — 412 publicações únicas analisadas (21/11/2025 a 07/12/2026), via Instagram
- https://seogenome.com/
- https://seodeentidade.com
- Arquivo anterior: `~/workspace/your_files/daniel-socrates-seo-perfil-e-aprendizados.md` (132 posts, 07/12/2026)
- Dados brutos desta revisão: `~/workspace/daniel-posts-all.json` (412 posts)
