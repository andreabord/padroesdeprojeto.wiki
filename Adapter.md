# Adapter (by Roger)

### O que é?
O padrão de projeto ***Adapter*** *(Adaptador)* é um padrão de projeto do tipo estrutural que tem por objetivo criar uma interface compatível entre duas classes que normalmente não seriam diretamente compatíveis. A ideia é que ele atue como um tradutor fazendo duas clases diferentes consigam se comunicar e trabalharem de maneira conjunta.

### Qual problema o padrão se propõem a resolver?
O padrão ***Adapter*** resolve o problema de incompatibilidade de interfaces entre classes que precisam trabalhar juntas, mas possuem interfaces que não são diretamentes compatíveis. Um exemplo comum ocorre quando a classe cliente gera dados em um determinado formato, mas precisa utilizar uma biblioteca que trabalha com dados em outro formato. Em vez de reescrever a classe cliente para trabalhar com o mesmo formato da biblioteca, é criada uma classe adaptadora responsável por converter os dados de maneira que o cliente a biblioteca possam se comunicar. Se eventualmente for necessário alterar a biblioteca, ou mudar o tipo de dado gerado pelo cliente, é necessário atualizar apenas a classe adaptadora, sem precisar mexer no cliente ou na biblioteca.

As principais utilizações ocorrem quando é necessário utilizar códigos de terceiro ou código legado e para facilitar reutilização de código quando se pretende utilizar código já existente mas que não se encaixa na interface atual do projeto. Nesses casos, pode não ser possível alterar o código existente, como é comum em bibliotecas de terceiros onde não há acesso aos códigos fontes; ou onde a alteração poderia acabar gerando falhas ou dificultando a manutenção, no caso de código já existente.

### Solução proposta pelo padrão
O Padrão Adapter atua como uma ponte entre duas interfaces incompatíveis. Ele traduz as chamadas geradas pelo cliente para a interfase utilizada pela clase destino. Toda a lógica por trás das conversões necessárias fica encapsulada dentro da classe adaptadora, sem que seja necessário alterar o código das classes originais.

### Exemplo de código
Neste exemplo, o cliente utiliza uma interface para dezenhar uma figura retangular na tela, mas a classe legada que faz esse desenho é incompatível com a interface utilizada, sendo necessária a utilização de um adaptador:
```python
# Interface esperada pelo cliente
class DrawShape:
    def draw(self, x1, y1, x2, y2):
        pass

# Classe legada com uma interface incompatível
class LegacyRectangle:
    def display(self, x, y, width, height):
        print(f"Desenhando retângulo na posição ({x}, {y}) com largura {width} e altura {height}")

# Adapter que faz a ponte entre DrawShape e LegacyRectangle
class RectangleAdapter(DrawShape):
    def __init__(self, adaptee):
        self.adaptee = adaptee

    def draw(self, x1, y1, x2, y2):
        x = x1
        y = y1
        width = x2 - x1
        height = y2 - y1
        # Converte a chamada para o método esperado pela classe legada
        self.adaptee.display(x, y, width, height)

# Classe cliente que utiliza objetos que implementam DrawShape
class Client:
    def __init__(self, shape: DrawShape):
        self.shape = shape

    def render(self):
        # Exemplo de renderização utilizando a interface DrawShape
        print("Cliente: Solicitando desenho do shape...")
        self.shape.draw(10, 20, 30, 40)

# Uso do padrão Adapter
legacy_rectangle = LegacyRectangle()
adapter = RectangleAdapter(legacy_rectangle)

# O cliente pode usar o adaptador sem saber que existe uma classe legada
client = Client(adapter)
client.render()
```

### Diagrama de Classes

![diagrama](https://github.com/user-attachments/assets/24cc422c-d4ad-4106-ba44-c0366531a7b8)


### Conclusão
O padrão de projeto Adapter é muito útil para facilitar a integração de sistemas ou bibliotecas que foram desenvolvidas separadamente e possuem interfaces incompatíveis. Promove o princípio da reutilização e resolve o problema de código legado, permitindo a utilização desses códigos sem a necessidade de alterar o código original, além de favorecer o desacoplamento, uma vez que o cliente não precisa saber que está usando um adaptador, ele interage apenas com a interface esperada. Mas é importante observar que o padrão pode introduzir complexidade adicional ao sistema uma vez que é necessário adicionar novas interfaces e classes, sendo necessário avaliar se outras alternativas como refatoração não podem ser mais apropriadas.

### Referências
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley.
- **Refactoring Guru**. *Adapter*. Disponível em: [https://refactoring.guru/pt-br/design-patterns/adapter](https://refactoring.guru/pt-br/design-patterns/adapter)
- **Jones Roberto Nuzzi**. *Design Patterns — Parte 8 — Adapter*. Disponível em: [https://medium.com/@jonesroberto/desing-patterns-parte-8-adapter-21ed67ceb9ed](https://medium.com/@jonesroberto/desing-patterns-parte-8-adapter-21ed67ceb9ed)