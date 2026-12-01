# 🏖️ SmartPraia

### Plataforma SaaS para Gestão de Quiosques e Restaurantes de Praia

O **SmartPraia** é um projeto em desenvolvimento que tem como objetivo oferecer uma solução digital para gerenciamento de quiosques e restaurantes, simplificando operações e centralizando a administração dos estabelecimentos em uma única plataforma.

A proposta é desenvolver uma aplicação SaaS multiestabelecimento, permitindo que diferentes restaurantes utilizem o sistema de forma independente e segura.

## 🚀 Objetivo do Projeto

Desenvolver uma plataforma que permita aos proprietários e gestores administrar seus estabelecimentos, usuários, operações e atendimento, com controle de acesso e isolamento de dados entre restaurantes.

## 🛠️ Tecnologias Utilizadas

### Back-end
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- APIs REST
- JWT (JSON Web Token)
- Maven

### Banco de Dados
- PostgreSQL
- H2 Database
- Flyway

### Ferramentas
- Git
- GitHub
- Eclipse

## 🔐 Funcionalidades Implementadas

- Cadastro e gerenciamento de restaurantes.
- Cadastro e gerenciamento de usuários.
- Autenticação utilizando JWT.
- Controle de acesso baseado em perfis de usuários.
- Associação de usuários a estabelecimentos.
- Isolamento de dados entre restaurantes.
- Configuração de segurança utilizando Spring Security.
- Versionamento e gerenciamento de banco de dados com Flyway.

## 👥 Perfis de Usuários

O sistema contempla diferentes níveis de acesso:

- SUPER_ADMIN
- PROPRIETARIO
- GERENTE
- GARCOM
- COZINHA
- CAIXA

Cada perfil possui responsabilidades e permissões específicas dentro da plataforma.

## 🏗️ Arquitetura e Desenvolvimento

O projeto utiliza Java e Spring Boot na construção do Back-end, com organização em camadas e utilização de Spring Data JPA para persistência de dados.

A segurança é estruturada com Spring Security e autenticação baseada em tokens JWT.

A arquitetura multiestabelecimento busca garantir que cada restaurante tenha acesso somente aos dados correspondentes ao seu contexto.

## 📌 Status do Projeto

🚧 Em desenvolvimento.

O SmartPraia está sendo desenvolvido de forma incremental, com implementação progressiva dos módulos e funcionalidades da plataforma.

## 🎯 Próximas Etapas

- Evolução do módulo de pedidos.
- Gestão de mesas e guarda-sóis.
- Fluxo de atendimento dos garçons.
- Integração com operações da cozinha.
- Gestão de pagamentos.
- Evolução da experiência do cliente.

## 👨‍💻 Desenvolvedor

**Rogério Pereira de Lima**

Desenvolvedor de Software | Java | Spring Boot | Back-end

GitHub: https://github.com/Enzoroge

LinkedIn: https://www.linkedin.com/in/rog%C3%A9rio-pereira-de-lima-066b89236/

---

*Projeto pessoal desenvolvido para estudo, evolução técnica e aplicação prática de conceitos de desenvolvimento de software e arquitetura SaaS.*
