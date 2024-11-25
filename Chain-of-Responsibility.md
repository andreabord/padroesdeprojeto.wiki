Autores:
- Augusto Henrique de Souza Miranda.
- Thomas Tavares Tomaz.

Documentação:
- https://drive.google.com/drive/folders/1WnVGmWOoXO0GoHz9Xfb0xEx428nTi_f6?usp=sharing.

## INTRODUÇÃO

Intenção Oficial: *“Evita o acoplamento do remetente de uma solicitação ao seu destinatário, dando a mais de um objeto a chance de tratar a solicitação. Encadeia os objetos receptores e passa a solicitação ao longo da cadeia até que um objeto a trate.”*

No livro Design Patterns: elements of reusable object-oriented software, o exemplo utilizado é um recurso de ajuda sensível ao contexto em uma interface gráfica. O usuário pode obter informações de ajuda clicando em diferentes partes da interface. Nesse caso, o sistema não sabe previamente qual objeto será selecionado, e nem todos os objetos têm informações de ajuda específicas. O padrão chain of responsibility é aplicado para organizar os objetos em cadeia e processar a solicitação, passando-a adiante até encontrar um objeto que possa tratá-la.

Em outras palavras, o sistema permite que uma requisição percorra uma sequência de objetos, cada um verificando se é responsável por tratá-la, repassá-la ao próximo ou finalizar a requisição. Isso remove a necessidade de um sistema rígido e acoplado, facilitando alterações na ordem dos objetos da cadeia e adicionando flexibilidade para as variáveis em tempo de execução.

Ao utilizar esse padrão, são aplicados os princípios de:
- Responsabilidade Única (SRP): Cada objeto é responsável por um único tipo de processamento.
- Aberto/Fechado (OCP): Novos objetos ou comportamentos podem ser adicionados sem modificar os processos existentes.

## CONTEXTO

A fim de exemplificar a utilização do padrão chain of responsibility, o seguinte fluxo de login de um sistema web foi proposto:
1. Cliente faz uma solicitação HTTP com as credenciais (input).
2. Senha criptografada para fins de segurança.
3. Verificação das credenciais no banco de dados.
4. Condições adicionais, como CAPTCHA ou múltiplas tentativas de acesso na conta.

## PROBLEMA

Se a sequência de verificações da solicitação HTTP for implementada em uma única classe, o princípio de Responsabilidade Única (*Single Responsibility Principle*) será violado, já que essa classe passará a acumular várias responsabilidades.

Essa abordagem também prejudica o Princípio Aberto/Fechado (*Open/Closed Principle*), tornando o código difícil de estender e modificar, já que qualquer alteração em um tipo de verificação exigirá modificações na mesma classe.

Além disso, ao implementar todas as verificações em uma única classe, podemos enfrentar problemas de desempenho, uma vez que diferentes tipos de verificação podem ter tempos de execução muito distintos. Por exemplo, a verificação de senha criptografada pode ser rápida, enquanto a validação no banco de dados pode levar mais tempo dependendo da consulta e da carga do sistema. Se todas as verificações forem feitas de forma sequencial em uma única classe, o tempo total de execução da requisição dependerá de cada uma dessas etapas, o que pode prejudicar a performance do sistema.

## SOLUÇÃO

Usando o padrão *chain of responsibility*, é possível dividir essas responsabilidades em diferentes objetos, cada um encarregado de uma verificação específica, podendo controlar e otimizar cada verificação de maneira independente permitindo, por exemplo, que verificações mais rápidas sejam realizadas antes de verificações mais pesadas, melhorando a eficiência geral. Isso torna o código mais modular, organizado e aderente aos princípios de design.

Portanto, será implementada uma estrutura de classes distintas para cada tipo de verificação. Uma classe *Handler* (como uma interface ou classe abstrata) será responsável por definir os métodos para processar a requisição, decidir se a verificação já está finalizada e é final ou se deve ser encaminhada para o próximo objeto na cadeia. Também serão criadas classes concretas, como *VerificaBancoHandler*, *CriptografiaCheckHandler* e *CAPTCHAHandler*, em que cada uma delas implementará a lógica específica para a verificação específica necessária. Dessa forma, cada classe será responsável por uma única tarefa, garantindo maior modularidade, clareza e aderência aos princípios de design.

## DIAGRAMA DE CLASSES

![Diagrama](https://github.com/user-attachments/assets/80266097-c4f4-4484-bdae-ec249356e75b)

## CÓDIGO-FONTE

### Handler.h
```c++
#ifndef HANDLER_H
#define HANDLER_H

#include <iostream>
#include <string>

using namespace std;

class Handler {
protected:
    Handler* nextHandler = nullptr;

public:
    virtual ~Handler() = default;

    void setNext(Handler* handler) {
        nextHandler = handler;
    }

    virtual void handle(const string& request) {
        if (nextHandler) {
            nextHandler->handle(request);
        }
    }
};
#endif
```
### ConcreteHandlers.h
```c++
#include "Handler.h"

class VerificaBancoHandler : public Handler {
public:
    void handle(const string& request) override {
        if (request.empty()) {
            cout << "Input invalido\n";
        } else {
            cout << "Dados encontrados no banco de dados.\n";
            Handler::handle(request);
        }
    }
};

class CriptografiaCheckHandler  : public Handler {
public:
    void handle(const string& request) override {
        cout << "Criptografando senha...\n";
        string encrypted = "[encrypted]" + request;
        cout << "Senha criptografada: " << encrypted << "\n";
        Handler::handle(encrypted);
    }
};

class CAPTCHAHandler : public Handler {
public:
    void handle(const string& request) override {
        cout << "Verificando CAPTCHA...\n";
        if (request == "[encrypted]valid_user") {
            cout << "Login bem-sucedido.\n";
        } else {
            cout << "Usuario ou senha invalidos.\n";
        }
    }
};
```
### main.cpp
```c++
#include "ConcreteHandlers.h"

int main() {
    VerificaBancoHandler validateBDHandler;
    CriptografiaCheckHandler  criptografiaCheckHandler;
    CAPTCHAHandler CAPTCHAHandler;

    validateBDHandler.setNext(&criptografiaCheckHandler);
    criptografiaCheckHandler.setNext(&CAPTCHAHandler);

    string userInput = "valid_user";
    cout << "Iniciando a cadeia de responsabilidade...\n";
    validateBDHandler.handle(userInput);

    return 0;
}
```
## REFERÊNCIAS

- **GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John.** *Design patterns: elements of reusable object-oriented software*. Boston: Addison-Wesley, 1995.
- **ACADEMIA DO PROGRAMADOR.** *Padrões de projeto em Python - Design Patterns*. *YouTube*, 7 maio de 2020. Disponível em: [link](https://youtu.be/AdzLq9FVTXs?list=PLbIBj8vQhvm0VY5YrMrafWaQY2EnJ3j8H).