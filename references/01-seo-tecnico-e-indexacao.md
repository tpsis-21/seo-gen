# 01 — SEO técnico e indexação

Aprendizado sintetizado de @danielsocrates.seo, com foco em construir e auditar sites. As ideias foram parafraseadas; frases curtas entre aspas são apenas evidência pontual. Fonte principal: 412 publicações analisadas entre 21/11/2025 e 07/12/2026.

## A ideia central

Site bonito não ranqueia. Site compreensível, sim. Agências focam em design; o Google lê estrutura. Quando a hierarquia de títulos está errada, o robô se perde; quando ele se perde, ele não confia; quando ele não confia, você não ranqueia.

A primeira coisa que um SEO faz num site não é link nem conteúdo: é checar como o Google está lendo a página.

## As 22 checagens técnicas — e as 6 que declaram quem você é

Ele lista 22 checagens de SEO técnico e separa: só 6 dizem ao Google quem você é. As outras 16 melhoram desempenho e experiência, e são importantes, mas não declaram a entidade.

As 6 que declaram a entidade:

1. **Dados estruturados e Schema** — a “certidão” que só você emite sobre a sua empresa (ver arquivo 02).
2. **Links internos** — mostram qual página responde o quê e como elas se relacionam.
3. **Canonical** — diz qual é a versão oficial quando há duplicidade.
4. **Diretivas de indexação** — o que entra e o que fica fora do índice, de propósito.
5. **Gestão de conteúdo duplicado** — consolidar em vez de deixar o Google escolher.
6. **Robots.txt** — o que o robô pode e não pode rastrear.

Fonte: https://www.instagram.com/p/DcORQ6knDsZ/

## O teste do que o Google entende

O Google tem uma página oficial onde mostra o que entende quando lê um texto. Ele colou dois textos nela:

- Texto genérico de empresa (“líder de mercado, soluções inovadoras, atendimento de excelência”): nenhum nome reconhecido, assunto “nenhuma categoria encontrada”. Para a máquina, um texto sobre nada.
- Texto com nome, número e relação: pessoa, empresa e livro reconhecidos, assunto identificado com 88% de confiança.

A diferença tem nome: entidade. Quem responde a busca é a máquina, e ela só cita quem ela reconhece.

Fonte: https://www.instagram.com/reel/DcN7n3AvZGO/

## Indexação em 3 grupos

Quando o relatório de indexação do Search Console mostra “Rastreada, mas não indexada”, “Detectada, mas não indexada” ou “Erro no servidor (5xx)”, ele organiza em 3 grupos:

- **Bloqueio de acesso** — robots.txt, noindex, 401, 403. O Google é impedido de rastrear ou indexar. Correção: liberar o que precisa aparecer e manter bloqueado só o que é privado.
- **Canonical confuso** — página alternada, duplicada sem canonical, ou o Google escolhendo um canonical diferente do seu. Correção: consolidar URLs e alinhar links internos, redirecionamentos e sitemap para reforçar a versão correta.
- **Qualidade e disponibilidade** — conteúdo raso, soft 404, 404, 410/451, erro de servidor e erro de redirecionamento. Correção: melhorar conteúdo raso, fortalecer links internos, arrumar redirecionamentos e garantir que o servidor responda.

Regra de ouro dele: nem todo status é erro. Página alternada com canonical correto ou URL removida de propósito não precisam de ação. O trabalho é separar o que é intencional do que está custando tráfego.

Fonte: https://www.instagram.com/p/DafVH4tv8ws/

## “Rastreada, mas não indexada”: exportar e categorizar antes de escrever mais

Post de 10 de dezembro de 2026. Num site testado, o Google leu 1.177 páginas e não indexou — e o diagnóstico veio de classificar a lista, não de produzir conteúdo novo. O fluxo:

1. No Search Console, abra Páginas e depois “Rastreada, mas não indexada no momento”.
2. Exporte as URLs (a exportação traz até 1.000).
3. Peça a uma IA para separar cada URL em categorias: duplicatas com UTM ou rastreamento, feeds RSS, paginação, caminhos malformados ou com erro de digitação, duplicatas com sufixo ou barra no final, parâmetros de referência externa, arquivos robots/sitemap e URLs limpas de páginas reais.
4. Exija a entrega em quatro partes: tabela de categoria / quantidade / % do total; um parágrafo por categoria dizendo a causa e se é problema real; a divisão entre “erro meu, vale corrigir” e “o Google está tratando certo, ignore”; e as URLs de páginas reais que valem investigar.
5. Peça ainda que aponte padrões gerados por máquina — sufixos repetidos, barras duplicadas, o mesmo erro em muitas páginas — e a causa provável.

