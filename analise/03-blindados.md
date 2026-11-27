**Português** · [English](../analysis/03-armour.md)

# Veículos e blindados

**Conclusão:** a vantagem Warden é clara em um ponto, o super tanque. Fora dele, os Colonials têm mais vida em quase todas as classes, e os Wardens têm mais velocidade, mais tipos especializados e mais armas anti-infantaria. O padrão atual é **Colonial = mais vida, Warden = mais velocidade e variedade**.

| Classe | Colonial | Warden | Leitura |
| --- | --- | --- | --- |
| Carro blindado | T3 "Xiphos": 1.250 HP, 25 refinados | V.190 "Knave": 1.500 HP, 40 refinados | Warden mais robusto, Colonial mais barato |
| Tanque leve | H-5 "Hatchet": 1.950 HP, 115 refinados | Devitt Mk. III: 1.950 HP, 120 refinados | Espelhado |
| Tanque de assalto | 86K-a "Bardiche": 4.000 HP (68 mm + MG), 165 refinados | Silverhand Mk. IV: 3.100 HP (40 mm + 68 mm), 160 refinados | Colonial +29% HP |
| Variantes de assalto | 6 modelos (Falchion, Spatha, Bardiche, Ranseur, Talos, Nemesis) | 3 modelos (Silverhand, Chieftain, Lordscar 94,5 mm) | Colonial em quantidade |
| Tanque de batalha | Lance-36: 6.250 HP, 6,25 m/s na estrada | Flood Mk. I: 5.100 HP, 7,22 m/s na estrada | Colonial +22% HP, Warden +15% velocidade |
| Super tanque | O-75b "Ares": 9.250 HP, 15.650 de armadura, 5,03 m/s | Cullen Predator Mk. III: 12.000 HP, 17.650 de armadura, 7,22 m/s | Warden com folga |
| Só Colonial | HC-2 Scorpion (tanque de infantaria), HC-7 Ballista (250 mm), tankettes T12–T20 | — | |
| Só Warden | — | King Spire (scout), Gallagher (cruiser), Noble Widow (caça-tanque, 68 mm com +75% de velocidade de projétil) | |

Dados completos em [`data/tanks.csv`](../data/tanks.csv).

## Lance-36 × Flood Mk. I

São mais parecidos do que a fama sugere. Têm o mesmo custo (50 aço, 30 AM III, 60 AM IV, 35 AM V), a mesma armadura (15.650) e o mesmo canhão de 75 mm (1.750 de dano, recarga de 6 s, 35 m). O Lance tem 1.150 HP a mais e uma metralhadora de casco com quase o dobro de dano (66–98 contra 35–52). O Flood é 15% mais rápido (7,22 contra 6,25 m/s na estrada), o que pesa para recuar e reparar.

## Ares × Predator

É o maior desequilíbrio de blindado do jogo. Com o mesmo custo (275 aço, 3 Rare Alloys etc.), o Predator tem 30% mais vida, 2.000 de armadura a mais e é 44% mais rápido. Leva ainda dois lança-granadas quádruplos de 360°. O Ares tem a vantagem do disparo duplo (3.500 de dano por salva contra 2.187 do Predator), mas o próprio wiki diz que ele é mais lento e foge pior.

## Armas anti-infantaria

Do lado Colonial, têm arma contra infantaria o Bardiche (metralhadora coaxial 12,7 mm), o Ranseur (12,7 mm), o Nemesis (lança-granadas quádruplo), o Scorpion (duas 12,7 mm), o Vulcan (lança-chamas) e o Lance-36. Fora dos tanques há as tankettes Actaeon e Vesta.

Mesmo assim, a tendência Warden é real: 10 dos 20 tanques Warden têm metralhadora, lança-chamas ou lança-granadas, contra 6 dos 17 Colonials. Toda a linha Gallagher leva metralhadora. No topo a diferença é maior: o Flood Juggernaut tem lança-chamas e o Predator tem dois lança-granadas, enquanto o Ares não tem nenhuma arma anti-infantaria.

## Relato da comunidade: "linha de tank Colonial não mata infantaria"

Um relato da comunidade diz que a linha de tank Colonial não consegue matar infantaria, então a infantaria Warden pode atirar de Cutler de dentro das trincheiras sem risco, enquanto a infantaria Colonial que atira de Venom da trincheira é morta pela metralhadora do Outlaw. Diz também que só três tanques Warden não têm arma anti-infantaria: o "HTD", o Silverhand e o Predator.

