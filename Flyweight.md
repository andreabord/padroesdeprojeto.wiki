# Padrão de Projeto Flyweight

O padrão Flyweight é amplamente utilizado para minimizar o consumo de memória em sistemas que lidam com um grande número de objetos semelhantes. A ideia principal é compartilhar objetos idênticos ou muito semelhantes em vez de criar novas instâncias para cada uso. Essa abordagem é particularmente útil em situações onde objetos contêm informações repetidas que podem ser segregadas, reduzindo a redundância e otimizando o desempenho do sistema.  

De acordo com a definição apresentada na [Wikipédia](https://pt.wikipedia.org/wiki/Flyweight), o Flyweight segrega as informações repetidas em um objeto adicional que deve ser [imutável](https://segredo.dev/o-que-e-imutabilidade/#:~:text=Imutabilidade%20em%20seu%20conceito%20mais,valores%20ser%C3%A3o%20sempre%20os%20mesmos.) e comparável. Por exemplo, em um processador de texto, os caracteres podem ser representados como objetos que compartilham propriedades como fonte e tamanho, reduzindo o consumo de memória.  

Além disso, como destacado na [DevMedia](https://www.devmedia.com.br/design-patterns-net-aplicando-os-padroes-flyweight-e-decorator/31387), o Flyweight é um padrão estrutural que se preocupa com a composição de classes e objetos para formar estruturas maiores e flexíveis. Ele utiliza técnicas como [delegação](https://pt.wikipedia.org/wiki/Delegation#:~:text=Na%20engenharia%20de%20software%2C%20o,linguagens%20que%20n%C3%A3o%20a%20suportam.) e [composição](https://www.devmedia.com.br/heranca-versus-composicao-qual-utilizar/26145) de objetos para permitir que os módulos sejam reutilizados de forma eficiente.  

O Flyweight também é uma solução eficaz para casos como jogos ou interfaces gráficas. Por exemplo, segundo o [Dev.to](https://dev.to/higordiego/padrao-flyweight-2n69), em jogos, personagens semelhantes na tela podem compartilhar objetos Flyweight para reduzir o uso de memória, assim como em interfaces gráficas onde controles similares, como botões, podem ser otimizados.

Visualmente ele leva disso: ![Código não-otimizado](https://gameprogrammingpatterns.com/images/flyweight-trees.png)

Para isso:

![Código otimizado](https://gameprogrammingpatterns.com/images/flyweight-tree-model.png)


O exemplo a seguir demonstra a implementação do padrão Flyweight, utilizando Python, com um sistema que gerencia árvores em um mapa de jogo:  

```python
import random
import matplotlib.pyplot as plt
import matplotlib.patches as patches
import sys
import gc
import time

class TreeType:
    """Representa o tipo de árvore (estado intrínseco) compartilhado por várias árvores."""
    def __init__(self, name, color, texture):
        self.name = name
        self.color = color
        self.texture = texture

    def __str__(self):
        return f"{self.name}, {self.color}, {self.texture}"

class Tree:
    """Representa uma árvore específica (estado extrínseco), com sua posição, que usa um TreeType compartilhado."""
    def __init__(self, x, y, tree_type):
        self.x = x
        self.y = y
        self.tree_type = tree_type

    def draw(self, ax):
        """Desenha a árvore na tela (representada por um círculo)."""
        ax.add_patch(patches.Circle((self.x, self.y), 0.2, color=self.tree_type.color))

class TreeFactory:
    """Fábrica para gerenciar os tipos de árvores compartilhados."""
    def __init__(self):
        self.tree_types = {}

    def get_tree_type(self, name, color, texture):
        """Retorna o TreeType, criando um novo se necessário."""
        key = (name, color, texture)
        if key not in self.tree_types:
            self.tree_types[key] = TreeType(name, color, texture)
        return self.tree_types[key]

# Função para medir o uso de memória antes e depois da criação
def measure_memory(func):
    def wrapper(*args, **kwargs):
        gc.collect()  # Limpa a memória antes da medição
        mem_before = sys.getsizeof(args[0])
        start_time = time.time()
        result = func(*args, **kwargs)
        mem_after = sys.getsizeof(args[0])
        elapsed_time = time.time() - start_time
        print(f"Tempo de execução: {elapsed_time:.4f} segundos")
        print(f"Uso de memória: {mem_after - mem_before} bytes")
        return result
    return wrapper

# Função para criar a floresta e desenhá-la
@measure_memory
def create_forest(num_trees):
    factory = TreeFactory()
    trees = []
    fig, ax = plt.subplots(figsize=(10, 10))
    ax.set_xlim(0, 10)
    ax.set_ylim(0, 10)

    for _ in range(num_trees):
        # Gerando dados aleatórios para a árvore
        name = random.choice(["Pine", "Oak", "Birch", "Maple"])
        color = random.choice(["green", "darkgreen", "yellowgreen"])
        texture = random.choice(["smooth", "rough"])
        x = random.uniform(0, 10)
        y = random.uniform(0, 10)

        # Criando ou reutilizando o TreeType
        tree_type = factory.get_tree_type(name, color, texture)

        # Criando a árvore e adicionando à lista
        tree = Tree(x, y, tree_type)
        trees.append(tree)
        tree.draw(ax)

    ax.set_aspect('equal', adjustable='box')
    ax.set_title(f"Floresta com {num_trees} Árvores")
    plt.show()

# Exemplo de execução
create_forest(200)  # Cria uma floresta com 200 árvores
```
Para ver o que o código acima faz, por favor use esse [link](https://colab.research.google.com/drive/1i4CxdQAAJQ2pLT3fpArnyM31sC1l_57d?usp=sharing)


O diagrama de classes do exemplo anterior pode ser visto abaixo
```mermaid
classDiagram
    class TreeType {
        +String name
        +String color
        +String texture
        +__init__(name, color, texture)
        +__str__()
    }

    class Tree {
        +float x
        +float y
        +TreeType tree_type
        +__init__(x, y, tree_type)
        +draw(ax)
    }

    class TreeFactory {
        +tree_types: Map
        +__init__()
        +get_tree_type(name, color, texture)
    }

    class MemoryTracker {
        +measure_memory(func)
    }

    TreeType "1" -- "0..*" Tree : contains
    TreeFactory "1" -- "0..*" TreeType : creates
    TreeFactory "1" -- "0..*" Tree : creates
```


# Conclusão
O padrão Flyweight é uma solução eficiente para otimizar o uso de memória em sistemas que precisam lidar com grandes quantidades de objetos semelhantes. No exemplo apresentado, a reutilização de objetos de café compartilhados demonstra como o Flyweight pode reduzir significativamente a sobrecarga de memória, melhorando o desempenho de aplicações como um café que gerencia múltiplos pedidos. Ao separar o estado compartilhado do estado extrínseco, conseguimos criar uma aplicação mais escalável e eficiente, alinhada às boas práticas de design de software.