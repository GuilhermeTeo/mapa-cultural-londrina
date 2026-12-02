# Mapa Cultural de Londrina

Guia interativo dos teatros, museus, bibliotecas e espaços culturais de Londrina-PR, com endereço, capacidade, situação de funcionamento, rota no Google Maps, roteiro a pé pelo Centro histórico e a agenda anual dos festivais da cidade.

Projeto de Extensão I do curso de Engenharia de Software (Programa de Ação e Difusão Cultural).

## Funcionalidades

- Mapa de ruas real (Leaflet + OpenStreetMap/CARTO) com 32 espaços nas posições exatas e zoom no Centro
- Mapa simplificado de reserva, desenhado com as mesmas coordenadas, caso o mapa de ruas não carregue
- Ícones por categoria: teatros e palcos, museus e patrimônio, bibliotecas, Vilas Culturais e cinema
- Filtros por tipo e região e busca por nome ou endereço
- Ficha de cada espaço com endereço, telefone, capacidade e situação, e botão "Como chegar"
- Roteiro a pé com 5 paradas pelo patrimônio histórico do Centro
- Linha do tempo dos festivais: FILO, Festival Internacional de Música, Londrina Matsuri e Festival Kinoarte

- Seção "Sobre o projeto" com os ODS da ONU ligados ao projeto
- Prévia ao compartilhar no WhatsApp e redes sociais (`og.png`), ícone na aba, `robots.txt` e `sitemap.xml`

## Tecnologias

HTML, CSS e JavaScript em um único arquivo (`index.html`), com a biblioteca [Leaflet](https://leafletjs.com/) carregada por CDN. Sem etapa de build: pode ser publicado no GitHub Pages ou no Vercel.

## Como atualizar os dados

Os espaços ficam na lista `L` dentro do `<script>` do `index.html`. Cada item tem nome, nome curto (`s`), categoria, região, latitude/longitude, endereço, telefone, capacidade, situação e um texto curto. Os festivais ficam na lista `F`.

## Fontes dos dados

- Prefeitura de Londrina. *Perfil de Londrina 2026*: teatros, museus e bibliotecas do município (dados de 2025).
- Prefeitura de Londrina, Secretaria Municipal de Cultura. *Inventário do Patrimônio Histórico-Cultural*.
- Coordenadas e endereços das Vilas Culturais conferidos no Google Maps.
- Mapa base © OpenStreetMap e CARTO.

As informações podem mudar. Confirme horários e funcionamento com cada espaço.
