# Adapter (by Roger)

### O que é?
O padrão de projeto ***Adapter*** *(Adaptador)* é um padrão de projeto do tipo estrutural que tem por objetivo criar uma interface compatível entre duas classes que normalmente não seriam diretamente compatíveis. A ideia é que ele atue como um tradutor fazendo duas clases diferentes consigam se comunicar e trabalharem de maneira conjunta.

### Qual problema o padrão se propõem a resolver?
O padrão ***Adapter*** resolve o problema de incompatibilidade de interfaces entre classes que precisam trabalhar juntas, mas possuem interfaces que não são diretamentes compatíveis. Um exemplo comum ocorre quando a classe cliente gera dados em um determinado formato, mas precisa utilizar uma biblioteca que trabalha com dados em outro formato. Em vez de reescrever a classe cliente para trabalhar com o mesmo formato da biblioteca, é criada uma classe adaptadora responsável por converter os dados de maneira que o cliente a biblioteca possam se comunicar. Se eventualmente for necessário alterar a biblioteca, ou mudar o tipo de dado gerado pelo cliente, é necessário atualizar apenas a classe adaptadora, sem precisar mexer no cliente ou na biblioteca.

As principais utilizações ocorrem quando é necessário utilizar códigos de terceiro ou código legado e para facilitar reutilização de código quando se pretende utilizar código já existente mas que não se encaixa na interface atual do projeto. Nesses casos, pode não ser possível alterar o código existente, como é comum em bibliotecas de terceiros onde não há acesso aos códigos fontes; ou onde a alteração poderia acabar gerando falhas ou dificultando a manutenção, no caso de código já existente.

### Solução proposta pelo padrão
O Padrão Adapter atua como uma ponte entre duas interfaces incompatíveis. Ele traduz as chamadas geradas pelo cliente para a interfase utilizada pela clase destino. Toda a lógica por trás das conversões necessárias fica encapsulada dentro da classe adaptadora, sem que seja necessário alterar o código das classes originais.

### Exemplo de código

### Diagrama de Classes

### Conclusão

### Referências
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley.
- **Refactoring Guru**. *Adapter*. Disponível em: [https://refactoring.guru/pt-br/design-patterns/adapter](https://refactoring.guru/pt-br/design-patterns/adapter)
- **Jones Roberto Nuzzi**. *Design Patterns — Parte 8 — Adapter*. Disponível em: [https://medium.com/@jonesroberto/desing-patterns-parte-8-adapter-21ed67ceb9ed](https://medium.com/@jonesroberto/desing-patterns-parte-8-adapter-21ed67ceb9ed)