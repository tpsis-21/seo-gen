# 06 — IA, Claude, ChatGPT e prompts

Aprendizado sintetizado de @danielsocrates.seo, com foco em construir e auditar sites. As ideias foram parafraseadas; frases curtas entre aspas são apenas evidência pontual. Fonte principal: 412 publicações analisadas entre 21/11/2025 e 07/12/2026.

## A ideia central

A maioria erra no SEO ao usar IA porque começa pelo texto. O jogo muda quando você para de pedir volume e começa a construir com estratégia: primeiro a estrutura, depois a escrita seção por seção, controlando contexto, termos e profundidade.

A mensagem não é “use o Claude para escrever tudo”. É usar o Claude como executor e revisor do método: checar, estruturar, auditar e preparar — com revisão humana. A estratégia continua sendo sua; a execução é que fica instantânea.

## Claude é o assistente favorito dele no conteúdo recente

Os títulos que mais se repetem:

- “Ei Claude, o Google não mostra meu site. Foi você que fez.”
- “Ei Claude, meu concorrente tá em primeiro. Resolve.” — o post mais curtido da amostra de dezembro, com 3.709 curtidas.
- “O Claude fica absurdo com esses 5 conectores.”
- “Claude Code sem pagar US$ 20 por mês? Dá, e tem 3 jeitos reais.”
- “O Claude gerencia meu Instagram. O Google agradece.”
- “Antes de lançar seu site, manda o Claude adicionar essas 20 coisas.”

Fonte: https://www.instagram.com/reel/DgaAHSmz8yN/ e https://www.instagram.com/p/Debu6ovFCnU/

## O erro dos prompts de SEO

A maior parte dos prompts de SEO que circulam por aí pede para a IA adivinhar o algoritmo do Google. O Prompt Mestre dele, publicado no site da SEO Genome, faz o contrário: obriga a IA a mapear a intenção de busca e as entidades do tema antes de escrever qualquer linha.

O prompt é em quatro etapas e está publicado sem cadastro e sem pedir e-mail em: https://seogenome.com/seo-semantico/dna-do-prompt/prompt-mestre/

## 7 prompts que fazem o trabalho de uma agência

O Claude Cowork abre o Chrome, entra nos sites, lê o código e devolve o resultado pronto, até em planilha. Os prompts completos estão nos slides dos posts originais; o que dá para fazer, segundo ele:

- Achar as lacunas de conteúdo do concorrente.
- Auditar o Schema da sua página e gerar o JSON-LD.
- Listar palavras-chave locais de alta intenção.
- Comparar o seu negócio com os concorrentes.
- Escrever publicações para o Perfil da Empresa.
- Montar um plano de postagem baseado no que o concorrente faz.
- Fazer a pesquisa de palavra-chave inteira.

Duas ressalvas honestas, que o post original não faz: o Cowork faz parte dos planos pagos do Claude, não é gratuito; e o Ahrefs do último prompt é ferramenta paga à parte. E o mais importante: isso não substitui quem entende de busca. Substitui as 40 horas de trabalho braçal que impedem a maioria dos negócios locais de fazer SEO.

Fontes: https://www.instagram.com/p/Db7-ssnjAgo/ e https://www.instagram.com/p/DdTtsjpHLhE/

## 9 prompts de ChatGPT para SEO e AEO

Outro carrossel lista 9 prompts práticos para otimizar etapas que realmente impactam posicionamento e visibilidade em mecanismos de IA:

- Meta descriptions que aumentam CTR.
- FAQs otimizadas para snippets e IA.
- Subtítulos estratégicos (H2 e H3).
- Otimização para AEO.
- Títulos com potencial de clique.
- Resumos para newsletter.
- Análise competitiva de conteúdo.
- Estratégias de links internos.
- Identificação de gaps de conteúdo.

Fonte: https://www.instagram.com/p/DZ978EonEIy/

## Prompt pronto: FAQ + Schema FAQPage

Um dos poucos prompts transcritos na legenda, em 29 de abril de 2026, em duas partes:

**Prompt 1 — gerar perguntas FAQ:** a IA assume o papel de especialista em SEO semântico e atendimento do nicho, recebe o negócio em uma linha, a cidade, a URL da página principal e o tema central, e lista 10 perguntas que um cliente faria a uma IA antes de contratar — preço, prazo, garantia, comparação, processo, requisitos e a dor que o cliente quer resolver. Para cada pergunta, uma resposta direta de 2 a 4 frases, em pt-BR, mencionando a cidade quando fizer sentido, em tabela com pergunta, resposta e por que ela importa. Sem perguntas genéricas.

**Prompt 2 — gerar Schema FAQ em JSON-LD:** a IA assume o papel de especialista em Schema.org, recebe as perguntas e respostas, e devolve só o código JSON-LD pronto para validar no Google Rich Results Test e colar dentro de uma tag `<script type="application/ld+json">` no `<head>` da página — com context, FAQPage, inLanguage pt-BR e mainEntity com Question e acceptedAnswer.

Fonte: https://www.instagram.com/reel/DXtbOx0F_pQ/

## Prompt de redação seção por seção

Post de 13 de dezembro de 2026. O princípio já estava nesta skill (nunca pedir o artigo inteiro de uma vez); o post detalha o prompt de redação que ele atribui às agências:

1. Colar o prompt numa IA e trocar o espaço reservado pela outline do artigo: H1, H2, H3 e as perguntas reais do Google.
2. A IA escreve só a primeira seção (o H2 com seus H3) e pergunta se pode continuar; aprovar seção a seção até o fim.

Regras que o prompt impõe à IA, resumidas: distribuir os termos relacionados ao longo dos H3, sem concentrar tudo num parágrafo; manter a centralidade tópica (cada parágrafo reforça o tema da seção, sem desvio); desambiguar termos com mais de um significado, deixando o contexto claro; não usar travessão; parar ao fim de cada seção e aguardar confirmação; manter tom e profundidade consistentes entre as seções.

Por que funciona, na leitura dele: pedir tudo de uma vez mistura intenções de busca e dilui o tema; seção por seção, cada parte fica presa no assunto dela. Estrutura antes de volume de texto.

Fonte: https://www.instagram.com/p/Dg5GlkRJXTy/

## Comandos do ChatGPT que trazem cliente, não texto bonito

A maioria usa o ChatGPT como máquina de escrever. Pede o post, pede o e-mail, acabou. Só que ele não foi feito para escrever no seu lugar. Foi feito para ler o que você não tem tempo de ler.

Os 23 comandos que ele cita pedem um anexo: você cola o robots.txt, o sitemap, o log do servidor, o print do PageSpeed, a planilha de 500 URLs, a transcrição da call. E aí ele para de opinar e começa a apontar.

Dois destaques: o comando 7 pega o que o seu cliente digita no Google antes de comprar, da primeira dúvida até a decisão — cada resposta dessas é uma página que vende enquanto você dorme. E o comando 19 é o teste mais desconfortável: peça para o ChatGPT citar as 5 melhores empresas do seu nicho e explicar cada escolha. Se o seu nome não aparece, o problema não é o seu texto.

Fonte: https://www.instagram.com/p/Dcs7g3AFC_d/

## Ver por dentro do ChatGPT o que ele perguntou e citou

Dá para ver, por dentro do ChatGPT, quais perguntas ele realmente fez e quais sites ele usou para montar a resposta. Está no Network do navegador, de graça, em poucos minutos:

1. Abra o ChatGPT e faça a pergunta que o seu cliente faria.
2. Copie o código que aparece na URL, depois do `/c/` — é o ID da conversa.
3. Botão direito, Inspecionar, aba Network. Cole o ID no filtro e recarregue a página.
4. Abra o segundo arquivo na aba Response e copie o JSON.
5. Cole esse JSON no fim do prompt decodificador e mande de volta para o ChatGPT.

