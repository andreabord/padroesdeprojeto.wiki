# Padrão de Projeto - Command
## Lucas Schemes e Pedro Magnavita

Command é um padrão de projeto comportamental. Os projetos comportamentais tem como foco reduzir acoplamento, ou seja, conseguir tornar os componentes do sistema mais independentes, facilitando sua manutenção. Também visa melhorar a interação entre objetos e classes, além de facilitar a reutilização de interações padronizadas para o sistema em si. O Command, em específico, foi projetado para encapsular ações como objetos, permitindo que essas ações sejam parametrizadas, armazenadas e executadas posteriormente de maneira flexível. Esse padrão é destinado para uso em sistemas onde diferentes solicitações precisam ser tratadas de forma desacoplada, como em menus interativos, interfaces gráficas ou sistemas de controle complexo.

O principal objetivo do padrão Command é separar quem solicita uma ação (como um botão ou menu) de quem executa essa ação (uma classe que realiza a operação). Para isso, ele encapsula cada solicitação em um objeto chamado comando, garantindo que o emissor e o executor não dependam diretamente um do outro. Todos os objetos de comando seguem uma mesma interface, que normalmente define um único método chamado execute(). Esse método é responsável por executar a ação associada ao comando. Essa abordagem torna o sistema mais flexível, permitindo adicionar funcionalidades como:

- Desfazer ações: Implementando um método para reverter operações.
- Registrar comandos: Armazenando solicitações para execução posterior.
- Compor ações: Agrupando vários comandos em uma única operação.

Além disso, o padrão Command também contribui para a extensibilidade e modularidade do código. Usando de exemplo um sistema de controle remoto, cada botão do controle pode ser associado a um comando independente, que assim executa o que é destinado para cada “alvo”. Se forem adicionados novos dispositivos ou funcionalidades, a criação de novos comandos não necessitará alterar o código existente.

## Problema e Solução

Em boa parte dos sistemas, há um acoplamento forte (dependência grande) entre os componentes que emitem solicitações e os que executam essas ações. Isso torna a manutenção muita mais difícil, atrasando a evolução do sistema, pois adicionar ou modificar funcionalidades exige alterações em várias partes do código. Além disso, em sistemas que precisam registrar, agendar ou desfazer ações, o gerenciamento dessas operações pode se tornar complexo, tornando mais comum o acontecimento de erros.

Logo, para solucionar esse problema, o padrão Command introduz uma interface padrão para encapsular diferentes ações como objetos. Cada comando implementa essa interface e sabe como executar uma operação específica. O emissor (invocador) conhece apenas a interface do comando, enquanto o receptor (executor) fica encapsulado dentro do comando. Essa abordagem desacopla o emissor do receptor, permitindo que novos comandos sejam adicionados sem modificar o código do invocador.

## Estrutura Básica
A estrutura básica é composta por quatro elementos principais:
1. Comando (Command): Interface ou classe abstrata que define o método de execução.
2. Comandos Concretos (ConcreteCommand): Implementações específicas do comando que encapsulam uma ação e sabem como executá-la no receptor.
3. Receptor (Receiver): O componente que realiza a ação associada ao comando.
4. Invocador (Invoker): O componente que dispara o comando, sem conhecer os detalhes de sua execução.

