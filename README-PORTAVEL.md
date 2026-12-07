# Site SEO Genome — Skill portável

Skill para construir um site do zero ou auditar um site existente para ajustar ou melhorar, usando o método SEO Genome de Daniel Sócrates.

Fonte: revisão de 412 publicações de @danielsocrates.seo, de 21/11/2025 a 07/12/2026, mais https://seogenome.com/ e https://seodeentidade.com

## O que vem neste pacote

- `skill.yaml` — nome, título, descrição e categoria da skill
- `SKILL.md` — o método executável, em 6 seções
- `references/00-revisao-completa.md` — revisão completa, com cobertura e 20 aprendizados novos
- `references/00-perfil-e-aprendizados-inicial.md` — primeira síntese, com 132 posts
- `references/01-seo-tecnico-e-indexacao.md` — SEO técnico e indexação
- `references/02-seo-de-entidade-e-geo.md` — SEO de entidade e GEO
- `references/03-seo-semantico-e-conteudo.md` — SEO semântico e conteúdo
- `references/04-seo-local-e-perfil-da-empresa.md` — SEO local e Perfil da Empresa
- `references/05-autoria-confianca-e-eeat.md` — autoria, confiança e E-E-A-T
- `references/06-ia-claude-chatgpt-e-prompts.md` — IA, Claude, ChatGPT e prompts
- `references/07-atualizacoes-google-e-busca-sem-clique.md` — atualizações do Google e busca sem clique
- `references/08-checklists-construir-auditar-pre-entrega.md` — checklists passa / não passa

## Decisões da skill

- Dois modos, um mesmo método: construir do zero e auditar para ajustar ou melhorar
- Todos os tipos de site, com pilares modulares. Local só entra com endereço ou área de atendimento. E-commerce só com loja. Blog só com conteúdo editorial.
- Decisão por checklist passa / não passa + nota de 0 a 100, geral e por pilar. Nota = (itens que passaram ÷ itens aplicáveis) × 100. Faixas de referência: 90–100 excelente, 80–89 bom / satisfatório, 70–79 precisa melhorar, abaixo de 70 não recomendado entregar sem motivo claro. A interpretação final do que é satisfatório é do usuário. Itens obrigatórios que falharam são sempre listados primeiro, mesmo com nota alta.
- Método em 4 fases: Diagnóstico, Plano, Execução e Medição
- Saída em arquivo .md copiável, com o que passou, o que falhou, como corrigir e a evidência

## Como importar em outras IAs

### Muse
Copie esta pasta para `~/workspace/custom-skills/site-seo-genome/` e use `muse.skill_search` com "site seo genome".

### ChatGPT, Claude, Gemini e outros agentes
1. Crie um projeto, GPT, Gem ou agente novo com o nome Site SEO Genome
2. Cole o conteúdo de `SKILL.md` nas instruções do projeto ou agente
3. Envie os arquivos de `references/` como arquivos de conhecimento do projeto
4. Peça: "Audite este site" ou "Construa este site seguindo a skill Site SEO Genome" e informe a URL e o tipo de site

### Uso manual, sem importar
Abra `references/08-checklists-construir-auditar-pre-entrega.md` e siga o checklist do seu cenário. Abra os outros arquivos de `references/` quando precisar do porquê de cada item.

## Limites

- Cobertura: 412 de 441 publicações (93,4%). 29 publicações não foram alcançadas pela paginação.
- Vídeos e slides não foram transcritos. Legendas completas das 412 foram lidas.
- Números de cases e de estudos citados por Daniel Sócrates são os publicados por ele, não auditados de forma independente aqui.
- Ferramentas citadas são públicas e gratuitas: Search Console, Bing Webmaster Tools, Rich Results Test, PageSpeed Insights, AnswerThePublic e Google Trends. Onde um passo cita uma ferramenta específica, o objetivo está descrito em texto para uso com qualquer equivalente.