| Afirmação | O que os dados dizem | Veredito |
| --- | --- | --- |
| Só 3 tanques Warden não têm anti-infantaria | 10 dos 20 tanques Warden não têm: King Gallant, King Jester, Devitt Mk. III, Devitt Ironhide, Devitt-Caine (morteiro), Birdeater, Silverhand Mk. IV, Silverhand Lordscar, Noble Widow e Flood Stain | Contrariado |
| O Predator não tem anti-infantaria | Ele leva 2 lança-granadas quádruplos | Contrariado |
| O "HTD" não tem anti-infantaria | O wiki não lista caça-tanque pesado Warden. Os mais próximos são o Noble Widow e o Lordscar (94,5 mm), e nenhum dos dois tem metralhadora | Parcialmente verdadeiro (se for um desses) |
| O Outlaw tem metralhadora | Canhão 40 mm de cano longo + metralhadora de casco 7,92 mm. Brigand, Highwayman, Thornfall, Flood Mk. I e Chieftain também têm | Confirmado |
| Tanque Colonial não mata infantaria | 6 dos 17 têm arma anti-infantaria: Bardiche, Ranseur, Nemesis, Scorpion, Vulcan, Lance-36 | Parcialmente verdadeiro |

O centro do relato se sustenta: os Wardens têm mais tanques anti-infantaria (50% contra 35%), e os tanques principais da linha deles (linha Gallagher, Flood Mk. I) têm metralhadora. Do lado Colonial, Falchion, Spatha, Talos, Hasta e Ares levam só canhão. O exagero está na contagem: metade dos tanques Warden não tem metralhadora, e o Predator tem lança-granadas.

Contrapontos, por imparcialidade:

- **A metralhadora do Lance-36 é melhor que a do Flood.** Ela dá 66–98 de dano com +20% de velocidade, contra 35–52 com -36% no Flood Mk. I.
- **Os tanques Warden com metralhadora são mais leves.** Os Gallagher têm 2.950 HP (Thornfall 2.650). O Bardiche, que tem metralhadora coaxial, tem 4.000. O Warden paga a metralhadora com vida. É diferença de doutrina, não mesmo custo com resultado pior.
- **Trincheiras.** Quanto uma trincheira protege contra metralhadora, granada ou morteiro não está em nenhuma fonte pública usada aqui, então o cenário Cutler × Venom não dá para conferir com números. Os Colonials têm opções de tiro curvo (granadas do Nemesis, 250 mm do Ballista) que servem contra trincheira; os Wardens têm o Thornfall e o Chieftain para o mesmo papel.

Na dev branch, o carregador do 68 mm do Bardiche cai de 3 para 2. A metralhadora dele não muda.

## Relato da comunidade: "os tanques Colonial são turbinados"

Um comentário de um jogador Warden lista vantagens Colonial para argumentar que não há viés Warden. Conferido com os dados:

| Afirmação | O que os dados dizem | Veredito |
| --- | --- | --- |
| Talos com 40 m | Era 40 m até o Update 67, que reduziu para 37,5 m | Desatualizado |
| Spatha com 45 m | Verdade no LIVE. A dev branch reduz para 40 m, mas dá +20% de velocidade e recarga de 3,5 s | Verdade hoje, vai mudar |
| Stygian Bolt com 42,5 m (não efetivo até 47,5) | Esses são os números da dev branch para o aumento de alcance do **Balfour Stockade** (Warden). O alcance do Stygian Bolt não está nos nossos dados | Não verificado; os números são da arma Warden |
| Bardiche de 3 tiros com mais vida que os tanques Warden | Carregador de 3 é verdade no LIVE (dev branch: 2). 4.000 HP contra 3.100 do Silverhand. A armadura dele não está nos nossos dados | Vida e carregador confirmados, armadura desconhecida |
| "EAT de 50 metros" | Item não identificado e fora dos nossos dados | Desconhecido |
| Harpy perfeito contra veículos de logística | Quatro fuzis AT 14,5 mm (187–281). Não há dados de dano contra veículos de logística | Opinião, não dá para conferir |
| Ares no lançamento "matava tudo" | Os números da época do lançamento não estão nos nossos dados | Não dá para conferir |
| O 120 mm morre fácil para o Harbinger | O Koronides é Light Armoured com 1.000 HP. O canhão 14,5 mm do Harbinger dá 225–337 de dano AT | Plausível; sem número de dano por tipo de armadura para confirmar |

