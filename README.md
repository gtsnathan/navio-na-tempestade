# Navio na Tempestade

Jogo 3D de pilotar navios gigantes no mar durante uma tempestade, feito com three.js.

Jogue aqui: https://gtsnathan.github.io/navio-na-tempestade/

Controles: W/S ou setas para velocidade, A/D para o leme, arrastar para girar a câmera. No celular, use os botões na tela.

## Navios e mar

Porta-contêineres (400 m), superpetroleiro (458 m), navio de cruzeiro (365 m), mineraleiro (362 m), porta-aviões (333 m), Titanic (269 m) e cargueiro antigo (67 m).

Quatro níveis de mar: agitado (ondas de 3,3 m), tempestade (7,5 m), ondas gigantes (13 m) e furacão (18 m). O botão do navio, no topo, abre a escolha.

## Física

- Ondas do espectro JONSWAP, com a velocidade real de águas profundas.
- Empuxo calculado em 13 seções do casco: o navio sobe, desce e caturra conforme a água que desloca.
- Balanço lateral pela altura metacêntrica, com onda, vento e força centrífuga nas curvas.
- Hélice e leme com inércia; a hélice perde força quando sai da água.
- Encostar nas ilhas ou no farol encalha o navio.

## Desempenho

A resolução baixa sozinha em aparelhos mais lentos. Para travar na qualidade máxima, abra com `?q=alta`.
