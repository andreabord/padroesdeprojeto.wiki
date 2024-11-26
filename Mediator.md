# Padrão de Projeto Mediator

## Intenção

Definir um objeto que encapsula como um conjunto de objetos interage. O Mediator promove o acoplamento fraco ao evitar que os objetos se refiram  uns aos outros explicitamente e permite variar suas interações independentemente.


## Aplicabilidade

Utilize o padrão Mediator quando:

* objetos se comunicam de forma bem definida e complexa

* reutilização de um objeto se torna difícil, devido a quantidade de objetos no qual ele se comunica

* quando temos comportamentos distribuídos e esse comportamento deveria ser customizável


## Estrutura

1. **Mediator**: Componente central que orquestra a comunicação entre os colegas (objetos). Ele define os métodos para mediar a troca de informações entre os participantes, de forma que eles não precisem se conhecer diretamente.
   
2. **Colleagues**: São os objetos que se comunicam entre si através do mediador. Eles não sabem quem são os outros colegas, apenas interagem com o mediador.

![Imagem](https://drive.google.com/uc?id=1RQH5q3MXPsZEnllLHK9SorZLs7zpSBvU)

Uma estrutura de objeto típica pode se assemelhar à seguinte:

![Imagem](https://drive.google.com/uc?id=1Bt4JoeF9uI1U5zqsH0CRbMdJ2O7wn_Ka)


## Problema que o Mediator resolve:

Em sistemas complexos, onde vários objetos precisam interagir entre si, a **comunicação direta entre objetos** pode se tornar difícil de gerenciar, principalmente quando os objetos têm muitos relacionamentos. A dificuldade surge de:

1. **Aumento da complexidade:** Quando há muitas interações diretas entre objetos, as classes tornam-se cada vez mais interdependentes. A cada novo relacionamento entre objetos, o código se torna mais complexo, difícil de entender e manter.

2. **Alta coesão entre as classes:** Em sistemas onde as classes estão diretamente acopladas, mudanças em uma classe podem impactar muitas outras classes. Isso quebra o princípio de **baixo acoplamento**, que sugere que as classes devem ser independentes entre si.

3. **Difusão de responsabilidades:** Cada objeto tem a responsabilidade de coordenar sua própria interação com outros objetos, o que pode tornar o código mais propenso a erros e difíceis de evoluir.

![Imagem](https://drive.google.com/uc?id=17gaOhZLodveMrtGLT0NbTpzoVp4Z9Q4m)


## Como o Mediator resolve esse problema:

O **padrão Mediator** propõe **centralizar a comunicação** em um objeto intermediário (o **mediador**), de modo que:

* Os objetos não se comunicam diretamente entre si. Em vez disso, eles interagem apenas com o mediador.

* O mediador coordena as interações entre os objetos, definindo como eles devem reagir às ações uns dos outros.

Com isso, o padrão **reduz a complexidade** das interações e melhora a **manutenibilidade e escalabilidade** do sistema, pois, ao modificar ou adicionar um novo objeto, você não precisa alterar as classes que interagem com ele diretamente — basta atualizar o mediador para que ele saiba como coordenar a comunicação entre os novos componentes.

![Imagem](https://drive.google.com/uc?id=1ZCazwt8erbdmlSXI95ZjSPET3TwRvTUj)


## Exemplo de Aplicação do Padrão Mediator

Vamos imaginar um sistema simples de **controle de luzes e cortinas**, onde a comunicação entre os dispositivos deve ser gerenciada por um mediador.

### Diagrama de classes
```mermaid
classDiagram
    Mediator <|-- Lights
    Mediator <|-- Curtains
    Mediator : +set_lights(lights)
    Mediator : +set_curtains(curtains)
    Mediator : +adjust_lights(state)
    Mediator : +adjust_curtains(state)
    Lights : +adjust(state)
    Lights : +turn_on()
    Lights : +turn_off()
    Curtains : +adjust(state)
    Curtains : +open()
    Curtains : +close()
```


### Definição do Mediador:

O mediador é o centro de comunicação. Ele coordena como as luzes e as cortinas devem reagir quando o usuário interage com um dos dispositivos.

```python
class Mediator:
    def __init__(self):
        # Inicializa as variáveis que armazenam as referências dos objetos 'lights' e 'curtains'.
        self.lights = None
        self.curtains = None

    def set_lights(self, lights):
        # Define o objeto 'lights' no mediador. Isso permite que o mediador manipule o estado das luzes.
        self.lights = lights

    def set_curtains(self, curtains):
        # Define o objeto 'curtains' no mediador. Isso permite que o mediador manipule o estado das cortinas.
        self.curtains = curtains

    def adjust_lights(self, state):
        # Ajusta o estado das luzes com base no parâmetro 'state'.
        # Se o estado for 'on', liga as luzes, caso contrário, desliga.
        if state == "on":
            self.lights.turn_on()
        else:
            self.lights.turn_off()

    def adjust_curtains(self, state):
        # Ajusta o estado das cortinas com base no parâmetro 'state'.
        # Se o estado for 'open', abre as cortinas, caso contrário, fecha.
        if state == "open":
            self.curtains.open()
        else:
            self.curtains.close()
```


### Definição dos colegas luz e cortina

```python
class Lights:
    def __init__(self, mediator):
        # O objeto 'Lights' recebe o mediador ao ser criado e armazena essa referência para interagir com ele.
        self.mediator = mediator

    def turn_on(self):
        # Simula o processo de ligar as luzes, imprimindo uma mensagem na tela.
        print("Lights are now ON")

    def turn_off(self):
        # Simula o processo de desligar as luzes, imprimindo uma mensagem na tela.
        print("Lights are now OFF")

    def adjust(self, state):
        # Quando o usuário quer ajustar as luzes, ele chama este método.
        # Ao invés de ajustar diretamente o estado, ele delega o controle para o mediador.
        self.mediator.adjust_lights(state)


class Curtains:
    def __init__(self, mediator):
        # O objeto 'Curtains' recebe o mediador ao ser criado e armazena essa referência para interagir com ele.
        self.mediator = mediator

    def open(self):
        # Simula o processo de abrir as cortinas, imprimindo uma mensagem na tela.
        print("Curtains are now OPEN")

    def close(self):
        # Simula o processo de fechar as cortinas, imprimindo uma mensagem na tela.
        print("Curtains are now CLOSED")

    def adjust(self, state):
        # Quando o usuário quer ajustar as cortinas, ele chama este método.
        # Ao invés de ajustar diretamente o estado, ele delega o controle para o mediador.
        self.mediator.adjust_curtains(state)
```

### Exemplo de interação entre objetos e mediador

```python
# Criação do mediador

mediator = Mediator()

# Criação das luzes e cortinas, passando o mediador para que eles possam interagir com ele
lights = Lights(mediator)  # As luzes são associadas ao mediador
curtains = Curtains(mediator)  # As cortinas também são associadas ao mediador

# Registrando as luzes e cortinas no mediador para que o mediador saiba de sua existência
mediator.set_lights(lights)  # O mediador agora tem uma referência para as luzes
mediator.set_curtains(curtains)  # O mediador agora tem uma referência para as cortinas

# Interação entre objetos usando o mediador
lights.adjust("on")  # O usuário deseja ligar as luzes
lights.adjust("off")  # O usuário deseja apagar as luzes
curtains.adjust("open")  # O usuário deseja abrir as cortinas
curtains.adjust("close")  # O usuário deseja fechar as cortinas

```

Você pode testar esse código aqui: [Link para Google Colab](https://colab.research.google.com/drive/1-WNX3HTC5jxcd0ZFPo5r4EwDxQWJfXaa?usp=sharing)


## Conclusões

O padrão Mediator é uma solução eficaz para sistemas que exigem comunicação entre diversos componentes. Ao centralizar a interação entre os objetos em um único mediador, ele reduz o [acoplamento](https://pt.wikipedia.org/wiki/Acoplamento_(programa%C3%A7%C3%A3o_de_computadores)#:~:text=Em%20engenharia%20de%20software%2C%20acoplamento,for%C3%A7a%20das%20rela%C3%A7%C3%B5es%20entre%20m%C3%B3dulos.) entre eles, tornando o sistema mais modular e fácil de manter. 

Esse padrão é particularmente útil em cenários onde objetos precisam coordenar ações complexas sem depender uns dos outros diretamente, melhorando a organização e a flexibilidade do sistema como um todo.


## Referências

1. **Gamma, Erich et al.** *PADRÕES de projeto: soluções reutilizáveis de software orientado a objetos.* Porto Alegre: Bookman, 2000. 364p.
   
2. **Medium**. *Design Pattern — Mediator*. Disponível em: [https://medium.com/qualyteam-engineering/design-pattern-mediator-6b4722b5a1ce](https://medium.com/qualyteam-engineering/design-pattern-mediator-6b4722b5a1ce).

3. **Refactoring Guru**. *Mediator Pattern*. Disponível em: [https://refactoring.guru/design-patterns/mediator](https://refactoring.guru/design-patterns/mediator).


## Autor

Maurício Darabas Ronzani [github.com/maudarabas](https://github.com/maudarabas)
