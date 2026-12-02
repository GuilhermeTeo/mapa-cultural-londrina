# Mapa Cultural de Londrina

Guia interativo dos teatros, museus, bibliotecas e espaços culturais de Londrina-PR, com endereço, capacidade, situação de funcionamento, rota no Google Maps, roteiro a pé pelo Centro histórico e a agenda anual dos festivais da cidade.

Projeto de Extensão I do curso de Engenharia de Software (Programa de Ação e Difusão Cultural).

## Funcionalidades

- Mapa esquemático por regiões (Centro, zonas Norte, Sul, Leste e Oeste), com zoom no Centro
- Ícones por categoria: teatros e palcos, museus, bibliotecas, cinema e coletivos
- Filtros por tipo e região e busca por nome ou endereço
- Ficha de cada espaço com endereço, telefone, capacidade e situação, e botão "Como chegar"
- Roteiro a pé com 5 paradas pelo patrimônio histórico do Centro
- Linha do tempo dos festivais: FILO, Festival Internacional de Música, Londrina Matsuri e Festival Kinoarte

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo (`index.html`), sem dependências nem etapa de build. Pode ser publicado no GitHub Pages ou no Vercel.

## Como atualizar os dados

Os espaços ficam na lista `L` dentro do `<script>` do `index.html`. Cada item tem nome, categoria, região, endereço, telefone, capacidade, situação e um texto curto. Os festivais ficam na lista `F`.

## Fontes dos dados

- Prefeitura de Londrina. *Perfil de Londrina 2026*: teatros, museus e bibliotecas do município (dados de 2025).
- Prefeitura de Londrina, Secretaria Municipal de Cultura. *Inventário do Patrimônio Histórico-Cultural*.

As informações podem mudar. Confirme horários e funcionamento com cada espaço.
