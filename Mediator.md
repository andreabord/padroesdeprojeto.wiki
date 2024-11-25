# Padrão Mediator

O **padrão Mediator** é um padrão de design comportamental que centraliza a comunicação entre os componentes de um sistema. Em vez de os objetos interagirem diretamente entre si, eles se comunicam através de um **mediador**, que facilita e coordena as trocas de informações.

## Intenção

Definir um objeto que encapsula como um conjunto de objetos interage. O Mediator promove o acoplamento fraco ao evitar que os objetos se refiram  uns aos outros explicitamente e permite variar suas interações independentemente.

## Estrutura

![Imagem](https://drive.google.com/uc?id=1RQH5q3MXPsZEnllLHK9SorZLs7zpSBvU)

Uma estrutura de objeto típica pode se assemelhar à seguinte:

![Imagem](https://drive.google.com/uc?id=1Bt4JoeF9uI1U5zqsH0CRbMdJ2O7wn_Ka)

## Estrutura de um Sistema Baseado no Padrão Mediator

1. **Mediator**: Componente central que orquestra a comunicação entre os colegas (objetos). Ele define os métodos para mediar a troca de informações entre os participantes, de forma que eles não precisem se conhecer diretamente.
   
2. **Colegas (Colleagues)**: São os objetos que se comunicam entre si através do mediador. Eles não sabem quem são os outros colegas, apenas interagem com o mediador.

## Exemplo de Aplicação do Padrão Mediator

Vamos imaginar um sistema simples de **controle de luzes e cortinas**, onde a comunicação entre os dispositivos deve ser gerenciada por um mediador.

### 1. Definição do Mediador:

O mediador é o centro de comunicação. Ele coordena como as luzes e as cortinas devem reagir quando o usuário interage com um dos dispositivos.

```python
class Mediator:
    def __init__(self):
        self.lights = None
        self.curtains = None

    def set_lights(self, lights):
        self.lights = lights

    def set_curtains(self, curtains):
        self.curtains = curtains

    def adjust_lights(self, state):
        if state == "on":
            self.lights.turn_on()
        else:
            self.lights.turn_off()

    def adjust_curtains(self, state):
        if state == "open":
            self.curtains.open()
        else:
            self.curtains.close()
```

### Definição dos colegas luz e cortina
```python
class Lights:
    def __init__(self, mediator):
        self.mediator = mediator

    def turn_on(self):
        print("Lights are now ON")

    def turn_off(self):
        print("Lights are now OFF")

    def adjust(self, state):
        self.mediator.adjust_lights(state)


class Curtains:
    def __init__(self, mediator):
        self.mediator = mediator

    def open(self):
        print("Curtains are now OPEN")

    def close(self):
        print("Curtains are now CLOSED")

    def adjust(self, state):
        self.mediator.adjust_curtains(state)
```

### Exemplo de interação entre objetos e mediador
```python
# Criação do mediador
mediator = Mediator()

# Criação das luzes e cortinas, passando o mediador
lights = Lights(mediator)
curtains = Curtains(mediator)

# Registrando as luzes e cortinas no mediador
mediator.set_lights(lights)
mediator.set_curtains(curtains)

# Interação entre objetos usando o mediador
lights.adjust("on")
curtains.adjust("open")
```

Você pode testar esse código nesse [link](https://colab.research.google.com/drive/1-WNX3HTC5jxcd0ZFPo5r4EwDxQWJfXaa?usp=sharing)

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

## Conclusão

O padrão Mediator é uma solução eficaz para sistemas que exigem comunicação entre diversos componentes. Ao centralizar a interação entre os objetos em um único mediador, ele reduz o [acoplamento](https://pt.wikipedia.org/wiki/Acoplamento_(programa%C3%A7%C3%A3o_de_computadores)#:~:text=Em%20engenharia%20de%20software%2C%20acoplamento,for%C3%A7a%20das%20rela%C3%A7%C3%B5es%20entre%20m%C3%B3dulos.) entre eles, tornando o sistema mais modular e fácil de manter. Esse padrão é particularmente útil em cenários onde objetos precisam coordenar ações complexas sem depender uns dos outros diretamente, melhorando a organização e a flexibilidade do sistema como um todo.

## Referências

1. **Gamma, Erich et al.** *Padrões de projeto: soluções reutilizáveis de software orientado a objetos.* São Paulo: Pearson, 2000.
   
2. **Medium**. *Design Pattern — Mediator*. Disponível em: [https://medium.com/qualyteam-engineering/design-pattern-mediator-6b4722b5a1ce](https://medium.com/qualyteam-engineering/design-pattern-mediator-6b4722b5a1ce).

3. **Refactoring Guru**. *Mediator Pattern*. Disponível em: [https://refactoring.guru/design-patterns/mediator](https://refactoring.guru/design-patterns/mediator).
