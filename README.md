# Calculadora de Números Primos

Projeto educacional que explora a Fórmula de Willans para calcular o n-ésimo primo e o Polinômio de Euler como gerador de números frequentemente primos.
![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/prime-calculator)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/prime-calculator)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/prime-calculator)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/prime-calculator)

## Arquivos

- `willans_formula.py`: implementação demonstrativa da Fórmula de Willans.
- `euler_polynomial.py`: experimento com o Polinômio de Euler.
- `index.html`: página de apresentação para o GitHub Pages.

## Executar localmente

```bash
git clone https://github.com/gabrielaraujo-eng/prime-calculator.git
cd prime-calculator
python3 willans_formula.py
python3 euler_polynomial.py
```

A Fórmula de Willans cresce rapidamente em custo computacional. O projeto é voltado ao estudo da ideia matemática, não ao cálculo eficiente de primos grandes.

## GitHub Pages

O workflow em `.github/workflows/pages.yml` publica a página de apresentação. Para ativar a publicação pela primeira vez, abra **Settings → Pages** no repositório e selecione **GitHub Actions** como fonte.

URL esperada: <https://gabrielaraujo-eng.github.io/prime-calculator/>

## Créditos

Desenvolvido por Gabriel Lúcio de Araújo.

## Metadados e compartilhamento
A página publicada em `index.html` define título e descrição em português, URL canônica do GitHub Pages, Open Graph, Twitter Card e o favicon vetorial `favicon.svg`. A imagem social reutiliza `og-share.png`; ao substituí-la, atualize também os metadados de dimensão e texto alternativo para refletir o arquivo real. Mantenha a URL canônica sincronizada com a configuração de publicação e o `sitemap.xml`.