No caso relatado, 338 URLs eram feeds RSS e 124 eram paginação: isso o Google acerta em ignorar. O problema real eram páginas com o mesmo título publicado até 14 vezes por um robô de IA que não conferia se o post já existia. Página repetida não sobe: divide a força das outras. Antes de escrever mais conteúdo, limpe o que o Google já recusou — e confira se alguma automação está republicando o que já existe.

Fonte: https://www.instagram.com/p/DgxDSmKGD5R/

## O Google não acha tudo sozinho

O Google não acha todas as páginas do site sozinho. Existe um arquivo gratuito que entrega o mapa completo para ele: o sitemap. Um caso citado: o Google leu 1.177 páginas de um site e não indexou nenhuma.

Na auditoria, antes de qualquer outra coisa:

- O Google consegue entrar no site? Checagem em 10 segundos, segundo ele.
- Sitemap enviado e atualizado?
- Páginas importantes indexadas — e as inúteis fora do índice?
- Title e meta description certos? Se a palavra que você quer ranquear não está escrita ali, o Google te ignora, não importa quanto você poste. Dá para ver em 1 minuto com a extensão Detailed SEO.

Fontes: https://www.instagram.com/p/DbGOFVDvhtM/ e https://www.instagram.com/p/DcYoU3GFj4O/

## Rastreamento travado é crescimento travado

A maioria dos sites não tem problema de conteúdo. Tem problema de rastreamento — e o Google já mostra isso, mas ninguém olha. O relatório de estatísticas de rastreamento do Search Console mostra quantas páginas o Google consegue ler, quantas ele não consegue e onde está a falha.

O erro comum: abrir a IA e pedir uma dica genérica, sem colocar o dado real do site. O caminho certo, segundo ele: pegar esse relatório, colar no Claude com um comando de diagnóstico, e receber nota de saúde, problemas priorizados e passo a passo de correção.

Fonte: https://www.instagram.com/reel/DYRuoicukFm/

## Striking distance: o tráfego mais barato

Páginas entre as posições 4 e 15 (em alguns posts, 11 e 20) já foram validadas pelo Google. Muitas vezes precisam só de pequenos ajustes para chegar à primeira página. Em vez de criar conteúdo novo, otimize o que já está quase lá.

Como encontrar, no Search Console:

1. Desempenho > Resultados da pesquisa.
2. Filtrar posição entre 4 e 15.
3. Ordenar por impressões.
4. Priorizar quem tem impressão alta e CTR baixo.

Um caso relatado: título reformulado e dois parágrafos adicionados no começo; oito dias depois, posição 8 virou posição 2. Sem criar nada do zero, sem campanha, sem link building.

O Search Console ganhou ainda uma Configuração com IA: você escreve em português o que quer ver (“consultas em que apareço na página 2”, “quais páginas caíram de posição no celular”) e ele monta os filtros, a comparação de períodos e as métricas. O botão monta a análise; escolher qual oportunidade atacar continua sendo trabalho seu.

Outro filtro que ele ensina: consultas com 4 palavras ou mais em que você já aparece. Busca longa tem menos concorrência, é mais específica e muitas são perguntas — o tipo de busca que o Modo IA responde. No exemplo do vídeo: quase 5 mil impressões numa busca só, e o site em 7º.

Uma variação mais precisa, de 7 de dezembro de 2026: filtrar só as buscas de 8 palavras ou mais — que costumam ser perguntas inteiras do cliente — com a regex `^(\S+\s+){7,}\S+$` em Desempenho > Resultados da pesquisa, com a data em Últimos 16 meses (o máximo que o relatório mostra), ordenando por impressões. Procure a pergunta que aparece muito e quase ninguém clica, e comece pelas páginas entre o 8º e o 15º lugar: elas já estão na beira da primeira página. A correção é colocar essa pergunta, igualzinha, como subtítulo da página que já aparece, e respondê-la nas duas primeiras frases. No exemplo dele, a busca “auditoria seo técnica revelou problemas, por onde começo” apareceu 54 vezes em terceiro lugar e ninguém entrou.

Fontes: https://www.instagram.com/reel/DYURNDAOeGE/ , https://www.instagram.com/p/DdBzs4gHMRK/ , https://www.instagram.com/reel/DeoolL0TDpK/ e https://www.instagram.com/reel/DgpfUW0P_D1/

