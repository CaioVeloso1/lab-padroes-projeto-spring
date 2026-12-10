# Lab Padrões de Projeto com Spring

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)
![H2](https://img.shields.io/badge/Banco-H2-1021FF)

Projeto desenvolvido no **Bootcamp de Java com Spring Boot e IA**, uma parceria entre o **Itaú** e a **DIO (Digital Innovation One)**.

O laboratório tem como tema a aplicação de **padrões de projeto (GoF)** em uma aplicação **Spring Boot**, aproveitando os recursos do framework (injeção de dependências, Spring Data JPA, Spring Web MVC e Spring Cloud OpenFeign) para construir uma API organizada, enxuta e de fácil manutenção.

## Sobre o projeto

A aplicação serve de base para praticar, na prática, como os conceitos clássicos de design de software se encaixam no ecossistema Spring:

- **Singleton**: os *beans* gerenciados pelo Spring são singletons por padrão.
- **Strategy**: comportamentos intercambiáveis encapsulados em interfaces.
- **Facade**: uma interface simplificada para esconder a complexidade de subsistemas e integrações.

A presença do **Spring Cloud OpenFeign** no projeto permite consumir APIs externas de forma declarativa, e o **Spring Data JPA** com **H2** cuida da persistência em memória.

## Tecnologias

| Tecnologia | Versão / Uso |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.2.0 |
| Spring Web MVC | Camada web / API REST |
| Spring Data JPA | Persistência de dados |
| Spring Cloud OpenFeign | Consumo declarativo de APIs externas (Spring Cloud 2026.0.0) |
| H2 Database | Banco de dados em memória (com console web) |
| Maven (Wrapper) | Gerenciamento de dependências e build |
| JUnit / Spring Boot Test | Testes automatizados |

## Estrutura do projeto

```text
lab-padroes-projeto-spring/
├── .mvn/wrapper/
│   └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/one/digitalinnovation/gof/
│   │   │   └── LabPadroesProjetoSpringApplication.java
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/java/one/digitalinnovation/gof/
│       └── LabPadroesProjetoSpringApplicationTests.java
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## O que aprendi

- Como o Spring aplica o padrão **Singleton** no gerenciamento de *beans*.
- Como organizar variações de comportamento com **Strategy**.
- Como simplificar o acesso a subsistemas e APIs externas com **Facade** e **OpenFeign**.
- Boas práticas de estruturação de um projeto Spring Boot com Maven.
