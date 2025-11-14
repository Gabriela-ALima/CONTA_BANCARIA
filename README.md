## 🏦 Sistema de Conta Bancária — TypeScript (POO)

Este projeto é um sistema simples de conta bancária desenvolvido em **TypeScript**, organizado com conceitos de **Programação Orientada a Objetos (POO)** como classes, herança, encapsulamento, abstração e controllers.

O objetivo é simular operações bancárias reais como criação de contas, depósitos, saques e transferências.

---


### 📁 Estrutura do Projeto

A organização do projeto segue a segregação de responsabilidades em POO e MVC (Model-View-Controller, adaptado para um contexto de terminal):

/src
 ├── controllers/
 │       └── ContaController.ts  // 🎮 Lógica de Negócio e CRUD
 ├── models/
 │       ├── Conta.ts            // 🧱 Classe Abstrata (Base)
 │       ├── ContaCorrente.ts    // 🔄 Herança e Implementação
 │       └── ContaPoupanca.ts    // 🔄 Herança e Implementação
 ├── util/
 │       └── colors.ts           // 🎨 Utilitário de Estilização
.gitignore
package.json
tsconfig.json
README.md                       // Este arquivo

---

### 🌟 Funcionalidades

Toda a lógica está centralizada no `ContaController`, que oferece as seguintes operações:

* **Criar** nova conta bancária
* **Listar** todas as contas
* **Buscar** conta específica (por número)
* **Atualizar** dados da conta
* **Excluir** conta
* **Depositar** valores
* **Sacar** valores
* **Transferir** entre contas

---

### 🧠 Conceitos de POO Utilizados

#### 🧱 Classe Abstrata (`Conta.ts`)

Define a base para diferentes tipos de contas. Contém atributos essenciais (número, saldo, etc.) e declara comportamentos obrigatórios, garantindo a **Abstração** dos detalhes.

#### 🔄 Herança

* `ContaCorrente` **herda** de `Conta`.
* `ContaPoupanca` **herda** de `Conta`.

Isso permite que as classes filhas reutilizem a estrutura base e implementem suas regras específicas (como limites ou rendimentos).

#### 🔐 Encapsulamento

O controle de acesso aos atributos é realizado usando modificadores (`private`, `protected`), e o acesso externo é feito de forma segura através de **Getters** e **Setters**, protegendo a integridade dos dados.

#### 🎮 Controller (`ContaController.ts`)

Centraliza a **lógica de negócio**, gerenciando o *array* de contas, executando operações de CRUD, Depósito, Saque e Transferência, e realizando validações simples.

#### 🎨 Utilitário (`colors.ts`)

Arquivo auxiliar com códigos de cor para estilizar as mensagens de saída no terminal, melhorando a visualização e feedback.