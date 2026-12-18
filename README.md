# 📋 TaskFlow

> Aplicação Web de gestão de tarefas (To-Do List), desenvolvida como projeto integrador da disciplina de Desenvolvimento Web FullStack.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Módulo atual](https://img.shields.io/badge/módulo%20atual-2%20·%20HTML-E34F26)

---

## 📖 Sobre o projeto

O **TaskFlow** é uma aplicação Web que tem como objetivo facilitar a organização e a gestão de tarefas do dia a dia, permitindo criar, consultar, editar, concluir e eliminar tarefas.

O projeto será desenvolvido progressivamente ao longo dos módulos do curso, aplicando os conhecimentos adquiridos em cada etapa.

Este repositório serve também como registo da minha evolução e aprendizagem no desenvolvimento Web FullStack.

---

## 🧱 Módulo 2 — Estrutura HTML

Nesta etapa foi desenvolvida a estrutura HTML da aplicação, com foco na organização do código, na utilização de elementos semânticos, na acessibilidade e nas boas práticas de desenvolvimento Web.

Foi utilizada uma pequena regra de CSS interno para controlar o espaçamento entre os campos do formulário. A estilização completa, a interatividade com JavaScript e o back-end serão desenvolvidos nos próximos módulos.

### Páginas desenvolvidas

| Ficheiro | Descrição |
|---|---|
| `index.html` | Página inicial com a apresentação do TaskFlow. |
| `adicionarTarefa.html` | Formulário para adicionar novas tarefas. |
| `listaTarefas.html` | Tabela com a listagem das tarefas e as respetivas ações. |

Todas as páginas possuem uma estrutura consistente, com cabeçalho, menu de navegação, conteúdo principal e rodapé.

### Operações CRUD

Nesta fase, as operações CRUD estão apenas representadas na interface HTML. A implementação das suas funcionalidades será realizada nos próximos módulos.

| Operação | Representação na interface |
|---|---|
| **Create — Criar** | Formulário com título, descrição, data limite, prioridade e botão de submissão. |
| **Read — Consultar** | Tabela com três tarefas fictícias e as respetivas informações. |
| **Update — Atualizar** | Botão de edição e caixa de seleção para marcar uma tarefa como concluída. |
| **Delete — Eliminar** | Botão de eliminação associado a cada tarefa. |

---

## 📚 Conceitos e boas práticas aplicadas

### Estrutura e HTML semântico

- Utilização de `DOCTYPE` e definição do idioma com `lang="pt-PT"`.
- Configuração dos metadados `charset`, `viewport` e `description`.
- Utilização de elementos semânticos como `header`, `nav`, `main`, `section` e `footer`.
- Organização hierárquica dos títulos com `h1` e `h2`.
- Indentação e organização do código para facilitar a leitura e a manutenção.

### Formulários

- Associação dos elementos `label` aos respetivos campos através dos atributos `for` e `id`.
- Utilização do atributo `name` para identificar os dados do formulário.
- Utilização de elementos adequados a cada informação: `input`, `textarea` e `select`.
- Validação nativa dos campos obrigatórios através do atributo `required`.
- Utilização de `button type="submit"` para representar a submissão do formulário.
- Agrupamento dos campos através de elementos `div`, evitando a utilização de `br` para criar espaçamentos.
- Reutilização da classe `form-group` para controlar o espaçamento entre os grupos de campos através de CSS interno.

### Tabelas

- Utilização dos elementos `table`, `thead`, `tbody`, `tr`, `th` e `td` para estruturar os dados.
- Separação entre os cabeçalhos e os dados da tabela.
- Utilização de `scope="col"` para identificar os cabeçalhos das colunas.
- Utilização de `scope="row"` para identificar os cabeçalhos das linhas.
- Utilização de cabeçalhos semânticos para identificar cada tarefa, em vez de recorrer apenas à formatação visual com a tag `b`.

### Acessibilidade

- Associação dos campos do formulário aos respetivos rótulos.
- Utilização do atributo `aria-label` nos botões de edição, eliminação e nas caixas de seleção, identificando a tarefa associada a cada ação.
- Utilização do atributo `scope` para facilitar a interpretação dos dados das tabelas por tecnologias de apoio, como leitores de ecrã.
- Utilização de elementos HTML nativos que permitem a navegação através do teclado.

### Versionamento

- Utilização do Git para controlo de versões.
- Utilização do GitHub para alojamento do código-fonte.
- Commits descritivos em inglês, identificando as alterações realizadas ao longo do desenvolvimento.
- Preservação dos exercícios e dos conteúdos desenvolvidos nos módulos anteriores.

---

## 🗂️ Estrutura do repositório

```
taskflow/
├── Estudos/
│   └── HTML/
│       └── Conceitos/
├── Exercícios/
│   ├── Algoritmos/
│   └── Fluxogramas/
├── Projeto/
│   └── taskflow/
│       ├── index.html
│       ├── adicionarTarefa.html
│       └── listaTarefas.html
└── README.md
```

- **Estudos:** exemplos e exercícios realizados durante a aprendizagem.
- **Exercícios:** atividades desenvolvidas ao longo dos módulos.
- **Projeto:** código-fonte da aplicação TaskFlow.

---

## 🚀 Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/GuicesarS/taskflow.git
```

### 2. Aceder à pasta da aplicação

```bash
cd taskflow/Projeto/taskflow
```

### 3. Abrir a aplicação

Abrir o ficheiro `index.html` num navegador Web.

Nesta etapa, não é necessário instalar dependências ou iniciar um servidor.

---

## 🛠️ Tecnologias

### Tecnologias utilizadas

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> O CSS foi utilizado apenas para pequenos ajustes de espaçamento no formulário.

### Tecnologias previstas

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)

---

## 🗺️ Roadmap

| Etapa | Tecnologia | Objetivo | Estado |
|:---:|---|---|:---:|
| 1 | Lógica de programação | Algoritmos e fluxogramas | ✅ Concluído |
| 2 | HTML | Estrutura semântica das páginas | ✅ Concluído |
| 3 | CSS | Estilização e design responsivo | ⏳ Pendente |
| 4 | JavaScript | Interatividade e manipulação do DOM | ⏳ Pendente |
| 5 | TypeScript | Tipagem e organização do código | ⏳ Pendente |
| 6 | Node.js | Desenvolvimento do back-end e API | ⏳ Pendente |
| 7 | React | Desenvolvimento do front-end com componentes reutilizáveis | ⏳ Pendente |

> Legenda: ⏳ Pendente · 🚧 Em desenvolvimento · ✅ Concluído

---

## 🔍 Validação

A validação da estrutura HTML pode ser realizada através do [W3C Nu HTML Checker](https://validator.w3.org/nu/).

---

## 👤 Autor

Desenvolvido por **Guilherme César Soares Silva** no âmbito da disciplina de **Desenvolvimento Web FullStack — Universidade Twofold**.

[GitHub — GuicesarS](https://github.com/GuicesarS)