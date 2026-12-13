# Plataforma Colaborativa de Atividades Físicas

Projeto da Segunda VA da disciplina de Engenharia de Software do curso de Bacharelado em Ciência da Computação da Universidade Federal do Agreste de Pernambuco (UFAPE), período 2026.2.

## Integrantes

| Nome | GitHub |
|---|---|
| Eduardo Guilherme Gomes de Oliveira | [@EduardoGuilherme404](https://github.com/EduardoGuilherme404) |
| Emanuel de Lima Paz | [@EmanuelLimaa](https://github.com/EmanuelLimaa) |
| Lucas Tchaikovsky dos Santos Rodrigues | [@Lucas210301](https://github.com/Lucas210301) |
| Ray José Teixeira de Santana | [@RayTeixeira05](https://github.com/RayTeixeira05) |
| Vinicius Lopes Rocha | [@viniciuslopesr-coder](https://github.com/viniciuslopesr-coder) |

Professora e Product Owner: Thaís Alves Burity Rocha ([@taburity](https://github.com/taburity)).

## Sobre o Projeto

A Plataforma Colaborativa de Atividades Físicas apoia a criação e a organização de grupos de atividades físicas presenciais ou virtuais, como grupos de corrida, caminhada, ciclismo, treino funcional ou esportes coletivos. O objetivo é reunir em um só lugar o que um grupo precisa para se exercitar junto: quem participa, quais são as regras, o que será praticado, quando e onde acontecem os encontros, quem compareceu e como o grupo está evoluindo.

O sistema é composto por um frontend em Angular que se comunica, por meio de uma API REST, com um backend em Java com Spring Boot.

## Objetivos

As funcionalidades esperadas são:

- cadastro de grupos e participantes;
- definição de regras de participação;
- indicação e votação de atividades e desafios;
- planejamento de treinos e metas;
- agendamento de encontros;
- registro de presença;
- fóruns de discussão por atividade;
- acompanhamento das atividades realizadas pelo grupo.

## Tecnologias Usadas

### Frontend

- [Angular](https://angular.dev/) 22.3, criado com o Angular CLI 22.3.1
- [TypeScript](https://www.typescriptlang.org/) 6.0
- [Node.js](https://nodejs.org/) 24 LTS ou 26 LTS, com npm

### Backend

- [Java](https://adoptium.net/) 21
- [Spring Boot](https://spring.io/projects/spring-boot) 4.2, criado com o [Spring Initializr](https://start.spring.io/)
- [Maven](https://maven.apache.org/), executado pelo Maven Wrapper (`mvnw`)

### Gestão do Projeto

- [Git](https://git-scm.com/) e [GitHub](https://github.com/), com forks e pull requests
- [GitHub Projects](https://docs.github.com/pt/issues/planning-and-tracking-with-projects), com o Quadro Scrum criado a partir do template Iterative Development

## Estrutura do Repositório

```text
plataforma-atividades-fisicas/
├── backend/     projeto Java com Spring Boot
├── frontend/    projeto Angular
└── README.md
```

## Como Executar

Pré-requisitos: Git, JDK 21 ou superior, Node.js 24 LTS ou 26 LTS e Angular CLI 22 (`npm install -g @angular/cli@22`).

### Frontend

```bash
cd frontend
npm install
ng serve
```

A aplicação fica disponível em http://localhost:4200/.

### Backend

No Linux:

```bash
cd backend
./mvnw spring-boot:run
```

No Windows (PowerShell):

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Também é possível executar o método `main()` da classe `AtividadesFisicasApplication` pela IDE. O servidor fica disponível em http://localhost:8080/.

## Como Contribuir

Nenhuma alteração é feita diretamente neste repositório. Cada integrante:

1. faz um fork do repositório principal para o seu perfil;
2. clona o seu fork e cria uma branch para a tarefa;
3. faz commits seguindo o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/);
4. envia a branch para o seu fork com `git push`;
5. abre um pull request para a branch `main` do repositório principal, que é revisado e integrado com merge.

## Quadro Scrum

As histórias de usuário e as tarefas são gerenciadas no [Quadro Scrum do GitHub Projects](https://github.com/orgs/ufape-es-atividades-fisicas/projects/1).

## Status do Projeto

Em desenvolvimento. Primeira iteração: organização e repositório principal, projetos Angular e Spring Boot criados e configurados e Quadro Scrum criado.
