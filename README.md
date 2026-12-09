# Fintech – Visão geral (Dashboard)

Tela de **visão geral** do projeto Fintech, um sistema de controle financeiro pessoal
(receitas, gastos, dívidas, investimentos e metas). Recriada a partir do protótipo da
Fase 2 com **HTML**, **CSS** e **Tailwind CSS**, sem JavaScript.

## Como abrir

Basta abrir o arquivo `index.html` no navegador (duplo clique).
Todos os arquivos são locais (CSS, fonte, ícones e imagens), então a página funciona sem internet.

## Estrutura

```
index.html          → estrutura da tela (HTML)
css/tailwind.css    → CSS gerado pelo Tailwind CSS v4
css/style.css       → estilos próprios: fonte, cores das categorias e gráficos
src/input.css       → arquivo-fonte do Tailwind com a identidade visual (@theme)
fonts/              → fonte Inter (licença OFL em fonts/LICENSE-Inter.txt)
img/logo.svg        → logotipo
```

## O que a tela mostra

- Saldo disponível em destaque e a ação principal **Nova transação**
- Receitas, gastos e dívidas do mês
- Gráfico de evolução do saldo (maio a outubro)
- Gráfico de gastos por categoria, com valores e porcentagens
- Progresso das metas

Os dados são fictícios e coerentes entre si: o saldo de outubro é o último ponto do gráfico,
o total por categoria soma os gastos do mês e as porcentagens fecham 100%.

## Responsividade

- **Computador:** menu lateral fixo e cartões em grade
- **Tablet e celular:** o menu vira barra superior com rolagem horizontal e os blocos ficam empilhados

## Tailwind CSS

As cores da marca e as cores com significado financeiro (receita, gasto, dívida) estão
definidas em `src/input.css` e viram classes do Tailwind, como `bg-marca-600` e `text-receita`.
Para gerar o `css/tailwind.css` de novo após mudar classes no HTML:

```
npx @tailwindcss/cli -i ./src/input.css -o ./css/tailwind.css
```
