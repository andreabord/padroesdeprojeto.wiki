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


![Decorator drawio (2)](https://github.com/user-attachments/assets/70a33d1e-85b0-495b-b936-97dcb28d1748)

## Conclusão

O padrão de projeto Decorator permite adicionar comportamentos a objetos de forma dinâmica, sem alterar sua estrutura original. Ele promove flexibilidade e modularidade, sendo útil para cenários onde a extensão de funcionalidades é necessária. Embora poderoso, seu uso deve ser moderado para evitar complexidade excessiva no código.

## Rerências

1. **Decorator: Learn when to use this design pattern and see a practical example**. Disponível em:(https://www.softplan.com.br/en/tech-writers/padrao-de-projeto-decorator/)

2. **Decorator Design Pattern**. Disponível em: https://www.geeksforgeeks.org/decorator-pattern/


