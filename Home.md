### RoundRobin <br><br>


Escalonamento Round-Robin

duração do processo = tempo de surto


Topicos:
- Contador do Tempo -> vem depois do while, quando while == falso quer dizer que não
tem mais processos na fila. Precisamos saber qual será a chave lógico do while;

Fluxo>
- Verificar os eventos de chegada e depois I/O 

- Verificar se tem processo na fila, Verificar todos os processos de entrada (P1, P2, P3, etc) 
e comparar o tempo de entrada com o tempo atual do programa. Por exemplo, P3 entra no TEMPO 0 vai direto
pra CPU ja que nao tem ninguem na fila (Se cpu vazia, fila de indice 0 vai pra cpu).

- Atenção ao quantum em relação a quantas vezes ele pode rodar cada vez que entra na CPU (por exemplo,
quantum 4 significa que ele vai entrar até 4 vezes na CPU); -> logica para que quando o quantum acabar, tirar ele da fila;

<br><br><br><br>






|Integrantes|RA|
|:-|-|
Camylla Dias| 22.217.005-2|
Evelyn Santana| 22.219.002-7|
Gustavo Velecio| 22.120.044-7|
Gustavo Versolato| 22.120.074-4|
Patricia Helena| 22.120.042-1| 