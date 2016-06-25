O jogo é composto pelas seguintes classes principais:

**Alien:** O inimigo, contém método para sua destruição, que é ativado quando um Shot o atinge.  
**Bomb:** A bomba do alien, contém métodos para detectar colisão e se destruir.  
**Player:** O jogador. Pode se movimentar para esquerda ou direita apertando-se as setas do teclado e também atirar pressionando-se o botão S.  
**Shot:** O tiro do jogador, contém método para chamar a destruição do alien quando o atingir.  
**Sprite:** Imagens utilizado para a animação e que serão exibidas na tela.  
**Board:** A tela principal do jogo, contém os métodos que criam os jogadores, aliens, tiros e bombas. Além disso contém métodos que são chamados periodicamente em um loop e que verificam os estado atual do jogo e atualizam as posições dos inimigos, nave(s) e projetéis. A cada vez em que o loop é percorrido, ocorre um "repaint" da tela.  

Ao rodar o projeto é exibida uma tela onde o jogador pode escolher se deseja entre uma partida solo ou jogar cooperativamente com outro jogador. O modo de dois jogadores somente é possível caso o servidor esteja em execução (seu funcionamento e sua interação com o cliente é descrito na página SpaceInvaders Server).  
Caso todos os aliens sejam eliminados, é exibida uma mensagem de vitória. Caso a nave seja destruída é exibida uma mensagem de game over.

![](http://i.imgur.com/GhS5unH.png)  
Modo de jogo para 1 jogador

![](http://i.imgur.com/rvRhFT5.png)  
Mode de jogo cooperativo.