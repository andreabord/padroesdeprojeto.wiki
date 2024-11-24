# Decorator (Fábio e Ian)

### Visão geral
O Decorator é um padrão de projeto estrutural que permite adicionar comportamentos a um objeto de forma dinâmica, sem precisar alterar o código original do objeto. Ele oferece uma maneira flexível e modular de adicionar ou remover responsabilidades a um objeto, sem criar subclasses para cada possível combinação de funcionalidades.

### Motivação

Imagine que você precisa adicionar funcionalidades diferentes a objetos, como:

* Validar entradas de dados.
* Personalizar exibições de texto.
* Incrementar o preço de um produto com complementos.

Em vez de criar subclasses para cada combinação possível, o padrão Decorator permite compor objetos dinamicamente, tornando o sistema mais flexível e modular.

### Diagrama de Classes

![Decorator drawio (1)](https://github.com/user-attachments/assets/3b31ab3a-60a9-41ab-9205-3eb55f8e1702)

#### Componente
* **Definição**: Uma interface ou classe abstrata que define uma operação comum a todos os objetos que podem ser decorados.
* **Função**: Serve como base para o componente concreto e os decorators. Essa interface garante que o decorator possa ser tratado da mesma forma que o objeto original.

#### Componente Concreto
* **Definição**: É a implementação real do Componente. É o objeto básico que pode ser decorado para adicionar funcionalidades.
* **Função**: Realiza a ação padrão, mas pode ser "envolvido" por decorators para extender seu comportamento.

#### Decorator
* **Definição**: Uma classe abstrata que também herda de Componente, mas possui uma referência a outro objeto Componente.  
* **Função**: Atua como uma camada intermediária, redirecionando as chamadas para o componente referenciado e permitindo a extensão do comportamento.

#### DecoratorConcretoA e DecoratorConcretoB
* **Definição**: Implementações concretas do Decorator, que adicionam novos comportamentos ao componente decorado.  
* **Função**:
    * **DecoratorConcretoA**: adiciona um novo estado (EstadoAdicionado) e/ou comportamento específico ao componente.
    * **DecoratorConcretoB**: adiciona comportamentos específicos (ComportamentoAdicionado()) e chama potencialmente a ação padrão.

### Exemplo Simples

Imagine que você deseja fazer um chat para se conectar aos seus amigos enquanto aprende. Para fazer isso você irá precisar de algumas coisas, entre elas, um sistema para enviar mensagens de tipos diversos.
No primeiro instante, deparado com essa situação você decide usar orientação a objetos para tornar seu código modular e facilmente expansível. Infelizmente, você se deparou com um problema. Infelizmente, após ter implementado a base, você se deparou com uma complicação, expandir o comportamento de uma classe de preferência sem alterar sua interface e o comportamento base que já existe para não precisar reescrever uma grande fração do código.
Para resolver esse problema, você se voltou ao padrão de Decorators. Dessa forma, você apenas agregou suas novas funcionalidades como brilhinhos na tela do usuário sem alterar a funcionalidade de envio e comunicação existente.
Aqui está um exemplo de implementação:

```python
class SendMessage:

    def send(self):
        pass

class SendFriendRequest(SendMessage):

    def send(self):
        print('Mandando solicitacao de amizade para', end='')
    
class SendMessageDecorator(SendMessage):

    def __init__(self, messager: SendMessage):
        self.messager = messager
    
class SendMessagePerson(SendMessageDecorator):

    def __init__(self, messager, person: str):
        super().__init__(messager)
        self.person = person

    def send(self):
        self.messager.send()
        print(f' {self.person}', end='')

class SendMessageHeart(SendMessageDecorator):

    def __init__(self, messager):
        super().__init__(messager)

    def send(self):
        self.messager.send()
        print(f' -- S2', end='')

class SendMessageNewLine(SendMessageDecorator):

    def __init__(self, messager):
        super().__init__(messager)

    def send(self):
        self.messager.send()
        print()
    
class SendMessageChain(SendMessageDecorator):

    def __init__(self, messager, second_messager: SendMessage):
        super().__init__(messager)
        self.second_messager = second_messager
    
    def send(self):
        if not self.messager is None:
            self.messager.send()
        if not self.second_messager is None:
            self.second_messager.send()


while True:
    messager = None
    while True:
        print('Selecione:')
        print('1. Mandar convite de amizade')
        print('2. Enviar')
        inp = input()
        selected = 0

        try:
            selected = int(inp)
        except:
            continue

        if selected == 1:
            name = input('Digite para quem deseja mandar um convite de amizade: ')

            new_messager = SendMessagePerson(SendFriendRequest(), name)


            # Código adicionado sem alterar a funcionalidade original
            inp = ''
            while True:
                print('Deseja adicionar um coração? (s/n)')
                inp = input()
                if inp == 's' or inp == 'S':
                    new_messager = SendMessageHeart(new_messager)
                    break
                elif inp == 'n' or inp == 'N':
                    break
            ##################################################
            
            new_messager = SendMessageNewLine(new_messager)
            messager = SendMessageChain(messager, new_messager)
        elif selected == 2:
            break
    
    print("------------ STATUS ----------")
    if not messager is None:
        messager.send()
    print("------------------------------")
```

No código acima, o código de enviar corações aos seus amigos foi adicionado sem alterar a funcionalidade de enviar convites de amizade de nenhuma forma, já que ela apenas altera o comportamento do objeto já existente. Além disso, Essa estrutura permite adicionar tipos diversos de convites e mensagens facilmente atráves da herança a classe SendMessage e juntar multiplas funncionalidades extra,  sem necessitar modificar a função send().

### Diagrama de Classes do Exemplo Simples

![Decorator drawio (2)](https://github.com/user-attachments/assets/70a33d1e-85b0-495b-b936-97dcb28d1748)

## Conclusão

O padrão de projeto Decorator permite adicionar comportamentos a objetos de forma dinâmica, sem alterar sua estrutura original. Ele promove flexibilidade e modularidade, sendo útil para cenários onde a extensão de funcionalidades é necessária. Embora poderoso, seu uso deve ser moderado para evitar complexidade excessiva no código.

## Rerências

1. **Decorator: Learn when to use this design pattern and see a practical example**. Disponível em:(https://www.softplan.com.br/en/tech-writers/padrao-de-projeto-decorator/)

2. **Decorator Design Pattern**. Disponível em: https://www.geeksforgeeks.org/decorator-pattern/


