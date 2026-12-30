# awesome-concursos-dev

> Lista curada de recursos para quem desenvolve software, dados e automações
> voltados a concursos públicos brasileiros: bancas oficiais, fontes
> primárias, datasets, APIs públicas e ferramentas abertas.

[English version](README.en.md)

Isto **não** é uma lista de cursos, apostilas ou "dicas de aprovação". É uma
lista para desenvolvedores que precisam de fontes verificáveis para construir
produtos, estudos de dados e automações sobre concursos — sem depender de
agregador de SEO, link de afiliado ou boato de edital.

## Sumário

- [Bancas organizadoras](#bancas-organizadoras)
- [Fontes oficiais e legislação](#fontes-oficiais-e-legislação)
- [Datasets](#datasets)
- [APIs públicas](#apis-públicas)
- [Ferramentas para construir](#ferramentas-para-construir)
- [Projetos do mantenedor](#projetos-do-mantenedor)
- [Critério editorial](#critério-editorial)
- [Como contribuir](#como-contribuir)
- [Licença](#licença)

## Bancas organizadoras

Páginas oficiais das organizadoras. É nelas que ficam edital, retificações,
locais de prova, gabaritos e resultados — qualquer automação deve apontar
para cá, nunca para cópia de terceiro.

- [Cebraspe](https://www.cebraspe.org.br/concursos) - Página oficial de concursos do Cebraspe, com edital, inscrição, gabaritos e resultados de cada certame.
- [Cesgranrio](https://www.cesgranrio.org.br/) - Site oficial da Fundação Cesgranrio, organizadora frequente de concursos bancários e federais.
- [Consulplan](https://www.consulplan.net/) - Site oficial do Instituto Consulplan, com editais e área do candidato dos seus certames.
- [FCC](https://www.concursosfcc.com.br/) - Portal de concursos da Fundação Carlos Chagas, comum em tribunais, fazendas e procuradorias.
- [FGV Conhecimento](https://conhecimento.fgv.br/concursos) - Página oficial de concursos da FGV Conhecimento, com editais, provas e resultados publicados.
- [FSADU](https://www.fsaduconcursos.org.br/) - Site oficial de concursos da Fundação Sousândrade, organizadora recorrente no Maranhão.
- [IBFC](https://www.ibfc.org.br/) - Site oficial do Instituto Brasileiro de Formação e Capacitação, com certames em andamento e encerrados.
- [Idecan](https://www.idecan.org.br/) - Site oficial do Idecan, organizadora de concursos municipais, estaduais e federais.
- [Instituto AOCP](https://www.institutoaocp.org.br/) - Site oficial do Instituto AOCP, com editais, gabaritos e resultados dos seus concursos.
- [Instituto Quadrix](https://quadrix.org.br/) - Site oficial do Instituto Quadrix, frequente em conselhos profissionais e órgãos federais.
- [Vunesp](https://www.vunesp.com.br/) - Site oficial da Fundação Vunesp, organizadora de concursos paulistas e de outros estados.

## Fontes oficiais e legislação

Onde a regra do jogo é publicada antes de virar notícia.

- [Diário Oficial da União](https://www.in.gov.br/) - Publicação oficial federal onde saem autorizações, editais e nomeações da União.
- [Planalto — Legislação](https://www.planalto.gov.br/ccivil_03/) - Textos oficiais e atualizados de leis federais, para citar a norma vigente e não uma cópia desatualizada.
- [PNCP](https://pncp.gov.br/) - Portal Nacional de Contratações Públicas, onde a contratação da banca costuma aparecer antes do edital.

## Datasets

Bases públicas para análise, enriquecimento e prototipação. Confira sempre a
licença e a data de atualização de cada conjunto antes de usar em produção.

- [Base dos Dados](https://basedosdados.org/) - Datalake público brasileiro com tabelas tratadas e consultáveis de diversas fontes oficiais.
- [Brasil.IO](https://brasil.io/) - Projeto aberto que coleta, limpa e publica bases públicas brasileiras em formato reutilizável.
- [Dados Abertos do Governo Federal](https://dados.gov.br/) - Catálogo federal de conjuntos de dados abertos, ponto de partida para localizar a fonte primária.
- [INEP — Microdados do ENEM](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem) - Microdados anonimizados do ENEM por edição, úteis para estudar itens, notas e desenho de prova.
- [TSE — Dados Abertos](https://dadosabertos.tse.jus.br/) - Dados eleitorais abertos do TSE, úteis para cruzar território, cargos eletivos e contexto regional.

## APIs públicas

Interfaces para integrar dados brasileiros sem raspar página que não foi
feita para isso. Respeite limites de uso e termos de cada serviço.

- [BrasilAPI](https://brasilapi.com.br/docs) - API pública e aberta com dados brasileiros como CEP, CNPJ, feriados e bancos.
- [Câmara dos Deputados — Dados Abertos](https://dadosabertos.camara.leg.br/swagger/api.html) - API oficial da Câmara com deputados, proposições, votações e eventos legislativos.
- [IBGE — APIs](https://servicodados.ibge.gov.br/api/docs/) - Documentação das APIs do IBGE de localidades, agregados estatísticos e malhas territoriais.
- [Querido Diário](https://queridodiario.ok.org.br/) - Plataforma da Open Knowledge Brasil que torna diários oficiais municipais pesquisáveis, com API pública.
- [Senado Federal — Dados Abertos](https://dadosabertos.senado.leg.br/) - Dados abertos oficiais do Senado, com senadores, matérias e votações.

## Ferramentas para construir

Ferramentas abertas úteis no pipeline típico de quem trabalha com editais,
provas em PDF e bases públicas.

- [Anki](https://apps.ankiweb.net/) - Programa aberto de repetição espaçada, referência para quem constrói ou exporta baralhos de estudo.
- [Datasette](https://datasette.io/) - Ferramenta aberta para explorar e publicar bancos SQLite como site e API de consulta.
- [DuckDB](https://duckdb.org/) - Banco analítico embutido que consulta CSV e Parquet locais, prático para microdados grandes.
- [Lychee](https://github.com/lycheeverse/lychee) - Verificador de links rápido usado no CI desta lista para detectar URL quebrada.
- [pdfplumber](https://github.com/jsvine/pdfplumber) - Biblioteca Python para extrair texto e tabelas de PDFs, como editais e cadernos de prova.
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - Biblioteca para ler, renderizar e extrair texto de PDFs em pipelines de documentos.
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) - Motor aberto de OCR para digitalizações e PDFs de prova sem camada de texto.

## Projetos do mantenedor

Transparência: os itens abaixo são do mantenedor desta lista e passam pelo
mesmo critério editorial. Nenhum outro projeto recebe destaque pago ou
posição privilegiada — a ordem é alfabética em todas as seções.

- [MetaConcursos](https://appmetaconcursos.web.app/) - App de estudos para concursos do mantenedor desta lista, com questões e acompanhamento de progresso.

Projetos locais em preparação (por exemplo, metadados de editais, exercícios
em português e calculadora de TAF) **não** entram como link enquanto não
tiverem repositório público, README e licença. Link para repositório privado
ou inexistente é exatamente o tipo de item que esta lista rejeita.

## Critério editorial

Resumo; a regra completa está em
[docs/criterio-editorial.md](docs/criterio-editorial.md).

- **Fonte primária primeiro**: banca, órgão e diário oficial antes de qualquer intermediário.
- **Utilidade para desenvolvedor**: o item precisa ajudar a construir, integrar, analisar ou automatizar — não apenas a "estudar".
- **Sem spam**: nada de curso pago, cupom, afiliado, agregador de SEO, promessa de aprovação ou link encurtado/rastreado.
- **Sem pirataria nem dado pessoal**: nada de material protegido redistribuído, gabarito vazado ou base com dados pessoais.
- **Um item por PR**, com relação do autor com o projeto declarada e descrição factual, sem superlativo de marketing.

## Como contribuir

Leia [CONTRIBUTING.md](CONTRIBUTING.md). Tarefas iniciais estão em
[docs/good-first-issues.md](docs/good-first-issues.md). Antes de abrir PR,
rode a validação local:

```bash
python3 scripts/validate.py
python3 -m unittest discover -s tests -v
```

## Licença

MIT — veja [LICENSE](LICENSE). A justificativa da escolha (MIT em vez de
CC0) está em [docs/licenca.md](docs/licenca.md). Os recursos listados
pertencem aos seus respectivos donos e têm licenças próprias; esta lista não
representa nenhuma banca, órgão ou governo.