## Poda de páginas: menos página, mais tráfego

O aprendizado mais repetido da revisão completa:

- Um site foi de 90 mil para 554 mil cliques orgânicos em seis meses, sem publicar conteúdo novo — só páginas apagadas e fundidas. Impressões de 1,15 milhão para 6,55 milhões; posição média de 8,5 para 6,9.
- Um escritório tinha 19 páginas de bairro. Fundiram todas em uma e ganharam 232 posições.
- Outro caso: páginas de cidade apagadas e tráfego multiplicado por 6.

Por que funciona, na leitura dele: toda página sem motivo custa rastreamento e processamento para o Google. Quanto mais página inútil, menos ele confia no resto. Páginas de bairro que se repetem competem entre si; o Google não sabe qual ranquear e acaba não ranqueando nenhuma direito.

O teste antes de criar uma página nova: muita gente busca isso? Fala de uma coisa diferente? É bem diferente da busca principal? Tem perguntas só dela? Se a maioria não bate, aquilo não é página — é uma seção dentro de outra.

Para cada página geográfica, uma decisão: manter, melhorar, consolidar ou remover. Se ela não souber responder por que existe, é uma das duas últimas.

Dois erros clássicos na hora de arrumar:

1. Copiar o mesmo texto trocando só o nome da cidade.
2. Redirecionar tudo para a home, em vez da unidade que atende aquela região.

Para ver quantas sobram no seu site: Search Console, relatório de Páginas, procure “Rastreada, mas não indexada”.

Fontes: https://www.instagram.com/p/DbLJ59DHKoY/ , https://www.instagram.com/p/DbsjDDsCuCK/ e https://www.instagram.com/p/DcgILrjnHDA/

## Redesign derruba tráfego — e não é o layout

Dois negócios refizeram o site e caíram 44% e 58%. Outro par de casos: um caiu de 765 mil para 426 mil visitas orgânicas; o outro, de 413 mil para 172 mil. Juntos, 580 mil visitas por mês que sumiram.

Os culpados de sempre: URLs trocadas sem redirect, conteúdo cortado, títulos refeitos, páginas que sumiram. O layout não é o vilão. Vai fazer um redesign? Faça o site bonito sem derrubar o tráfego: mapeie URLs, preserve títulos e conteúdo, redirecione o que mudou e confira tudo no Search Console antes e depois.

Fonte: https://www.instagram.com/p/DbDfF1fgL0E/ e https://www.instagram.com/p/DcTLmdwHD3G/

## Priorizar erros: 10 mil erros, corrija uns 200

Todo site que passa no Screaming Frog cospe milhares de erros. Mas o programa lista por quantidade, não por importância. Ele não sabe quais páginas dão cliente.

Antes de corrigir qualquer coisa, jogue o erro numa de 4 caixas: arruma agora (página que dá dinheiro travada), arruma depois (atrasa o crescimento, mas não é urgente), só monitora (pode virar problema, hoje não muda nada) e ignora (erro em página que ninguém acessa).

A pergunta que decide tudo: esse erro está numa página que traz cliente? O mesmo título duplicado é urgente na página de vendas e ignorável numa tag velha. Relatório limpo não é a meta. Zerar os erros não traz cliente. Arrumar as 5 páginas certas, sim.

Fonte: https://www.instagram.com/p/DbSylgbFOrX/

## As 20 coisas antes de lançar o site

Post de 13 de outubro de 2026, com 887 curtidas, que virou checklist de lançamento (detalhe no arquivo 08):

1. Título único em cada página
2. Meta description em cada página
3. Um H1 só por página
4. URLs curtas e com palavras, sem números aleatórios
5. Sitemap.xml
6. Robots.txt
7. Tag canonical
8. Dados estruturados do negócio (Schema LocalBusiness ou Organization)
9. Open Graph, para o link aparecer bonito no WhatsApp
10. Favicon
11. Texto alternativo em todas as imagens
12. Imagens em WebP e comprimidas
13. Lazy loading nas imagens
14. Página 404 que leva o cliente de volta
15. Redirecionamento 301 de http para https
16. Versão com e sem www apontando para o mesmo lugar
17. Links internos entre as páginas
18. Nome, endereço e telefone iguais aos do Perfil do Google
19. Página Sobre dizendo quem está por trás do negócio
20. Tag do Search Console e do Google Analytics instaladas

Nada disso garante primeira posição. Mas sem isso, você nem entra na disputa.

