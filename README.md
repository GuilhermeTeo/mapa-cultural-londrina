# Guia Cultural de Londrina

Guia interativo dos teatros, museus, bibliotecas e espaços culturais de Londrina-PR, com endereço, capacidade, situação de funcionamento, rota no Google Maps, roteiro a pé pelo Centro histórico e a agenda anual dos festivais da cidade.

Projeto de Extensão I do curso de Engenharia de Software (Programa de Ação e Difusão Cultural).

## Funcionalidades

- Reel de destaques no estilo de mostra de cinema: 8 espaços em quadros de tela cheia, com foto, ficha técnica e fatos
- "Ver informações" abre a ficha do espaço: endereço, telefone, capacidade, situação e "Como chegar" (Google Maps)
- Link próprio para cada espaço (ex.: `/#ouro`), com botão "Copiar link"
- "Todos os espaços": os 32 espaços com filtro por tipo, busca, contador e "Limpar filtros"
- Programação do ano com 13 eventos (FILO, FIML, Matsuri, Kinoarte, ExpoLondrina, Festival de Dança e outros), com calendário por mês
- Seção "Sobre o projeto" com os ODS da ONU e créditos das fotos
- Prévia ao compartilhar (`og.png`), ícone na aba, `robots.txt` e `sitemap.xml`

## Tecnologias

HTML, CSS e JavaScript em um único arquivo (`index.html`), sem dependências nem etapa de build. Pode ser publicado no GitHub Pages ou no Vercel.

## Design

Revisado com a skill [Impeccable](https://impeccable.style/) (duas rodadas de crítica pelas heurísticas de Nielsen, nota de 26 para 29 de 40, e detector de anti-padrões sem alertas na versão atual). Contraste AA, navegação por teclado, ficha que fecha com Esc e suporte a "reduzir movimento".

## Como atualizar os dados

Os espaços ficam na lista `L` dentro do `<script>` do `index.html`. Cada item tem nome, nome curto (`s`), categoria, região, latitude/longitude, endereço, telefone, capacidade, situação e um texto curto. Os destaques do reel ficam em `REEL` (foto do Wikimedia Commons, autor, licença e fatos) e os festivais em `FEST`.

## Fontes dos dados

- Prefeitura de Londrina. *Perfil de Londrina 2026*: teatros, museus e bibliotecas do município (dados de 2025).
- Prefeitura de Londrina, Secretaria Municipal de Cultura. *Inventário do Patrimônio Histórico-Cultural*.
- Coordenadas e endereços das Vilas Culturais conferidos no Google Maps.
- Fotos do Wikimedia Commons, com autor e licença indicados no site.

As informações podem mudar. Confirme horários e funcionamento com cada espaço.