O que se sustenta: os tanques Colonial têm mais vida em quase todas as classes (veja a tabela no topo). Essa já é a principal conclusão desta página, então o comentário a confirma. O que não se sustenta: dois dos números de alcance estão desatualizados ou são de uma arma Warden. O comentário deixa de fora as vantagens Warden medidas aqui: o Predator (+30% de vida e +44% de velocidade sobre o Ares pelo mesmo custo), mais velocidade e mais tanques anti-infantaria.

## Update 68 dev branch (prévia, ainda não está no LIVE)

O assento do engenheiro dos tanques pode alternar entre modos: frente (mais velocidade máxima, menos ré), ré (o contrário), curva (raio de curva menor), mira (torre gira mais rápido) e superaquecimento (reduz o efeito de ter a esteira danificada antes de o tanque ficar imobilizado). O sistema vale para as duas facções e as notas do patch não dão números. Se o tamanho do bônus de velocidade não depender da facção, a vantagem de 15% do Flood sobre o Lance-36 na estrada continua igual em termos relativos. As notas limitam os modos aos tanques de batalha e super tanques. O Lordscar e o Talos ganham um assento "Loader" sem modos.

As notas foram atualizadas depois da primeira prévia desta página. As mudanças nos tanques:

| Mudança | Colonial | Warden | Leitura |
| --- | --- | --- | --- |
| Tanque de assalto | Spatha: alcance 45 -> 40 m, +20% de velocidade, recarga 4 -> 3,5 s, cerca de +27% de vida da armadura | Silverhand Mk. IV: manobrabilidade volta ao pré-Update 64, carregador do 68 mm 1 -> 2, chance de esteira 30% -> 25% | Os dois melhoram |
| Carregador 68 mm | Bardiche 3 -> 2 | Silverhand 1 -> 2 | Os dois ficam com 2 |
| Caça-tanque | — | Noble Widow: bônus de velocidade 75% -> 32,5%, velocidade máxima cerca de +40%, mais consumo | Troca penetração por mobilidade |
| Novo tanque de batalha AA | Lance-50 "Lampades": 68 mm + foguetes AA | Flood Veilcleave Mk. X: canhão pequeno + foguetes AA | Espelhado, ainda sem números |

O update também traz um RPG anti-tanque para cada lado: o Bolt of Zeus (Colonial, uso único, explosão em área) e o P-A-C "Bastard" Burst Launcher (Warden, três foguetes White Ash). Nenhum dos dois tem dano publicado.

Relato da comunidade (teste na dev branch, sem números): o Bastard tem alcance longo, mata infantaria e serve bem para limpar trincheira; o Bolt of Zeus precisou de 5 acertos para desabilitar os sistemas de um tanque de batalha. Desabilitar sistemas depende de chance, então um teste só não define um número. Outro relato diz que os dois RPGs combinam de forma desigual com os tanques inimigos (um que come armadura contra muita vida base, outro de dano bruto contra muita armadura). Os dados sustentam só parte da premissa: os tanques Colonial têm mesmo mais vida (Lance-36 6.250 contra Flood Mk. I 5.100), mas a armadura dos tanques de batalha é igual (15.650), e só o Predator tem mais armadura que o rival (17.650 contra 15.650). Sem o tipo e o valor de dano de cada RPG, o confronto ainda não dá para conferir.

Fontes: [Tanks](https://foxhole.wiki.gg/wiki/Tanks), [Lance-36](https://foxhole.wiki.gg/wiki/Lance-36), [Flood Mk. I](https://foxhole.wiki.gg/wiki/Flood_Mk._I), [Ares](https://foxhole.wiki.gg/wiki/O-75b_%22Ares%22), [Predator](https://foxhole.wiki.gg/wiki/Cullen_Predator_Mk._III), [Update 68 dev branch](https://www.foxholegame.com/post/update-68-dev-branch-released), [Devblog: Update 68](https://www.foxholegame.com/post/devblog-update-68-engines-of-war)
