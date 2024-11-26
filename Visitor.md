# Padrão de projeto Visitor
## Propósito do projeto Visitor
O padrão Visitor é um padrão comportamental que permite separar um algoritmo de um objeto estruturado em que ele opera. É um padrão que representa uma operação a ser executada sobre os elementos da estrutura de um objeto. O Visitor permite adicionar novos comportamentos a uma estrutura de objetos existente sem alterar essa estrutura.
## Problema que o padrão de projeto objetiva resolver
Várias operações diferentes e variadas, precisam ser executadas em objetos que compõem uma estrutura heterogênea. A intenção é evitar sobrecarregar as classes  desses objetos com outras responsabilidades. O objetivo é implementar as operações sem necessidade de identificar claramente o tipo de cada objeto na estrutura.
## Solução para resolver o problema
O padrão sugere encapsular novos comportamentos de uma classe independente, em vez de incorporá-los diretamente às classes já existentes. Com isso, o objeto original que deveria realizar a operação é enviado como argumento para um dos métodos visitantes, permitindo o acesso de todas as informações relevantes do objeto necessário para realizar o comportamento.

## Diagrama de classe

Esse diagrama foi elaborado no LucidChart

![diagrama](https://github.com/user-attachments/assets/89c2b203-0d24-40bf-acb5-aae77f319382)

## Código Fonte 
Vamos criar um padrão para os veículos que foram submetidos à manutenção e visitados pelo inspetor que calcula a taxa de manutenção para cada veículo e as taxas totais de manutenção, incluindo todos os veículos.

  Vehicle.java

         public interface Vehicle {  
            //cada veículo passa por manutenção completa e o inspetor de veículos calcula o valor total da manutenção   
            int accept(VehicleInspector vehicleInspector);  
          }; 
VehicleInspector.java

       //o inspetor de veículos visita todos os veículos   
       public interface VehicleInspector {  
          //visita carro  
          int visit(Car car);  
          //visita van  
          int visit(Van van);  
          //visita moto
         int visit(Motorbike motorbike);  
     }  

Agora, criaremos cinco classes Java chamadas Car.java, Van.java, Moterbike.java, VehicleInspection.java e VehicleService.java. As classes Car, Van e Motorbike implementam a interface Vehicle. Esses são os veículos que estão em manutenção.

Car.java

    //a classe implementa a interface Vehicle  
    public class Car implements Vehicle{  
         private String color;  
         private int manufactureDate;  
         //criando um construtor da classe  
         public Car(String color, int manufactureDate) {  
            this.color = color;  
            this.manufactureDate = manufactureDate;  
         }  
        //criando getters e setters  
         public String getColor() {  
            return color;  
        }  
        public void setColor(String color) {  
           this.color = color;  
        }  
        public int getManufactureDate() {  
           return manufactureDate;  
        }  
        public void setManufactureDate(int manufactureDate) {  
           this.manufactureDate = manufactureDate;  
        }  
       //substitui o método accept() da interface Vehicle  
        @Override  
       public int accept(VehicleInspector vehicleInspector) {  
           return vehicleInspector.visit(this);  
       }  
     }  

Motherbike.java
     
     //a classe implementa a interface Vehicle   
     public class Motorbike implements Vehicle{  
         private int engineCapacity;  
         private String brand;  
         //criando construtor da classe  
         public Motorbike(int engineCapacity, String brand) {  
            this.engineCapacity = engineCapacity;  
            this.brand = brand;  
         }  
         //gerando getters e setters 
         public int getEngineCapacity() {  
           return engineCapacity;  
         }  
         public void setEngineCapacity(int engineCapacity) {  
           this.engineCapacity = engineCapacity;  
         }  
         public String getBrand() {  
            return brand;  
        }  
        public void setBrand(String brand) {  
           this.brand = brand;  
        }  
       //substitui o método accept() da interface Vehicle 
       @Override  
       public int accept(VehicleInspector vehicleInspector) {  
           return vehicleInspector.visit(this);  
       }  
    }  


Van.java

      //a classe implementa a interface Vehicle  
      public class Van implements Vehicle{  
          private int storageCapacity;  
          private int numberOfDoors;  
      //criando um construtor da classe
          public Van(int storageCapacity, int numberOfDoors) {  
             this.storageCapacity = storageCapacity;  
             this.numberOfDoors = numberOfDoors;  
          }  
     //gerando getters e setters  
          public int getStorageCapacity() {  
              return storageCapacity;  
          }  
          public void setStorageCapacity(int storageCapacity) {  
              this.storageCapacity = storageCapacity;  
          }  
          public int getNumberOfDoors() {  
             return numberOfDoors;  
          }  
          public void setNumberOfDoors(int numberOfDoors) {  
             this.numberOfDoors = numberOfDoors;  
          }  
       //substitui o método accept() da interface Vehicle  
       @Override  
          public int accept(VehicleInspector vehicleInspector) {  
             return vehicleInspector.visit(this);  
         }  
       }  

VehicleInspection.java

      //a classe implementa a interface VehicleInspector  
      public class VehicleInspection implements VehicleInspector{  
     //o método retorna o valor total do serviço do carro visitado pelo inspetor de veículos  
       @Override  
           public int visit(Car car) {  
              int serviceCharge = 0;  
              if(car.getColor()=="Black"){  
                 serviceCharge += 100;  
              }else{  
                 serviceCharge += 50;  
              }  
            System.out.println("Service Charge for Car: " + serviceCharge);  
            return serviceCharge;  
           }  
       //substitui o método visit() da interface VehicleInspector quando o inspetor visita o veículo  
       //o método retorna o valor total do serviço da van visitada pelo inspetor de veículos  
       @Override  
            public int visit(Van van) {  
               int serviceCharge = 0;  
               if(van.getNumberOfDoors()>4){  
                  serviceCharge += 500;  
               }else{  
                  serviceCharge += 100;  
               }  
              System.out.println("Service Charge for Van: " + serviceCharge);  
              return serviceCharge;  
            }  
         //o método retorna o valor total do serviço da moto visitada pelo fiscal do veículo 
         @Override  
            public int visit(Motorbike motorbike) {  
               int serviceCharge = 0;  
               if(motorbike.getEngineCapacity()>=200){  
                   serviceCharge += 200;  
               }else{  
                   serviceCharge += 50;  
               }  
             System.out.println("Service Charge for Motorbike: " + serviceCharge);           
             return serviceCharge;  
            }  
         }  

VehicleService.java

      public class VehicleService {  
      //retorna o valor total do serviço de todos os veículos que passaram por manutenção completa 
           private static int calculateTotal(Vehicle[] vehicles) {  
              VehicleInspector inspector = new VehicleInspection();  
              int total = 0;  
             for(Vehicle vehicle : vehicles){  
                 total = total + vehicle.accept(inspector);  
             }  
             return total;  
           }  
      //código do motorista  
           public static void main(String[] args) {  
               Vehicle[] vehicles = new Vehicle[]{  
                     new Car("Black", 2010),  
                     new Van(5000, 6),  
                     new Motorbike(100, "TVS")  
                };  
             int totalCost = calculateTotal(vehicles);  
             System.out.println("Total Service Charge: " + totalCost);  
           }  
         }  

Saída esperada

     Service Charge for Car: 100
     Service Charge for Van: 500
     Service Charge for Motorbike: 50
     Total Service Charge: 650

### Principais conceitos do código:
1. VehicleInterface : Representa a estrutura abstrata de um veículo. Cada veículo deve implementar o acceptmétodo, que permite VehicleInspectora "visitar" e calcular a taxa de serviço.
2. VehicleInspectorInterface : Define os métodos de visita para diferentes tipos de veículos ( Car, Van, Motorbike). Isso permite um comportamento polimórfico onde diferentes operações podem ser executadas com base no tipo de veículo.
3. Classes de veículos de concreto ( Car, Van, Motorbike) :
Cada classe de veículo implementa a Vehicleinterface e define propriedades específicas para o tipo de veículo.
O acceptmétodo garante que cada tipo de veículo seja manuseado adequadamente pelo VehicleInspector.
4. VehicleInspection :
Implementa a VehicleInspectorinterface.
Define a lógica para calcular as taxas de serviço com base nas propriedades específicas do veículo:
* Carro : Os custos dependem da cor.
* Van : Os custos dependem do número de portas.
* Motocicleta : Os custos dependem da capacidade do motor.
5. VehicleService :
Atua como cliente para demonstrar como o Padrão de Visitante pode ser usado.
Contém um método estático calculateTotalpara calcular a taxa total de serviço para uma série de veículos.

## Conclusão 
Em suma, O padrão Visitor permite que você execute uma operação sobre um conjunto de objetos com diferentes classes ao ter o objeto visitante implementando diversas variantes da mesma operação, que correspondem a todas as classes alvo. 
A principal vantagem é a adesão ao princípio da responsabilidade única e ao princípio aberto/fechado, permitindo que novas funcionalidades sejam introduzidas sem impactar diretamente as classes de veículos já existentes. Além disso, a organização clara facilita a legibilidade e o entendimento, essencial para sistemas escaláveis e robustos.

## Referências
* Valente, Marco Tulio. Engenharia de Software
Moderna. 2020.
* Visitor Design Pattern Java - Javatpoint. Disponível em: <https://www.javatpoint.com/visitor-design-pattern-java>.

# Feito por Ducher & Moises