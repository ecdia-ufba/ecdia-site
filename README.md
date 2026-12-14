# Site da ECD-IA · UFBA

Site da Especialização em Ciência de Dados e Inteligência Artificial (Departamento de Estatística, IME/UFBA), feito em [Quarto](https://quarto.org) com a identidade visual da ECD-IA.

## Editar

| Página | Arquivo |
|---|---|
| Início | `index.qmd` |
| Sobre o curso | `sobre.qmd` |
| Disciplinas | `disciplinas.qmd` |
| Corpo docente | `docentes.qmd` (fotos em `img/docentes/`) |
| TCC | `tcc.qmd` (modelos em `downloads/`) |
| Seleção 2027 | `selecao.qmd` (edital em `downloads/`) |
| Contato | `contato.qmd` |

Menu, rodapé e fontes: `_quarto.yml`. Cores e estilos: `styles/ecdia.scss`.

## Gerar o site

```bash
quarto preview   # pré-visualização local com recarga automática
quarto render    # gera o HTML estático em _site/
```

O conteúdo de `_site/` é o que vai para o servidor (ecdia.ufba.br). A imagem da assinatura de e-mail fica em `img/ecdia-assinatura-email.png`, no endereço `https://ecdia.ufba.br/img/ecdia-assinatura-email.png`.

## GitHub

A Action em `.github/workflows/publicar.yml` renderiza o site a cada envio para `main`, guarda o pacote `site-ecdia-html` (para entregar à STI) e pode publicar uma pré-visualização no GitHub Pages: ligue em Settings › Pages › Source: GitHub Actions e crie a variável `PAGES_ENABLED` = `true` em Settings › Secrets and variables › Actions. Num repositório privado, o GitHub Pages exige um plano pago (GitHub Team, gratuito via GitHub Education) ou tornar o repositório público.
