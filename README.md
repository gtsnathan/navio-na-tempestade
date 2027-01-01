# Navio na Tempestade

Jogo 3D de pilotar navios gigantes no mar durante uma tempestade, feito com three.js.

Jogue aqui: https://gtsnathan.github.io/navio-na-tempestade/

Controles: W/S ou setas para velocidade, A/D para o leme, arrastar para girar a câmera. No celular, use os botões na tela.

## Navios e mar

Porta-contêineres (400 m), superpetroleiro (458 m), navio de cruzeiro (365 m), mineraleiro (362 m), porta-aviões (333 m), Titanic (269 m) e cargueiro antigo (67 m).

Quatro níveis de mar: agitado (ondas de 3,3 m), tempestade (7,5 m), ondas gigantes (13 m) e furacão (18 m). O botão do navio, no topo, abre a escolha.

## Afundar

O botão Afundar abre as ferramentas: dinamite, onda gigante, puxar, implosão, torpedo, iceberg, canhão, mina, raio, meteoro, redemoinho, kraken e consertar. Escolha uma e toque no navio ou no mar.

O casco tem 13 compartimentos. A água entra pelos rombos conforme a pressão, passa de um para outro e muda o trim e a banda. Dentro do casco ela só sobe até o nível do mar, então com poucos compartimentos furados o navio inclina e continua flutuando. Quando a viga do casco não aguenta o esforço, o navio trinca, parte ao meio e as duas partes afundam separadas até o fundo.

Ao rachar, o casco mostra o interior (cabines, caldeiras e carga). As duas partes ficam ligadas pela quilha até o aço ceder. A tripulação e os passageiros têm 1,75 m, na escala do navio.

Tocar de novo no meteoro troca o tamanho: P, M ou G. A onda que ele levanta é proporcional (9, 24 e 52 m).

Os sons ficam em `som/`. Para trocar um som, ponha outro mp3 com o mesmo nome.

## Física

- Ondas do espectro JONSWAP, com a velocidade real de águas profundas.
- Empuxo calculado em 13 seções do casco: o navio sobe, desce e caturra conforme a água que desloca.
- Balanço lateral pela altura metacêntrica, com onda, vento e força centrífuga nas curvas.
- Hélice e leme com inércia; a hélice perde força quando sai da água.
- Encostar nas ilhas ou no farol encalha o navio.

## Desempenho

A resolução baixa sozinha em aparelhos mais lentos. Para travar na qualidade máxima, abra com `?q=alta`.
