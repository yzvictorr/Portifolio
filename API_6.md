# API 6º Semestre – AkaVision

<h1 align="center">
  AkaVision
</h1>

<h2 align="center">
  Classificador de Documentos Técnicos
</h2>

---

## 🤝 Parceiro Acadêmico

**AKAER**

---

## 📋 Resumo do Projeto

O projeto foi desenvolvido durante o **6º semestre do curso de Tecnologia em Banco de Dados**, em parceria com a **AKAER**.

A empresa trabalha com um grande volume de especificações e documentos técnicos. O principal desafio identificado foi a dificuldade de localizar informações específicas nesses documentos, um processo manual, demorado e sujeito a erros.

A solução proposta consiste em um **classificador de documentos técnicos**, capaz de organizar os documentos e responder perguntas sobre o seu conteúdo utilizando inteligência artificial.

O sistema utiliza a técnica de **RAG (Retrieval-Augmented Generation)** sobre especificações técnicas do acervo **EverySpec**, permitindo que as respostas apresentadas indiquem o **documento e a página de origem** da informação.

---

## 🎯 Objetivo do Projeto

O objetivo principal é **classificar documentos técnicos e facilitar a consulta às informações contidas neles**, tornando a busca mais rápida e as respostas mais confiáveis.

A aplicação busca permitir que o usuário acompanhe e valide os documentos e encontre informações sem precisar percorrer manualmente cada especificação.

Entre os principais objetivos da solução estão:

* Organizar e classificar os documentos técnicos;
* Permitir a validação dos documentos por meio de uma fila de validação;
* Responder perguntas sobre os documentos com indicação da fonte;
* Realizar buscas semânticas (vetoriais) no conteúdo dos documentos;
* Executar a inteligência artificial localmente, sem serviços externos;
* Garantir a autenticação dos usuários;
* Armazenar as credenciais separadamente, em conformidade com a LGPD.

---

## 🛠️ Tecnologias Adotadas

<div align="center">

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vuejs/vuejs-original.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/django/django-plain.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytest/pytest-original.svg" width="80">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="80">

</div>

<br>

* **Vue.js / Vite:** desenvolvimento da interface frontend e das telas da aplicação.
* **Python:** linguagem utilizada no backend e no pipeline de processamento dos documentos.
* **Django:** desenvolvimento do backend e da API REST, com autenticação JWT.
* **PostgreSQL:** armazenamento e gerenciamento dos dados, com bancos separados para documentos e credenciais.
* **pgvector:** armazenamento dos embeddings e realização da busca vetorial.
* **Ollama (bge-m3 e Llama 3.2):** geração dos embeddings e das respostas, com modelos executados localmente.
* **Docker / Docker Compose:** configuração e execução dos bancos de dados do ambiente.
* **pytest:** testes unitários e de integração do backend.
* **GitHub Actions:** pipeline de integração contínua (lint, testes e análise de qualidade).
* **SonarQube:** análise de qualidade e cobertura do código.
* **Git / GitHub:** versionamento e colaboração no desenvolvimento.
* **Jira:** organização das tarefas e acompanhamento das Sprints.

O projeto é organizado em repositórios separados de **Frontend** e **Backend**, reunidos em um repositório agregador junto com a documentação.

---

## 🎯 Contribuições Individuais

### 🖥️ Desenvolvimento do Frontend

Uma das minhas principais contribuições no projeto foi no **desenvolvimento do frontend** em Vue.js.

Participei da implementação de telas e funcionalidades relacionadas aos documentos técnicos, com destaque para as **ações de validação de documentos** e a **fila de validação**, que permitem acompanhar e tratar os documentos que precisam ser validados.

Também trabalhei na integração do frontend com a API do backend, consumindo os endpoints responsáveis pelos dados apresentados nas telas.

---

### 🧪 Testes de Integração

Na parte de DevOps do projeto, fiquei responsável pelos **testes de integração**.

