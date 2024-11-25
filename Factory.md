# Padrão de Projeto Factory
## Carol e Felipe
### Introdução
O Factory Method é um padrão de projeto que delega a responsabilidade de criação de objetos a subclasses, permitindo que a superclasse defina uma interface genérica e as subclasses escolham qual tipo de objeto concreto instanciar. Esse padrão abstrai a lógica de criação do código cliente, tornando o sistema mais flexível e extensível.
### Definição
O Factory Method é um padrão de projeto criacional que fornece uma interface para criar objetos em uma classe-mãe, permitindo que as subclasses decidam qual classe instanciar.  Ele resolve o problema de dependência direta de código cliente em classes concretas, promovendo maior flexibilidade e facilitando a extensão do sistema. Em vez de criar objetos diretamente com _**new**_, o Factory Method encapsula o processo de criação em um método, cuja implementação pode ser customizada por subclasses.
### Diagrama de Classes
![EngSoft drawio](https://github.com/user-attachments/assets/88f4bbc6-9e4e-4892-aba7-2ea4d0e657fd)
### Problema que o padrão objetiva resolver
Imagina-se a seguinte situação, um restaurante de comida mexicana inicia seu negócio com tacos e começa a crescer nos pedidos. Até que um dia o restaurante fica tão famoso que seus clientes começam a pedir por outro prato deles, nachos. 
Isso é interessante para o crescimento desse comércio. Mas como começar esse novo ramo de nachos sendo que todo o planejamento deles se baseou em servir apenas tacos. Isso exigiria uma mudança em toda a organização do restaurante. E se no futuro essa empresa conseguisse lidar com esse problema momentaneamente para uma receita nova, caso ela continue a crescer deveria passar por todo esse processo de remodelação novamente.
### Solução do problema proposta pelo padrão
Por meio do pensamento de padrão de projeto Factory, propõem-se
- A criação de uma **interface comum** para os pratos: como a superclasse "Pratos mexicanos" que define métodos comuns a todos os pratos.
- Implementação de **pratos específicos**: cada prato tem sua receita específica e seu **próprio conjunto de instruções** sobre como seguir a sua criação.
- Fábrica de pratos: cria-se uma fábrica de pratos solicitados, seja taco ou nachos que irá receber o pedido e criá-lo conforme sua **receita**.
- Uso da fábrica: No cotidiano do restaurante, eles irão preparam as comidas conforme o pedido dos clientes se moldando na receita específica hora taco, hora nachos.

Sendo assim, é apresentada a ideia de existir um método fábrica que realizará a criação de novos pratos ao menu, como burritos ou quesadilhas, sem a necessidade de reestruturar o processo do restaurante. Isso é possível por meio de um planejamento mais genérico do negócio no ramo de comidas mexicanas e com seus pratos, como uma grande fábrica. Assim, a ampliação do menu torna-se mais fácil e flexível.

Logo, o padrão Factory visa solucionar o problema de crescimento e diversificação do menu do restaurante, proporcionando uma maneira organizada e escalável de gerenciar a criação e adição de novos pratos ao menu.

### Exemplo de Solução em Código (C#)
**Produto**
```csharp
// Interface Comum para os Pratos Mexicanos
public interface IPratoMexicano
{
    void Preparar();
}

// Implementações de Produtos Concretos (Taco e Nachos)
public class Taco : IPratoMexicano
{
    public void Preparar()
    {
        Console.WriteLine("Preparando um delicioso Taco!");
    }
}

public class Nachos : IPratoMexicano
{
    public void Preparar()
    {
        Console.WriteLine("Preparando Nachos crocantes!");
    }
}
```
**Criador**
```csharp
// Classe Creator (superclasse)
public abstract class Restaurante
{
    // Método de fábrica
    public abstract IPratoMexicano CriarPrato();

    // Operação comum para servir o prato
    public void Servir()
    {
        var prato = CriarPrato();
        prato.Preparar();
        Console.WriteLine("Prato servido ao cliente!");
    }
}

// Subclasses concretas (Creators específicos) que implementam o método de fábrica
public class TacoRestaurante : Restaurante
{
    public override IPratoMexicano CriarPrato()
    {
        return new Taco();
    }
}

public class NachosRestaurante : Restaurante
{
    public override IPratoMexicano CriarPrato()
    {
        return new Nachos();
    }
}
```
**Exemplo em Uso**
```csharp
// Programa principal
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Escolha o prato (1: Taco, 2: Nachos): ");
        string escolha = Console.ReadLine();

        Restaurante restaurante;

        switch (escolha)
        {
            case "1":
                restaurante = new TacoRestaurante();
                break;
            case "2":
                restaurante = new NachosRestaurante();
                break;
            default:
                Console.WriteLine("Escolha inválida.");
                return;
        }

        restaurante.Servir();
    }
}
```
### Referências
Refactoring Guru. Factory Method. Disponível em: <https://refactoring.guru/pt-br/design-patterns/factory-method>. Acesso em: 23 nov. 2024.

Climaco. Design Pattern: Factory Method. Disponível em: <https://climaco.medium.com/design-pattern-factory-method-61754266299>. Acesso em: 23 nov. 2024.
