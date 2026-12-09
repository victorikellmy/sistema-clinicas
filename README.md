# API de gestão de clínicas multidisciplinares *(em desenvolvimento)*

> **Repositório vitrine.** O código-fonte é privado. Aqui ficam a visão geral e as decisões técnicas.

API REST para clínicas multidisciplinares: pacientes, agenda, convênios e o ciclo de autorização e cobrança dos procedimentos, usando a **terminologia TUSS** da saúde suplementar. Hoje está na primeira versão.

**Meu papel:** modelagem e desenvolvimento completos.

---

## ✨ Funcionalidades

| Recurso | O que faz |
|---|---|
| **Pacientes** | Cadastro e anexos (exames e documentos) |
| **Profissionais** | Cadastro dos profissionais |
| **Agendamentos** | Agenda dos profissionais |
| **Convênios** | Operadoras atendidas |
| **Guias de autorização** | Solicitação e acompanhamento das autorizações |
| **Procedimentos TUSS** | Catálogo de procedimentos no padrão TUSS |
| **Tabela de preços** | Valores por convênio e procedimento |
| **Relatórios** | Relatórios gerenciais |

---

## 🏗️ Arquitetura

- API REST em camadas (controller → service → repository) com DTOs e tratamento global de exceções
- Validação com Bean Validation
- Migrações Flyway e PostgreSQL
- Docker Compose para subir o banco localmente

---

## 🛠️ Stack

`Java 21` `Spring Boot 3.5` `REST` `JPA` `Bean Validation` `Flyway` `PostgreSQL` `Docker`

---

Contato no [meu perfil](https://github.com/victorikellmy).
