**Português** · [English](../analysis/05-naval.md)

# Naval

**Conclusão:** com custos iguais, os navios Colonials têm mais vida em 5 das 9 classes pareadas, contra 2 dos Wardens. A exceção relevante é o submarino: o Nakki Warden é melhor para emboscada.

| Classe | Colonial | Warden | Diferença de HP |
| --- | --- | --- | --- |
| Submarino | AC-b "Trident": 28.500 HP, 2 torpedos + 120 mm | Nakki: 21.275 HP, 2 torpedos + 68 mm duplo | Colonial +34% |
| Destróier / fragata | Conqueror: 46.200 HP, 2× 120 mm duplo, 68 mm duplo | Blacksteele: 41.400 HP, 2× 120 mm, 2× 68 mm, cargas de profundidade quádruplas | Colonial +12% |
| Encouraçado | Titan: 85.960 HP, 2× 150 mm triplo, 120 mm duplo | Callahan: 85.960 HP, 3× 150 mm duplo, 2× 120 mm duplo, 4× 30 mm | Empate |
| Porta-aviões | Poseidon: 78.050 HP | Mercy: 74.750 HP | Colonial +4% |
| Canhoneira | Type C "Charon": 1.850 HP | Ronan Gunship: 1.650 HP | Colonial +12% |
| Gunship | Strider: 2.300 HP, 40 mm + 30 mm, 500 básicos | Rinnspeir Ornitier: 2.050 HP, RPG duplo + 30 mm, 450 básicos | Colonial +12% (mais caro) |
| Barco de infantaria | K-81e "Sombre": 1.500 HP, 2 passageiros | Ronan Fathomer: 1.750 HP, 6 passageiros | Warden +17% |
| Barco de cerco | Type B "Lucian": 1.800 HP, mísseis | Ronan Blackguard: 2.000 HP, morteiro 250 mm | Warden +11% |
| Desembarque | Interceptor PA-12: 2.250 HP | MacConmara Shorerunner: 2.250 HP | Empate |

Dados completos em [`data/ships.csv`](../data/ships.csv).

## Encouraçados

O Titan dispara 150 mm a 27,3 tiros/min, contra 18,8 do Callahan. O Callahan compensa com o dobro de canhões de 120 mm e quatro canhões de 30 mm de convés. A vantagem naval que se sente em campo tende a vir mais de coordenação e geografia do que de stats.

## Trident × Nakki

O Nakki é menor, mais difícil de identificar no sonar e de acertar com carga de profundidade em pouca profundidade, e roda com menos tripulação. É também mais rápido submerso (8,7 contra 7,8 nós). Os torpedos são idênticos (3.512 HE, 8 a bordo, 30–150 m).

O Trident tem 34% mais vida, desce mais fundo (25 contra 20 m) e fica quase o dobro do tempo submerso (33 min 20 s contra 17 min 50 s). Também sela furos grandes sozinho com vigas.

O 120 mm do Trident é arma de superfície: 400 HE, 100–225 m, para terminar um navio aleijado ou atirar na costa depois de gastar os torpedos. Para emboscada furtiva, o Nakki é melhor. Para patrulha longa e profunda, o Trident. O Nakki é caçador, o Trident é resistência.

## Update 68 dev branch (prévia, ainda não está no LIVE)

A dev branch adiciona, para cada facção, um submarino leve e um barco leve caçador de submarinos. As páginas do wiki já existem, mas estão marcadas como conteúdo não lançado e não mostram HP, então ainda não há veredito.

| | AF-e "Palaemon" (Colonial) | Hodari (Warden) | Leitura |
| --- | --- | --- | --- |
| Armamento | 6 tubos de torpedo, MG 12,7 mm | 6 tubos de torpedo, MG 12,7 mm | Espelhados |
| Tripulação | 6 | 6 | Espelhados |
| Combustível | 200 L (44 min 27 s) | 250 L (55 min 33 s) | Warden +25% de autonomia |
| Velocidade | não informada | 12,4 nós (6,37 m/s) | Desconhecido |
| Custo | não informado | 125 Refined Materials | Desconhecido |
| HP | não informado | não informado | Desconhecido |

As notas do patch descrevem o Palaemon como barato e de curto alcance, o que bate com o tanque menor. Se ele é de fato mais barato que o Hodari só dá para conferir quando o custo for publicado.

- **Caçadores de submarino.** O Type F "Abyss Trawler" (Colonial) e o Rinnspeir Reefward Patrol Boat (Warden) têm sonar e lançador de cargas de profundidade, e nenhum dos dois é feito para combate entre navios. Só o Reefward tem página no wiki até agora: tripulação 3, 250 L de combustível, 300 Basic Materials.
- **Model-8 "Kappa".** Nova carga de profundidade para submarinos leves, com espoleta de 5 a 30 m. Não tem facção indicada, então os dois lados devem poder usar.
- **Mudanças para as duas facções.** Navios ganham acelerador como o dos aviões. Veículos não podem mais ancorar com estruturas ou veículos inimigos por perto. O oficial de mergulho passa a ver a velocidade horizontal.
- **Ajuste dos submarinos leves (os dois).** Profundidade de esmagamento 20 -> 14 m, rotação da metralhadora 90 -> 100 graus, e contatos abaixo de 14 m não podem mais ser detectados por submarinos ou caçadores.
- **Nome.** Na dev branch a classe "Infantry Boat" passa a se chamar "Light Boat". As tabelas mantêm o nome do LIVE até o lançamento.

Fontes: [Large Ships](https://foxhole.wiki.gg/wiki/Large_Ships), [Ships](https://foxhole.wiki.gg/wiki/Ships), [Nakki](https://foxhole.wiki.gg/wiki/Nakki), [Trident](https://foxhole.wiki.gg/wiki/AC-b_%E2%80%9CTrident%E2%80%9D), [Artillery](https://foxhole.wiki.gg/wiki/Artillery), [Update 68 dev branch](https://www.foxholegame.com/post/update-68-dev-branch-released), [Palaemon](https://foxhole.wiki.gg/wiki/AF-e_%22Palaemon%22), [Hodari](https://foxhole.wiki.gg/wiki/Hodari), [Reefward](https://foxhole.wiki.gg/wiki/Rinnspeir_Reefward_Patrol_Boat), [Kappa](https://foxhole.wiki.gg/wiki/Model-8_%E2%80%9CKappa%E2%80%9D)