Fonte: https://www.instagram.com/p/Debu6ovFCnU/

## Site novo: zero visita no primeiro mês

Post de 8 de dezembro de 2026. Um site novo pode levar algumas semanas para ser notado — o próprio Google diz isso. Enquanto isso, a checagem é a lista de lançamento acima, com três pontos novos:

1. **Libere o OAI-SearchBot no robots.txt** — é o robô da busca do ChatGPT. O GPTBot já estava na lista de crawlers de IA para liberar; o OAI-SearchBot é o que alimenta a busca, e bloquear ele tira o site das respostas do ChatGPT.
2. **O Search Console passou a mostrar os cliques que vêm da IA** — desde dezembro de 2026, dá para medir esse tráfego no relatório, em vez de só suspeitar dele.
3. **Não conte com o llms.txt para o Google** — a busca do Google ignora esse arquivo. Ele continua listado nos checklists de acesso de IA, mas não é ele que faz o Google enxergar o site; o que vale é robots liberado, sitemap enviado e HTML que não depende de JavaScript.

Tem mudança que aparece em horas, e outras levam meses. Site pronto não é site visitado: depois da checagem, é dar tempo para ele.

Fonte: https://www.instagram.com/reel/Dgrz9SazRol/

## Ferramentas de SEO técnico que ele usa

As 8 que, segundo ele, separam amadores de profissionais:

1. Google Search Console — rastreamento, indexação, Core Web Vitals e performance na busca.
2. Screaming Frog — crawl completo, links quebrados, redirecionamentos e conteúdo duplicado.
3. Semrush — auditorias técnicas, saúde do site e priorização de problemas.
4. Ahrefs — backlinks, auditoria de site e diagnóstico de crawl.
5. PageSpeed Insights — Core Web Vitals, performance de página e mobile.
6. Sitebulb — auditoria visual, arquitetura do site e links internos.
7. SE Ranking — auditoria técnica, posições e monitoramento.
8. Rich Results Test — validação de Schema e dados estruturados.

A diferença entre amador e profissional, na visão dele, não é talento. É ter o processo e as ferramentas certas para achar o problema antes que ele derrube o tráfego.

Fonte: https://www.instagram.com/p/Dap3Cj-nF3n/

Outras ferramentas gratuitas citadas para auditoria: Ahrefs Webmaster Tools, GTmetrix, Siteliner, Detailed, Page Analytics (extensão do Chrome que mostra GA4 + Search Console direto na página), LinkGap.io (backlinks que o concorrente tem e você não) e pageaudit.com (densidade de palavras do concorrente).

## Site gerado por IA em 10 minutos: o que falta

Ele testou o ChatGPT Sites: o site ficou pronto em 10 minutos, gera, hospeda e publica. O problema é o que ele não faz: você não controla title, description, dados estruturados nem nada que decide se você aparece na busca e nas respostas de IA. E o endereço nasce num subdomínio que não é seu. Site no ar não é o mesmo que negócio encontrável.

Fonte: https://www.instagram.com/p/DcQoeIaFCL8/

## Site feito com IA que o robô lê em branco (caso Lovable)

Post de 16 de dezembro de 2026. Um dono refez o site inteiro numa ferramenta de IA que monta site conversando (Lovable) e os contatos caíram de 30–50 por mês para zero; ao voltar o site antigo, os contatos voltaram. A explicação relatada: para os robôs, só a página inicial chegava pronta — as demais chegavam como folha em branco, porque o texto só era montado na tela de quem visita. O Google até espera o JavaScript montar a página, mas numa fila; ChatGPT e Claude quase nunca esperam (testes de 2026 citados por ele, Search Engine Land e Tygart Media). Isso reforça, com caso e diagnóstico, a regra já registrada de entregar HTML que não depende de JavaScript.

Diagnóstico em 2 passos: (1) no computador, abrir o site, exibir o código-fonte da página e procurar uma frase própria (Ctrl+F) — se não achar, há robô lendo folha em branco; (2) no Search Console, Inspeção de URL, testar o URL publicado e abrir "Ver página testada" para ver o que o Google viu. Correção: pedir a página pronta no servidor (renderização no servidor), como o próprio Google recomenda. Ressalva de plataforma: segundo ele, desde 13 de maio de 2026 site novo no Lovable já sai pronto do servidor e os antigos mandam uma cópia pronta aos robôs verificados — quem está fora dessa lista ainda vê pouco, então conferir caso a caso em vez de presumir.

Fonte: https://www.instagram.com/reel/DhAbY2Yz-vY/

