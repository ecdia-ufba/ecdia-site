# Site da ECD-IA · UFBA

Site da Especialização em Ciência de Dados e Inteligência Artificial (Departamento de Estatística, IME/UFBA), feito em [Quarto](https://quarto.org) com a identidade visual da ECD-IA.

## Editar

| Página | Arquivo |
|---|---|
| Início | `index.qmd` |
| Sobre o curso | `sobre.qmd` |
| Disciplinas | `disciplinas.qmd` |
| Corpo docente | `docentes.qmd` (fotos em `img/docentes/`) |
| TCC | `tcc.qmd` (modelos LaTeX, Overleaf e Word em `downloads/`) |
| Seleção 2027 | `selecao.qmd` (edital em `downloads/`) |
| Perguntas frequentes | `duvidas.qmd` |
| Contato | `contato.qmd` |

Menu, rodapé e fontes: `_quarto.yml`. Cores e estilos: `styles/ecdia.scss`.

## Gerar o site

```bash
quarto preview   # pré-visualização local com recarga automática
quarto render    # gera o HTML estático em _site/
```

O conteúdo de `_site/` é o que vai para o servidor (ecdia.ufba.br). A imagem da assinatura de e-mail fica em `img/ecdia-assinatura-email.png`, no endereço `https://ecdia.ufba.br/img/ecdia-assinatura-email.png`.

## Aviso de inscrições e Overleaf

O aviso amarelo no topo de todas as páginas é definido em `website.announcement` no `_quarto.yml`: altere o texto ou apague o bloco quando as inscrições fecharem.

Os botões "Abrir no Overleaf" da página TCC usam `https://www.overleaf.com/docs?snip_uri=...` apontando para os .zip em `https://ecdia.ufba.br/downloads/`. Só funcionam depois de o site estar publicado nesse endereço.

## GitHub

A Action em `.github/workflows/publicar.yml` renderiza o site a cada envio para `main`, guarda o pacote `site-ecdia-html` (para entregar à STI) e publica a versão de revisão no GitHub Pages, em https://ecdia-ufba.github.io/ecdia-site/ (Settings › Pages › Source: GitHub Actions). Se o repositório voltar a ser privado, o GitHub Pages passa a exigir um plano pago.
