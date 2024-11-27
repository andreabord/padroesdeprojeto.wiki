# Proxy

### O que é o Proxy?

O Proxy é um padrão de projeto estrutural que atua como um intermediário ou substituto para outro objeto. Ele oferece uma camada adicional de controle, permitindo gerenciar o acesso ao objeto real (chamado de RealSubject). O Proxy é usado para adicionar comportamentos ou condições sem alterar o código do objeto real.

### Problemas que o padrão de projeto Proxy resolve:
O padrão de projeto Proxy resolve problemas como controle de acesso, desempenho e monitoramento, atuando como uma camada intermediária entre o cliente e o objeto real. Ele é útil para restringir acessos (Protection Proxy), como em sistemas que permitem apenas administradores visualizar relatórios confidenciais, ou para carregar recursos sob demanda (Virtual Proxy), adiando a criação de objetos pesados até serem necessários, como imagens em uma interface gráfica.

Além disso, o Proxy pode armazenar em cache resultados para evitar recalcular ou recarregar objetos, e pode registrar atividades para auditoria ou monitoramento de desempenho. Em sistemas distribuídos, ele facilita a comunicação remota (Remote Proxy), escondendo a complexidade de conexões de rede.

### Problema: 
Você precisa implementar objetos que precisam de muitos recursos, mas você não quer instanciar tais objetos a menos/até que eles sejam requisitados pelo cliente.

### Descrição da resolução:
Desenvolver um substituto, ou proxy, objeto que: instancia o objeto real na primeira vez que o cliente faz uma solicitação de proxy, lembra a identidade desse objeto real, e então redireciona a requisição para o objeto real. Então todas as requisições subsequentes são simplesmente redirecionadas diretamente para o objeto real encapsulado.
## Diagrama de Classes

'![Diagrama de Classes do Padrão Proxy](https://upload.wikimedia.org/wikipedia/commons/b/bc/Proxy.png)'

### Explicação do Diagrama

- **Subject**: Interface comum para `RealSubject` e `Proxy`. No nosso exemplo, é a interface `Image`.'

- **RealSubject**: Objeto real que o proxy representa. No exemplo, é a classe `RealImage`.'

- **Proxy**: Classe que controla o acesso ao `RealSubject`. No exemplo, é a classe `ProxyImage`.'

- **Client**: Classe que interage com o `Subject`. No exemplo, é a classe `ProxyPatternDemo`.'


### Código Fonte:
Image

     public interface Image{
        void display(); 
      }
Real Image

     public class RealImage implements Image {  
       private String fileName;
       public RealImage(String fileName){
          this.fileName = fileName;
          loadFromDisk(fileName);
       }
       @Override
       public void display() {
          System.out.println("Displaying " + fileName);
       }
       private void loadFromDisk(String fileName){
          System.out.println("Loading " + fileName);
       }
     }
Proxy Image


     public class ProxyImage implements Image{
       private RealImage realImage;
       private String fileName;
       public ProxyImage(String fileName){
          this.fileName = fileName;
       }
       @Override
       public void display() {
          if(realImage == null){
             realImage = new RealImage(fileName);
          }
          realImage.display();
       }
     }
Proxy Pattern


     public class ProxyPatternDemo {
       public static void main(String args) {
          Image image = new ProxyImage("test_10mb.jpg");
          //image will be loaded from disk
          image.display();
          System.out.println("");
          //image will not be loaded from disk
          image.display();
       }
     }


### Explicação do Código

- **Interface `Image`**: Define o método `display()`, que será implementado tanto pela `RealImage` quanto pela `ProxyImage`.'

- **Classe `RealImage`**: Implementa a interface `Image` e representa a imagem real que será carregada do disco. O método `loadFromDisk` simula o carregamento da imagem, e o método `display` exibe o nome da imagem.'

- **Classe `ProxyImage`**: Também implementa a interface `Image` e atua como um substituto para `RealImage`. Ela contém uma referência à `RealImage` e, no método `display`, verifica se a imagem real já foi carregada. Se não, instancia `RealImage` e delega a chamada do método `display` para ela.'

- **Classe `ProxyPatternDemo`**: Demonstra o uso do padrão Proxy. Cria uma instância de `ProxyImage` e chama o método `display` duas vezes. Na primeira chamada, a imagem é carregada do disco; na segunda, a imagem já está carregada, então não há necessidade de carregá-la novamente.'



## Conclusão

O padrão de projeto **Proxy** é uma ferramenta poderosa no desenvolvimento de software, permitindo o controle de acesso e a gestão eficiente de recursos ao interpor uma camada intermediária entre o cliente e o objeto real. Sua aplicação é especialmente útil em cenários que exigem:

- **Controle de Acesso**: Restringindo o uso de determinados recursos a usuários autorizados.
- **Carregamento Sob Demanda**: Adiando a criação de objetos pesados até que sejam realmente necessários.
- **Caching**: Armazenando resultados para reutilização futura, melhorando o desempenho.
- **Registro de Atividades**: Monitorando e registrando ações para auditoria ou análise.
- **Comunicação Remota**: Facilitando a interação com objetos em diferentes endereços ou sistemas.

Ao implementar o Proxy, é possível adicionar funcionalidades ou condições específicas sem a necessidade de modificar o código do objeto real, promovendo uma arquitetura mais flexível e modular.

 
## Referências

- [Proxy - refactoring.guru](https://refactoring.guru/pt-br/design-patterns/proxy)
- [Proxy (padrões de projeto) – Wikipédia, a enciclopédia livre](https://pt.wikipedia.org/wiki/Proxy_%28padr%C3%B5es_de_projeto%29)
- [Padrão de Projeto Proxy em .NET - DevMedia](https://www.devmedia.com.br/padrao-de-projeto-proxy-em-net/22183)

## Autores

- Alexis
- Pedro Henrique