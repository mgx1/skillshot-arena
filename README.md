# SKILLSHOT ARENA

Protótipo de arena top-down para testar combate direcional em modo individual: um jogador contra um robô controlado pelo jogo.

## Controles
- **WASD / Setas:** movimentar em 8 direções.
- O personagem olha para a direção em que está andando.
- Ao soltar as teclas, ele para e mantém a última orientação.
- **H / J / K / L:** usar as quatro habilidades de teste.
- **R:** reiniciar o treino após a partida.

## Direção das habilidades
As habilidades não dependem do mouse. Cada personagem terá sua própria configuração de habilidades, incluindo tipo, direção, dano, alcance e recarga. As quatro habilidades atuais são exemplos temporários para testar disparo frontal, golpe traseiro, ataque diagonal e área ao redor.

## Adversário de treino
O robô se aproxima, recua/contorna quando está perto e dispara projéteis contra o jogador. Ele é apenas um adversário de teste; a etapa posterior será substituir esse modo por partidas online 1v1.

## Executar
Abra `index.html` em um navegador moderno. Não precisa instalar dependências nem usar servidor.

## Próximas etapas
1. Ajustar os personagens e suas habilidades individuais.
2. Adicionar animações, sprites e efeitos de combate.
3. Refinar colisões, balanceamento e comportamento do robô.
4. Implementar partidas online 1v1 e salas.
