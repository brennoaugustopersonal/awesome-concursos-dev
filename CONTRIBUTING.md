# Como contribuir

Obrigado pelo interesse. Esta lista só continua útil se cada item for
verificável e livre de spam — por isso o processo é mais rígido que o de uma
lista comum. Leia antes o [critério editorial](docs/criterio-editorial.md);
PR que viola o critério é fechado sem discussão longa, com o item da regra
citado.

## Antes de sugerir

1. **Confira se já não está na lista** e se não existe item equivalente.
2. **Confirme a URL na fonte primária**: abra o site oficial da banca/órgão/
   projeto e copie o endereço de lá. Não copie link de blog, agregador ou
   resultado de busca sem abrir.
3. **Declare sua relação com o projeto** no PR: nenhuma, autor, funcionário,
   afiliado, cliente pagante. Relação não declarada descoberta depois =
   remoção do item e bloqueio do autor.
4. **Um recurso por PR.** PR com vários itens é fechado para ser dividido —
   assim cada item pode ser aceito ou recusado sem travar os outros.

## Formato do item

Exatamente uma linha, na seção certa, em ordem alfabética:

```markdown
- [Nome](https://exemplo-oficial.br/pagina) - Descrição factual do que é e do uso para quem desenvolve.
```

- Só HTTPS, sem encurtador, sem `utm_*`, `ref=`, cupom ou qualquer parâmetro
  de rastreio/afiliado.
- Descrição de 25 a 220 caracteres, terminada em ponto, sem superlativo
  ("melhor", "imperdível", "garantido"), sem preço e sem chamada comercial.
- Descreva **para que serve para um desenvolvedor**, não para um candidato:
  "API oficial com X" vale; "ajuda você a passar" não.
- Adicione o mesmo item, na mesma posição, em `README.md` (PT) e
  `README.en.md` (EN). O CI reprova se os conjuntos de URLs divergirem.

## Validação local

Sem dependências além do Python 3.10+:

```bash
python3 scripts/validate.py            # formato, ordem, duplicados, paridade PT/EN
python3 -m unittest discover -s tests -v
python3 scripts/validate.py --online   # opcional: requisita cada URL (403/429 = aviso)
```

## O que não entra (resumo)

Curso/apostila paga, cupom, afiliado, agregador de notícias de concurso,
blog de SEO, material protegido redistribuído, questão/gabarito vazado,
base com dados pessoais, ferramenta de scraping que viola os termos da
fonte, promessa de aprovação, repositório sem licença ou abandonado, e
auto-promoção sem declaração. Detalhe e exceções em
[docs/criterio-editorial.md](docs/criterio-editorial.md).

## Link quebrado ou desatualizado

Abra issue pelo template "Link quebrado", com a URL atual e, se houver, a
URL oficial nova (conferida na fonte). Não abra PR trocando para um
intermediário porque o site oficial está fora do ar hoje.

## Licença das contribuições

Ao contribuir, você concorda que sua contribuição é licenciada sob a mesma
licença do repositório (MIT, ver [LICENSE](LICENSE) e
[docs/licenca.md](docs/licenca.md)).

## Conduta

Discuta o item, não a pessoa. Spam, astroturfing (várias contas elogiando o
próprio produto) e insistência após recusa fundamentada resultam em
bloqueio.
