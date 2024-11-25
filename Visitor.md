# Ducher & Moises
# Padrão de projeto Visitor
## Propósito do projeto Visitor
O padrão Visitor é um padrão comportamental que permite separar um algoritmo de um objeto estruturado em que ele opera. É um padrão que representa uma operação a ser executada sobre os elementos da estrutura de um objeto. O Visitor permite adicionar novos comportamentos a uma estrutura de objetos existente sem alterar essa estrutura.
## Problema que o padrão de projeto objetiva resolver
Várias operações diferentes e variadas, precisam ser executadas em objetos que compõem uma estrutura heterogênea. A intenção é evitar sobrecarregar as classes  desses objetos com outras responsabilidades. O objetivo é implementar as operações sem necessidade de identificar claramente o tipo de cada objeto na estrutura.
## Solução para resolver o problema
O padrão sugere encapsular novos comportamentos de uma classe independente, em vez de incorporá-los diretamente às classes já existentes. Com isso, o objeto original que deveria realizar a operação é enviado como argumento para um dos métodos visitantes, permitindo o acesso de todas as informações relevantes do objeto necessário para realizar o comportamento.
## Código Fonte 
Vamos criar um padrão para os veículos que foram submetidos à manutenção e visitados pelo inspetor que calcula a taxa de manutenção para cada veículo e as taxas totais de manutenção, incluindo todos os veículos.

Vehicle.java
public interface Vehicle {  
//every vehicle goes under full service and the vehicle inspector calculates the total service charge   
    int accept(VehicleInspector vehicleInspector);  
}  