O que volta são as perguntas paralelas que a IA abriu a partir da sua, os sites que sobreviveram para virar fonte e a estrutura de conteúdo que ela espera encontrar, com H1, H2 e H3. Isso é o mapa do que a IA considera relevante no seu tema hoje. Quem escreve com esses termos e essa estrutura tem chance de ser citado. Quem escreve no escuro disputa no susto.

Fonte: https://www.instagram.com/p/Ddgi6lHHPho/

## Claude para auditar conteúdo antigo

Seu conteúdo antigo pode voltar a ranquear, e o Claude faz a auditoria para você. A maioria reescreve o blog do zero. Você não precisa. Dá para auditar um artigo de cada vez e descobrir exatamente o que melhorar, em minutos. As 4 auditorias:

- **Voz da marca:** seu conteúdo soa sempre como você?
- **Comparação de cobertura:** o que os concorrentes têm e você não?
- **Atualização:** o que envelheceu no texto (estatísticas, ferramentas, “tendências atuais”)?
- **AEO / recuperabilidade por IA:** o ChatGPT e o Google IA conseguem te citar?

O segredo não é fazer tudo de uma vez. É pegar uma auditoria e um artigo, rodar hoje, salvar como atalho e reutilizar no próximo. É assim que conteúdo velho vira tráfego novo.

Fonte: https://www.instagram.com/p/DaK0TVilNY8/

## Claude para diagnosticar o Search Console

Pegue o relatório de estatísticas de rastreamento do Search Console, cole no Claude com um comando de diagnóstico, e ele devolve nota de saúde, problemas priorizados e passo a passo de correção. O mesmo vale para cruzar dados do Search Console com IA e virar um diagnóstico técnico claro, com ações práticas. Não é sobre SEO avançado. É sobre parar de operar no escuro.

Fontes: https://www.instagram.com/reel/DYRuoicukFm/ e https://www.instagram.com/reel/DaAiQ0ZuNw-/

### Dois diagnósticos com dado exportado do Search Console

Posts de 8 e 10 de dezembro de 2026 reforçam o mesmo padrão: exportar o dado real e pedir à IA uma classificação acionável, com proibição de inventar.

- **Perguntas longas (exportação de Desempenho):** separar as buscas com 5 palavras ou mais e as que são perguntas (como, quanto, qual, onde, vale a pena); juntar as que pedem a mesma resposta; para cada grupo, mostrar a pergunta como o cliente escreve, impressões, posição média e a página que aparece hoje; ordenar por impressões; não inventar nada fora do arquivo. Depois, mandar a página atual e pedir quais perguntas ela não responde — cada pergunta que falta vira seção própria, com a resposta já na primeira linha. Ver o contexto da atualização de dezembro no arquivo 07.
- **URLs não indexadas (exportação de Páginas):** categorizar a lista de “Rastreada, mas não indexada”, entregar tabela categoria/quantidade/%, causa e gravidade por categoria, a divisão “corrigir” versus “o Google está certo, ignore”, as páginas reais para investigar e os padrões gerados por máquina. Detalhe no arquivo 01.

Fontes: https://www.instagram.com/reel/Dgr_XRkzHm_/ e https://www.instagram.com/p/DgxDSmKGD5R/

## Gemini cuidando do Perfil da Empresa

O Google conectou o perfil da empresa ao Gemini: atualiza horário, telefone, link de agendamento e fotos só falando; responde avaliação uma por uma, resume o que os clientes mais reclamam, cria e agenda publicação de oferta e de evento, e mostra impressões, pedidos de rota e as palavras que o cliente digitou para te achar. Só funciona para quem é dono ou gerente de um único perfil verificado.

Fonte: https://www.instagram.com/p/Dcqe4g7HOH8/

## Ferramentas gratuitas do Google para IA

As 8 que valem o tempo, segundo ele:

1. Google AI Studio — o hub de tudo.
2. Pomelli — lê seu site e monta o DNA da marca.
3. Google Opal — mini-apps de IA sem código.
4. Antigravity — o agente de desenvolvimento.
5. Google Flow — 150 créditos de vídeo por mês.
6. Mixboard — concept board com IA.
7. Gemini Notebook — vira especialista nos seus arquivos.
8. Gemini CLI — o Gemini dentro do terminal.

