# Explorando Padrões de Projeto na Prática com Java 🚀

## Visão Geral

Este projeto é uma solução prática para demonstrar a aplicação de três padrões de projeto fundamentais em Java: **Singleton**, **Strategy** e **Facade**. O cenário utilizado é um sistema simplificado de processamento de pedidos em uma loja virtual, onde cada padrão resolve um problema de design específico.

O objetivo principal é criar um código modular, flexível e de fácil manutenção, que sirva como um exemplo claro de como esses padrões podem ser combinados para construir sistemas robustos.

---

## Padrões de Projeto Implementados

### 1. Singleton 🎯

O padrão **Singleton** foi aplicado para gerenciar as configurações globais da loja, como a URL da API de pagamento e a chave de serviço de e-mail. A classe `StoreSettings` garante que haja apenas uma única instância de configurações em toda a aplicação, evitando duplicação e garantindo consistência.

### 2. Strategy 🧩

O padrão **Strategy** foi utilizado para lidar com diferentes lógicas de negócio de forma intercambiável. As interfaces `FreightCalculationStrategy` (cálculo de frete) e `PaymentStrategy` (processamento de pagamento) permitem que novas estratégias (como `PixPayment` ou `DHLFreight`) sejam adicionadas facilmente, sem a necessidade de modificar o código central que as utiliza.

### 3. Facade 🏗️

O padrão **Facade** fornece uma interface unificada e simplificada para um subsistema complexo. A classe `OrderFacade` atua como uma fachada para o processo de pedido. Ela orquestra as chamadas para as estratégias de frete e pagamento, além de utilizar o Singleton de configurações, escondendo a complexidade da lógica de negócio do cliente (a classe `Main`).

---

## 📁 Estrutura do projeto

```bash
src
└── main
└── java
└── br
└── com
└── dio
├── facade
│   └── OrderFacade.java
├── singleton
│   └── StoreSettings.java
├── strategy
│   ├── ... (Interfaces e classes de frete/pagamento)
│   └── ...
└── Main.java
```


## Como Executar o Projeto

1.  Clone o repositório.
2.  Abra o projeto em sua IDE (como o IntelliJ IDEA).
3.  Navegue até a classe `Main.java`.
4.  Execute a classe `Main` para ver a demonstração dos padrões em ação.

---

## 🤝 Contribuindo

Este repositório foi criado com fins educacionais.  
Sinta-se à vontade para contribuir, compartilhar e deixar sugestões!

- ⭐️ Dê uma estrela no projeto
- 🐛 Encontre e reporte issues
- 🔗 Compartilhe com quem possa se beneficiar

---

### 🧑‍💻 Sobre este repositório

Este repositório foi criado por [Danielle Costa](https://www.linkedin.com/in/daniellecostadev/) como parte de seus estudos sobre Design Patterns.

> O conteúdo base do README e do desafio foi disponibilizado pelo instrutor [Venilton Falvo](https://www.linkedin.com/in/falvojr/) por meio da plataforma [Digital Innovation One (DIO)](https://web.digitalinnovation.one/).
