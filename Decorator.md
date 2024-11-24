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

 
