**Arrays**:
Em um array, acessar um elemento é muito fácil usando o número do índice;
O processo de busca pode ser aplicado a um array facilmente.
O array pode ser usado e utilizado de forma eficiente quando armazena valores de tipo semelhante.

**Stacks (pilhas) LIFO**:
Propriedade: o último item inserido é o primeiro item que pode ser retirado da lista. São chamadas listas lifo (“last-in, first-out”). 
Existe uma ordem linear para pilhas, do “mais recente para o menos recente”. 
É ideal para processamento de estruturas aninhadas de profundidade imprevisível. 
Uma pilha contém uma sequência de obrigações adiadas. A ordem de remoção garante que as estruturas mais internas serão processadas antes das mais externas. 
Aplicações em estruturas aninhadas: – Quando é necessário caminhar em um conjunto de dados e guardar uma lista de coisas a fazer posteriormente. – O controle de seqüências de chamadas de subprogramas. – A sintaxe de expressões aritméticas. 
As pilhas ocorrem em estruturas de natureza recursiva (como árvores). Elas são utilizadas para implementar a recursividade.

**Queues (Filas) FIFO**:
É uma lista linear em que todas as inserções são realizadas em um extremo da lista, e todas as retiradas e, geralmente, os acessos são realizados no outro extremo da lista. 
O modelo intuitivo de uma fila é o de uma fila de espera em que as pessoas no início da fila são servidas primeiro e as pessoas que chegam entram no fim da fila. 
São chamadas listas fifo (“first-in”, “first-out”). 
Existe uma ordem linear para filas que é a “ordem de chegada”. 
São utilizadas quando desejamos processar itens de acordo com a ordem “primeiro-que-chega, primeiro-atendido”. 
Sistemas operacionais utilizam filas para regular a ordem na qual tarefas devem receber processamento e recursos devem ser alocados a processos. 

**Hash Tables**:
A grande vantagem na utilização da tabela hash está no desempenho.Enquanto a busca linear tem complexidade temporal O(N) e a busca binária tem complexidade O(log N), o tempo de busca na tabela hash é praticamente independente do número de chaves armazenadas na tabela, ou seja, tem complexidade temporal O(1). Aplicando a função hash no momento de armazenar e no momento de buscar a chave, a busca pode se restringir diretamente àquela posição da tabela gerada pela função.

**Linked Lists**:
A inserção e remoção de elementos podem ser feitas sem deslocar os itens seguintes da lista
Não há necessidade de previsão do número de elementos da lista; o espaço necessário é alocado em tempo de execução 
Facilita o gerenciamento de várias listas (fusão, divisão)

**Trees** -> Binary Search Tree
Custo de pesquisa O(log n) para o caso médio.
Custo de inserção e remoção: O(log n) para o caso médio.  
Custo para obter os registros em ordem: O(n).