## Código-Fonte
```python

class Command:
    def execute(self):
        pass

    def undo(self):
        pass

class Luz:
    def ligar(self):
        print("A luz foi ligada.")

    def desligar(self):
        print("A luz foi desligada.")

class Ventilador:
    def ligar(self):
        print("O ventilador foi ligado.")

    def desligar(self):
        print("O ventilador foi desligado.")

class LuzLigar(Command):
    def __init__(self, luz):
        self.luz = luz

    def execute(self):
        self.luz.ligar()
        print("Comando: Ligar a luz executado.")

    def undo(self):
        self.luz.desligar()
        print("Comando: Ligar a luz desfeito.")

class LuzDesligar(Command):
    def __init__(self, luz):
        self.luz = luz

    def execute(self):
        self.luz.desligar()
        print("Comando: Desligar a luz executado.")

    def undo(self):
        self.luz.ligar()
        print("Comando: Desligar a luz desfeito.")

class VentiladorLigar(Command):
    def __init__(self, ventilador):
        self.ventilador = ventilador

    def execute(self):
        self.ventilador.ligar()
        print("Comando: Ligar o ventilador executado.")

    def undo(self):
        self.ventilador.desligar()
        print("Comando: Ligar o ventilador desfeito.")

class VentiladorDesligar(Command):
    def __init__(self, ventilador):
        self.ventilador = ventilador

    def execute(self):
        self.ventilador.desligar()
        print("Comando: Desligar o ventilador executado.")

    def undo(self):
        self.ventilador.ligar()
        print("Comando: Desligar o ventilador desfeito.")

class ControleRemoto:
    def __init__(self):
        self.command = None
        self.last_command = None

    def definir_comando(self, command):
        self.command = command
        print("Comando definido.")

    def apertar_botao(self):
        if self.command:
            self.command.execute()
            self.last_command = self.command

    def desfazer_comando(self):
        if self.last_command:
            self.last_command.undo()

if __name__ == "__main__":
    luz = Luz()
    ventilador = Ventilador()

    luz_ligar = LuzLigar(luz)
    luz_desligar = LuzDesligar(luz)
    ventilador_ligar = VentiladorLigar(ventilador)
    ventilador_desligar = VentiladorDesligar(ventilador)

    remoto = ControleRemoto()

    while True:
        print("\n=== Menu de Controle Remoto ===")
        print("1. Ligar a luz")
        print("2. Desligar a luz")
        print("3. Ligar o ventilador")
        print("4. Desligar o ventilador")
        print("5. Desfazer última ação")
        print("6. Sair")
        opcao = input("Escolha uma opção: ")

        if opcao == '1':
            remoto.definir_comando(luz_ligar)
            remoto.apertar_botao()
        elif opcao == '2':
            remoto.definir_comando(luz_desligar)
            remoto.apertar_botao()
        elif opcao == '3':
            remoto.definir_comando(ventilador_ligar)
            remoto.apertar_botao()
        elif opcao == '4':
            remoto.definir_comando(ventilador_desligar)
            remoto.apertar_botao()
        elif opcao == '5':
            remoto.desfazer_comando()
        elif opcao == '6':
            print("Saindo...")
            break
        else:
            print("Opção inválida. Tente novamente.")

```
No código acima, é exemplificado o uso do padrão de projeto Command através de um controle remoto, em que possui opções para ligar e desligar, tanto o ventilador como a luz.

- Receptores: Luz e Ventilador são os objetos que executam as ações reais.
- Comandos concretos: Cada comando (LuzLigar, LuzDesligar, etc.) encapsula uma ação específica para um receptor.
- Invocador: O ControleRemoto utiliza os comandos sem precisar conhecer os detalhes das ações.
- Flexibilidade: Novos comandos podem ser adicionados facilmente sem modificar os receptores ou o controle remoto.

## Diagrama de Classes

![WhatsApp Image 2024-11-25 at 09 07 19](https://github.com/user-attachments/assets/4a6efd71-c71a-4077-9640-f30ab4e8f5b2)


## Conclusão
O padrão Command separa o objeto que solicita uma ação do objeto que sabe como realizá-la. No centro dessa separação está o objeto de comando, que encapsula um receptor responsável por executar uma ação específica. O invocador, por sua vez, utiliza o método execute() do comando para acionar a operação desejada no receptor, promovendo uma estrutura flexível e desacoplada.

## Referências
- **Devmedia**. *Padrão de Projeto Command em Java*. Disponível em: (https://www.devmedia.com.br/padrao-de-projeto-command-em-java/26456)
- **Refactoring Guru**. *Command*. Disponível em: (https://refactoring.guru/pt-br/design-patterns/command)


