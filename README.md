# E.T. O Extraterrestre

Projeto acadêmico desenvolvido utilizando Unity Engine e C#, inspirado em uma das cenas mais marcantes do filme E.T. O Extraterrestre.

A proposta consiste na recriação interativa de uma sequência de fuga, na qual o jogador controla Elliott e E.T. enquanto tenta escapar dos agentes do governo em um ambiente urbano.

## Tecnologias Utilizadas

- **Unity Engine:** desenvolvimento do ambiente tridimensional e integração dos elementos do jogo.
- **C#:** implementação das mecânicas e da lógica de funcionamento.
- **Unity Physics:** gerenciamento de colisões e interações físicas.
- **Scene Management:** gerenciamento da transição entre cenas.

## Principais Funcionalidades

- Movimentação contínua do jogador.
- Controle de deslocamento lateral.
- Sistema de aceleração progressiva.
- Redução de velocidade ao atingir obstáculos.
- Movimentação automatizada dos agentes por waypoints.
- Detecção e tratamento de colisões.
- Reinicialização de posições.
- Transição para a cena final.

## Arquitetura do Projeto

O código foi organizado em scripts independentes, responsáveis pelos principais sistemas da experiência.

| Script | Responsabilidade |
|---|---|
| `player.cs` | Movimentação e mecânicas do jogador. |
| `agent.cs` | Movimentação automatizada dos agentes. |
| `wall.cs` | Tratamento de colisões com paredes. |
| `endScene.cs` | Transição para a cena final. |

## Documentação Técnica

A documentação completa do projeto está disponível na Wiki do repositório, incluindo:

- Visão geral e proposta do projeto.
- Narrativa e jogabilidade.
- Cenário e identidade visual.
- Arquitetura e tecnologias.
- Diagrama de classes.
- Sistema do jogador.
- Sistema de perseguição.
- Colisões e transição de cena.
- Equipe e referências.

**[Acessar documentação completa na Wiki](../../wiki)**

## Repositório

[GitHub - Cena-E.T](https://github.com/Sleewp/Cena-E.T)