Em 5 delas ele marca o “NO SEO”: onde a ferramenta deixa de ser brinquedo e vira trabalho. Pomelli virando auditoria de entidade, Opal virando linkbait, Antigravity virando commit. E sobrou uma nona que quase ninguém abre: a API do Knowledge Graph — é ela que responde se o Google já reconhece a sua marca como entidade, ou se ela ainda é só mais um site.

Fonte: https://www.instagram.com/p/DdoNzFBjAL-/

### Pomelli, do Google Labs

O Google lançou uma ferramenta que faz post, anúncio e foto de produto de graça. Chama Pomelli, é do Google Labs com a DeepMind. Você cola o link do seu site e ele lê tudo: tom de voz, cores, fontes e estilo de imagem — o Google chama isso de DNA da marca. A partir daí ele cria os anúncios e posts sozinho, já na cara da sua marca. Tem também um estúdio de fotos, que faz seu produto parecer fotografado em estúdio profissional. E monta um manual de marca completo, com cores, tipografia e uso do logo.

Estava só em quatro países e em inglês. Desde março abriu para mais de 170 países e já funciona em português. É grátis enquanto está em beta, com limite de 300 imagens por mês e sem pedir cartão.

Atenção: o post gerou ceticismo nos comentários sobre disponibilidade no Brasil e qualidade das saídas — vale testar antes de recomendar.

Fonte: https://www.instagram.com/p/Db20qbVnOkO/

### Opal, do Google Labs

O Google tem uma ferramenta gratuita que monta app e automação com você escrevendo em português. Chama-se Opal, do Google Labs. Você descreve a ideia e ele encadeia sozinho as etapas: buscar na web, ler um texto, gerar imagem, gerar vídeo, decidir o próximo passo. Roda no navegador e está no Brasil desde outubro de 2025. Ele montou um para SEO: busca as páginas que o Google mostra para uma palavra-chave, lê a sua e devolve o que falta. Levou 10 minutos e nenhuma linha de código.

Um aviso honesto: o Opal é experimento do Google Labs, tem limite diário e pode acabar, como aconteceu com o Whisk em abril de 2026. Serve para decidir mais rápido, não para virar sistema da empresa.

Fonte: https://www.instagram.com/p/DdR9BPllGiU/

## As 10 ferramentas gratuitas do Google

Google Analytics (quem visita e o que converte), Search Console (como o Google enxerga seu site), Trends (a demanda subindo antes de todo mundo), Keyword Planner (as palavras que seu cliente digita), Lighthouse (audita a velocidade da página), Looker Studio (transforma dado em relatório claro), Tag Manager, Gemini, AI Studio e NotebookLM (para colocar IA no fluxo). SEO não é pagar caro por ferramenta. É saber usar o que o Google já te dá de graça.

Fonte: https://www.instagram.com/p/Dag2F3QPReb/

## Claude Code: plugins e MCP de Semrush/Ahrefs

Post de 16 de dezembro de 2026, com 7 plugins para o Claude Code. Para quem vive de Google, os dois decisivos são os MCPs de dados: Semrush (palavra-chave e concorrente direto no Claude Code) com `claude mcp add semrush https://mcp.semrush.com/v2/mcp -t http` e Ahrefs (perguntar em português onde o site perde tráfego) com `claude mcp add ahrefs https://api.ahrefs.com/mcp/mcp -t http`. Os outros cinco são de fluxo: OmniRoute (liga a centenas de provedores de IA, vários com camada grátis, e troca quando um estoura o limite), Claude Mem (memória entre sessões), Headroom (comprime o lixo antes do modelo, gastando menos tokens), Claude Code Setup (plugin oficial da Anthropic que lê o projeto e recomenda hooks, skills e subagentes) e Task Observer (sugere melhorias nas skills e só aplica com aprovação). Avisos dele: Semrush e Ahrefs pedem plano pago e cada consulta gasta unidades de API do plano; os cinco primeiros têm versão grátis; cada ferramenta tem os próprios termos — não usar com código de cliente. A frase que resume: ferramenta não faz SEO sozinha, quem pergunta certo faz.

