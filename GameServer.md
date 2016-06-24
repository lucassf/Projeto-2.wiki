Foi criado um projeto de servidor que permite a comunicação entre dois computadores que estejam rodando o jogo Space Invaders. Os jogos se comunicam com o servidor pela porta 9090 e o protocolo (as mensagens trocadas entre o servidor e cliente) é o seguinte:

###  Servidor -> Cliente

"START": Indica o início do jogo. Ambos os computadores estão conectados ao servidor e a partir deste momento inicia-se o jogo.  
"EXIT": Indica que um dos jogadores encerrou a conexão. É enviada para indicar o encerramento da conexão com o outro jogador.  
"MOVE x y": Indica que a nave inimiga (do outro jogador) possui velocidade horizontal x (+1, 0, -1) e que ela atirou ou não (y = 1 e y = 0 respectivamente).  
Cadeia de caracteres: É enviado após receber a mensagem "ALIEN x" de ambos os clientes. Essa cadeia possui x números onde o i-ésimo número indica se o i-ésimo alien irá atacar ou não.

###  Cliente -> Server

"BEGIN": Indica início do jogo, a partir do qual o server entrará em um loop recebendo e enviando mensagens aos dois jogadores.
"MOVE x y": Se por exemplo esta mensagem for recebida do jogo rodando no computador 1, então ela é reenviada para o computador 2 (adversário), para que ocorra a atualização dos movimentos da nave não controlada pelo jogador 2.  
"ALIEN x": Indica o número de aliens ainda presentes (não destruídos) no jogo. Isto é necessário pois o servidor gera um número aleatório para cada alien, de modo que eles atacam de modo randômico.  
"EXIT": Indica que um jogador saiu do jogo. É enviada a mensagem "EXIT" para o outro jogador.  

Para que os dois jogos ficassem sincronizados, fez-se com que a posição das naves, tiros, aliens, etc. fossem atualizados somente após receber uma resposta do servidor (as respostas possíveis são descritas acima). Ainda, o servidor envia uma resposta somente após receber requisições de ambos jogadores.  
O servidor foi desenvolvido usando Threads, de modo que mais de um par de jogadores podem se comunicar e jogar um contra o outro. Foi subdividido em duas classes:  

GameServer.java: Contém método main e é responsável por iniciar uma nova thread.  
Game.java: Implementa Runnable e contém método run() que envia e recebe mensagens para o cliente.