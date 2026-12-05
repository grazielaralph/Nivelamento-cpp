# AED-1

Repositório com as **atividades práticas da disciplina de Algoritmos e Estruturas de Dados 1 (AED 1)**: listas de exercícios, exemplos de aula e os problemas práticos (PPs) da matéria.

Todos os códigos estão em **C++**, e as estruturas de dados são implementadas do zero (sem usar os contêineres da STL), com o objetivo de praticar os conceitos vistos em aula.

## Conteúdo

| Pasta | Assunto | Descrição |
|-------|---------|-----------|
| [Lista1-nivelamento/](Lista1-nivelamento/) | Nivelamento | Exercícios de revisão com `struct` (exemplo das pizzas): passagem de parâmetro por valor e por referência, vetores e funções. O enunciado está no PDF da pasta. |
| [Lista-busca-sequencial-binaria/](Lista-busca-sequencial-binaria/) | Busca sequencial e binária | Cadastro e busca de disciplinas por código, usando busca sequencial (com sentinela) e busca binária. Cada questão tem duas versões: com `struct` (`qN.cpp`) e orientada a objetos (`qN-busca-poo.cpp`). `classe.cpp` é um exemplo de classe (`ContaCorrente`). |
| [lista-generica-estatica/](lista-generica-estatica/) | Lista estática genérica | Lista genérica com `template` sobre vetor, aplicada a um carrinho de compras de pizzas (problema do Mark). |
| [lista-generica-dinamica/](lista-generica-dinamica/) | Lista dinâmica genérica | Lista genérica com alocação dinâmica, aplicada a uma lista de tarefas (*to-do list*). |
| [lista-simplesmente-encadeada/](lista-simplesmente-encadeada/) | Lista simplesmente encadeada | Implementação de lista encadeada com nós (`Node`) e navegador (`ListNavigator`), usada para guardar disciplinas (`Course`). |
| [PP01/](PP01/) | Pilhas, filas e deque | Implementações de pilha (`stack.cpp`), fila (`queue.cpp`) e deque, e o problema `givic.cpp`, que usa filas e pilhas para processar comandos de pacotes. |
| [PP02/](PP02/) | Tabela hash | `codigo-de-ussaran.cpp`: interpretador de uma linguagem fictícia que usa tabelas hash para guardar o dicionário de símbolos e os procedimentos. |
| [PP03/](PP03/) | Árvore AVL e tabela hash | `ming.cpp` / `ming2.cpp`: indexador e buscador de páginas web, com árvore AVL, tabela hash, índice invertido e filtragem de *stop words*. |
| [PP04/](PP04/) | Árvore binária de busca e hashing | `q1-pf.cpp`: altura da BST; `q2.cpp`: maior chave da BST; `q3.cpp`: nível da árvore com maior soma; `q4.cpp`: tabela hash com encadeamento para classificar leituras. `entrada.txt` é um exemplo de entrada para a `q4`. |

## Como compilar e executar

É preciso ter um compilador C++ (por exemplo, o `g++`):

```bash
g++ -std=c++17 -Wall PP04/q4.cpp -o run
./run
```

A maioria dos programas lê a entrada padrão, então também dá para passar um arquivo de entrada:

```bash
./run < PP04/entrada.txt
```

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