Fonte: https://www.instagram.com/p/DhAm7L7FBwd/

## O stack dele, por tarefa (post de 22 de dezembro de 2026)

Na ordem em que ele trabalha. Para ranquear: Perfil da Empresa no Google, o próprio site (a base de tudo), Rank Math e Claude Code — Rank Math em vez de Yoast porque a versão grátis já traz redirecionamentos, monitor de erro 404, schema e até 5 palavras-chave de foco por página. Para estudar o concorrente: Claude Code + Playwright, Semrush, SpyFu e GMB Everywhere. Para achar palavras-chave: Claude Code + DataForSEO (paga só o que usar, sem mensalidade), Search Console, Gemini Deep Research e a caixa "As pessoas também perguntam" do próprio Google. Para criar conteúdo: Wispr Flow (ditar em vez de digitar), Claude e ChatGPT Imagens. Para medir: Search Console, Google Analytics e Bing Webmaster Tools — o Bing porque é grátis e mostra quantas vezes o Copilot e os resumos de IA do Bing citam o site. O post não informa custo das demais ferramentas; várias são pagas — conferir antes de adotar.

Fonte: https://www.instagram.com/reel/DhQELCjzKPB/

## O que fazer

- Mapeie intenção e entidades antes de escrever qualquer linha — use o Prompt Mestre em 4 etapas.
- Anexe dado real aos prompts: robots.txt, sitemap, log do servidor, print do PageSpeed, planilha de URLs, relatório do Search Console.
- Use a IA para auditar, estruturar e revisar: Schema, FAQ, striking distance, cobertura de conteúdo, diagnóstico técnico.
- Escreva seção por seção, controlando contexto, termos e profundidade — nunca um artigo inteiro de uma vez.
- Teste o site como um cliente faria via ChatGPT: cole o link e pergunte como paciente/cliente (“atende meu convênio? abre no sábado? como marco?”). Se ele não achar, seu site não deixou isso claro.
- Se usar Claude Code, conecte os MCPs de Semrush/Ahrefs para dado de palavra-chave, concorrente e perda de tráfego dentro do fluxo — lembrando que são pagos e cada consulta gasta unidades de API; não usar plugin de terceiros com código de cliente.
- Meça o que a IA cita: AI Performance do Bing, tráfego de chatgpt.com no Analytics e share of voice por prompt.

## O que NÃO fazer

- Não pedir para a IA escrever um artigo inteiro de uma vez — ela se perde na intenção, os temas ficam rasos e o conteúdo vira mais do mesmo.
- Não pedir para a IA adivinhar o algoritmo do Google.
- Não usar a IA para inventar especialista, nem para produzir centenas de páginas sem revisão.
- Não confundir ferramenta com estratégia: ferramenta boa acelera quem já sabe o que está fazendo; para quem não sabe, ela só produz mais conteúdo que ninguém acha.
- Não tratar o Cowork do Claude como gratuito — ele faz parte dos planos pagos — nem o Ahrefs como gratuito.

## Checklist rápido deste tema

- [ ] Prompt Mestre aplicado antes de escrever (intenção + entidades primeiro)?
- [ ] Prompts com anexo de dado real, não só pergunta genérica?
- [ ] FAQ gerada a partir de perguntas reais do cliente, com Schema FAQPage validado?
- [ ] Conteúdo antigo auditado com as 4 auditorias do Claude?
- [ ] Search Console diagnosticado com IA, com problemas priorizados?
- [ ] Redação com IA feita seção por seção a partir da outline (H1/H2/H3 + perguntas reais), com centralidade tópica e desambiguação, aprovando cada seção?
- [ ] Teste do ChatGPT como cliente feito nas 5 perguntas que mais importam?
- [ ] Citações medidas no Bing AI Performance e no Analytics?
