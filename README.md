# Navio na Tempestade

Jogo 3D de pilotar um navio cargueiro no mar agitado durante uma tempestade, feito com three.js.

Jogue aqui: https://gtsnathan.github.io/navio-na-tempestade/

Controles: W/S ou setas para velocidade, A/D para o leme, arrastar para girar a câmera. No celular, use os botões na tela.

## Física

- Ondas do espectro JONSWAP, com a velocidade real de águas profundas.
- Empuxo calculado em 13 seções do casco: o navio sobe, desce e caturra conforme a água que desloca.
- Balanço lateral pela altura metacêntrica, com onda, vento e força centrífuga nas curvas.
- Hélice e leme com inércia; a hélice perde força quando sai da água.
- Encostar nas ilhas ou no farol encalha o navio.

## Desempenho

A resolução baixa sozinha em aparelhos mais lentos. Para travar na qualidade máxima, abra com `?q=alta`.
