# Caderno de Campo — Gestão Pecuária

Caderno de campo digital para organizar dados de propriedades, animais e manejo pecuário. A proposta resgata um projeto iniciado no IFAM em 2022, agora em formato web e com armazenamento local.

## História do projeto

A ideia original foi concebida em 2022 por **Lucas Fabiano Mourão Nascimento**, durante sua formação técnica em Agropecuária no Instituto Federal do Amazonas (IFAM), Campus São Gabriel da Cachoeira, sob orientação de David Silva Nogueira, no contexto do projeto intitulado *Criação e utilização de um aplicativo mobile para otimização de dados agropecuários*.

A versão web de 2026 é uma reimplementação do conceito original para portfólio. Não é o código original de 2022 nem um produto oficial do IFAM.

## Funcionalidades

- Dashboard com indicadores, composição do rebanho, agenda, movimentação financeira semestral e animais em acompanhamento.
- Cadastro de animais de múltiplas espécies e propriedades.
- Ficha individual com identificação, histórico sanitário e reprodutivo, pesagens, evolução de peso e impressão.
- Registro de nutrição, tarefas de manejo, receitas e despesas.
- Cadastro e gestão de lotes por propriedade, ocupação e transferência de animais entre lotes.
- Inventário de insumos, entradas e saídas, saldos calculados e alertas de reposição.
- Indicadores de peso e ganho médio por espécie, baseados em dados cadastrados.
- Filtros de propriedade, espécie, situação e lote; pesquisa e ordenação de animais.
- Exportação de CSV, backup e restauração por JSON.
- Relatório resumido com impressão ou salvamento em PDF pelo navegador.
- Interface responsiva e dados demonstrativos fictícios.
- Busca global por módulo, animal, propriedade, lote ou insumo, com atalho Ctrl/Cmd + K.
- Guia rápido e página de apresentação da idealização original e reconstrução web.

## Executar

Extraia o projeto e abra `index.html` em um navegador moderno. Não há dependências externas, compilação ou servidor obrigatório. Para execução via HTTP local, na pasta do projeto:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Publicação

Este projeto é estático e pode ser hospedado no GitHub Pages. Coloque `index.html`, `css/`, `js/` e este README na raiz do repositório e configure o GitHub Pages para publicar a partir da raiz do branch escolhido. A publicação efetiva depende do acesso à conta GitHub do autor.

## Estrutura

```
index.html
css/style.css
js/app.js
README.md
```

## Atualizações 1.2 a 1.5

Importa backups das versões 1.0 e 1.1 e migra os lotes existentes por propriedade. A nova versão grava o esquema de backup 2; versões antigas não reconhecem esse esquema. Exporte o backup da versão anterior antes de atualizar. Em um navegador/origem diferente, importe o JSON para recuperar os registros.

As versões 1.3 e 1.4 mantêm o formato de backup da 1.2. A 1.4 apresenta uma linguagem visual de caderno de campo. A 1.5 adota o título descritivo Caderno de Campo — Gestão Pecuária, sem marca comercial. Mantém o armazenamento e o formato de backup das versões anteriores.

O estoque é atualizado por entradas e saídas registradas manualmente, com verificação de saldos não negativos por data. O módulo de nutrição não desconta o saldo automaticamente. O peso atual é derivado da última pesagem quando há histórico. Indicadores são descritivos, sem metas zootécnicas automatizadas.

## Privacidade e limites

- A versão 1.5 é um protótipo de portfólio, não um sistema de produção validado.
- Os dados ficam no armazenamento local do navegador. Não há backend, conta de usuário, sincronização entre dispositivos, backups automáticos ou autenticação.
- O armazenamento pode ser apagado pelo navegador. Use a exportação de backup para preservar registros.
- Os registros iniciais são fictícios. Nenhuma recomendação veterinária é automatizada.
- Os dados reais não devem ser incluídos no repositório público.

## Autoria

Idealização original: Lucas Fabiano Mourão Nascimento (2022).
Reimplementação web: 2026.
Versão: 1.5.0.

A escolha da licença de distribuição fica a critério do titular do projeto.

## Testes de lógica

Execute `node tests/smoke.cjs` com Node.js instalado. O teste usa um DOM simulado para verificar a geração de telas, dados, filtros, migração do backup, saldos e indicadores. Não substitui testes de interação e layout em navegador real.