## As 10 coisas técnicas (reel de 17 de dezembro de 2026)

A lista repete o básico já registrado (robots.txt sem fechar o site inteiro, noindex esquecido no CMS, renderização no servidor, canonical nas páginas parecidas, 301 do endereço antigo direto para o novo, mesmo nome do business em todo lugar, Bing AI Performance). Dois detalhes acionáveis que ainda não estavam escritos assim: link interno com âncora que diz o nome do serviço, nunca "clique aqui"; e Schema LocalBusiness com `sameAs` ligando o site aos perfis oficiais. E página que não existe mais responde 404 de verdade, nunca uma página vazia.

Fonte: https://www.instagram.com/reel/DhDR8H5ve9z/

## Migração de endereço sem mapeamento: o caso da queda de 84%

Post de 23 de dezembro de 2026, caso relatado: o cliente mudou o site de endereço e os cliques vindos do Google caíram de cerca de 50 por dia para 8 (−84%). A sequência de recuperação aplicada, sempre com o sim do dono antes de cada correção: ler o site inteiro; redirecionar (301) o endereço antigo para o oficial; título, descrição e canonical em cada página; página que não existe respondendo 404 de verdade; sitemap arrumado; textos repetidos juntados e blog organizado por assuntos (6, no caso); home e blog entregues prontos no servidor, em HTML; e a ficha da empresa nos dados estruturados. Resultado relatado: +375% em uma semana. A lição que fica: mudar o site sem mapear antes o que já trazia cliente é o jeito mais rápido de sumir do Google — o mapeamento de URLs e redirects vem antes da troca, não depois da queda.

Fonte: https://www.instagram.com/reel/DhSocysTgX_/

## O que fazer

- Comece toda auditoria pelo básico: title, meta description, H1, hierarquia de headings, canonical, robots e sitemap.
- Leia o Search Console antes de criar conteúdo novo: rastreamento, indexação, striking distance e consultas com impressão alta e CTR baixo. Exporte as URLs de “Rastreada, mas não indexada”, categorize a lista e separe “erro meu, vale corrigir” de “o Google está tratando certo, ignore” antes de produzir página nova.
- Consolide páginas repetidas e redirecione para a página certa, nunca tudo para a home.
- Em redesign, preserve URLs, títulos e conteúdo; mapeie redirects antes de publicar.
- Priorize erros por impacto em páginas que trazem cliente, não por quantidade.
- Em site feito com IA ou que monta o texto só no navegador, teste o código-fonte (Ctrl+F numa frase própria) e a Inspeção de URL do Search Console ("Ver página testada"); se o robô vê folha em branco, exija a página pronta no servidor.
- Link interno com âncora descritiva (nome do serviço), nunca "clique aqui"; Schema LocalBusiness com `sameAs` para os perfis oficiais.

## O que NÃO fazer

- Não criar uma página por bairro, telefone ou palavra, com o mesmo texto trocando só o nome da cidade.
- Não trocar URLs, apagar páginas e refazer títulos sem redirect.
- Não tentar zerar um relatório de milhares de erros sem priorizar.
- Não pedir dica genérica para a IA sem colar o dado real do site.
- Não confundir site bonito com site compreensível: H2 usado como filtro e heading vazio são labirinto para o robô.

## Checklist rápido deste tema

- [ ] O Google consegue entrar e ler o site?
- [ ] Sitemap enviado e atualizado?
- [ ] Robots.txt liberando o que precisa aparecer?
- [ ] Canonical alinhado com links internos, redirects e sitemap?
- [ ] Title, description e H1 únicos e corretos em cada página?
- [ ] Schema validado no Rich Results Test?
- [ ] Páginas “rastreada, mas não indexada” exportadas, categorizadas (RSS, paginação, UTM, duplicata, página real) e decididas (manter, melhorar, consolidar ou remover), com padrões gerados por máquina investigados?
- [ ] Páginas em striking distance (posições 4–15) otimizadas antes de criar conteúdo novo?
- [ ] Redirects mapeados antes de qualquer redesign ou troca de URL?
- [ ] Código-fonte contém o texto principal (não é folha em branco para o robô) e a Inspeção de URL confirma o que o Google viu?
- [ ] Âncoras internas descritivas e `sameAs` ligando o Schema aos perfis oficiais?
- [ ] Search Console e Analytics instalados e monitorados?

O checklist completo, com os 3 cenários (construir, auditar, pré-entrega), está no arquivo 08.