Esses testes verificam se as diferentes partes da aplicação funcionam corretamente em conjunto, como a API, as regras de negócio e o banco de dados.

Os testes são executados automaticamente no pipeline de **integração contínua (GitHub Actions)** a cada Pull Request, utilizando um banco **PostgreSQL**, o que ajuda a identificar problemas antes que as alterações sejam integradas à branch principal.

---

### 🔄 Fluxo de Desenvolvimento

Durante o projeto, segui o fluxo de trabalho definido pela equipe:

* Criação de uma branch para cada tarefa a partir da branch `develop`, usando o código da task do Jira;
* Commits padronizados no formato `<tipo>: AKA-<número> <descrição>`;
* Abertura de Pull Requests com revisão e aprovação de outro integrante;
* Integração das alterações somente após a aprovação do pipeline de CI.

---

### 👥 Trabalho em Equipe

Participei do desenvolvimento colaborativo com os demais integrantes do Dev Team.

O projeto utiliza uma organização baseada em **Product Backlog, User Stories e Sprints**, com as tarefas registradas e acompanhadas no **Jira**.

---

## 📚 Aprendizados Efetivos

Durante este projeto, pude aprofundar meus conhecimentos em **desenvolvimento frontend, testes automatizados e integração contínua**.

Um dos principais aprendizados foi a importância dos **testes de integração** e do pipeline de CI para garantir a qualidade do código em um projeto com vários integrantes trabalhando ao mesmo tempo.

Também tive contato com um novo stack de backend, utilizando **Python e Django**, e com o uso de **PostgreSQL com pgvector** para armazenar e pesquisar informações por similaridade.

Outro aprendizado importante foi entender o funcionamento de uma solução baseada em **RAG**, desde a extração do texto dos documentos até a geração de respostas com indicação da fonte.

Além disso, o projeto reforçou boas práticas de colaboração, como padronização de branches e commits, revisão de código por Pull Requests e cuidados com a proteção de dados (LGPD).

---

## 💻 Hard Skills

| Tecnologia / Metodologia    |  Nota | Classificação           |
| --------------------------- | ----: | ----------------------- |
| Vue.js                      | ★★★★★ | Sei fazer com Autonomia |
| Git / GitHub                | ★★★★★ | Sei fazer com Autonomia |
| Testes de Integração        | ★★★★☆ | Sei fazer com Ajuda     |
| pytest                      | ★★★★☆ | Sei fazer com Ajuda     |
| GitHub Actions (CI)         | ★★★★☆ | Sei fazer com Ajuda     |
| Python                      | ★★★★☆ | Sei fazer com Ajuda     |
| Django                      | ★★★★☆ | Sei fazer com Ajuda     |
| PostgreSQL                  | ★★★★☆ | Sei fazer com Ajuda     |
| Docker / Docker Compose     | ★★★★☆ | Sei fazer com Ajuda     |
| pgvector / Busca Vetorial   | ★★★☆☆ | Entendi                 |
| RAG / Embeddings            | ★★★☆☆ | Entendi                 |
| SonarQube                   | ★★★☆☆ | Entendi                 |
| Ollama                      | ★★☆☆☆ | Ouvi falar              |

---

## 🤝 Soft Skills

| Habilidade             | Descrição                                                              |
| ---------------------- | ---------------------------------------------------------------------- |
| Trabalho em Equipe     | Colaboração com os integrantes durante o desenvolvimento do projeto.   |
| Comunicação            | Alinhamento das funcionalidades e atividades com a equipe.             |
| Organização            | Organização das tarefas e acompanhamento do desenvolvimento.           |
| Resolução de Problemas | Busca por soluções para problemas encontrados durante a implementação. |
| Proatividade           | Participação ativa no desenvolvimento das funcionalidades.             |

---

## 🔗 Repositório

<a href="https://github.com/DenariusData/API-6SEM">
<img src="https://img.shields.io/badge/GitHub-Repositório%20do%20Projeto-181717?style=for-the-badge&logo=github">
</a>

---
