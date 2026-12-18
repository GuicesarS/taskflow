# 📋 TaskFlow

> Aplicação Web de gestão de tarefas (To-Do List), desenvolvida como projeto integrador da disciplina de Desenvolvimento Web FullStack.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Módulo atual](https://img.shields.io/badge/módulo%20atual-2%20·%20HTML-E34F26)

---

## 📖 Sobre o projeto

O **TaskFlow** é uma aplicação para organizar tarefas do dia a dia: criar, consultar, editar e eliminar tarefas, acompanhando o estado de cada uma.

O projeto é **evolutivo**: cresce ao longo dos módulos do curso. Cada etapa acrescenta uma tecnologia nova e melhora o que já existe, pelo que o repositório serve também como registo do meu percurso de aprendizagem.

---

## 🧱 Módulo 2 — Estrutura HTML

Nesta etapa foi construída a **estrutura HTML** da aplicação, preparando-a para receber CSS e JavaScript nos módulos seguintes. Não foram usados CSS, JavaScript nem back-end.

### Páginas

| Ficheiro | Conteúdo |
|----------|----------|
| `index.html` | Página inicial, com a apresentação do TaskFlow |
| `adicionarTarefa.html` | Formulário para criar uma nova tarefa |
| `listaTarefas.html` | Tabela com as tarefas registadas e as respetivas ações |

As três páginas partilham o mesmo cabeçalho, menu de navegação e rodapé.

### Operações CRUD representadas

Nesta fase as operações ainda **não são funcionais**: estão apenas representadas na interface, e serão implementadas nos próximos módulos.

| Operação | Como está representada |
|----------|------------------------|
| **Create** (criar) | Formulário com título, descrição, data limite e prioridade, e o botão "Adicionar Tarefa" |
| **Read** (consultar) | Tabela com três tarefas fictícias: título, descrição, data limite, prioridade e estado |
| **Update** (atualizar) | Botão "Editar" e caixa de seleção para marcar a tarefa como concluída |
| **Delete** (eliminar) | Botão "Eliminar" em cada tarefa |

### Boas práticas aplicadas

- **Estrutura base completa:** `DOCTYPE`, idioma (`lang="pt-PT"`) e metadados `charset`, `viewport` e `description` em todas as páginas.
- **HTML semântico:** `header`, `nav`, `main`, `section` e `footer`, com uma hierarquia de títulos lógica (um `h1` por página e secções com `h2`).
- **Formulário acessível:** cada campo tem um `label` associado, tipos adequados (`text`, `date`, `select`, `textarea`) e validação nativa com `required`.
- **Acessibilidade na tabela:** as caixas de seleção e os botões têm `aria-label` com o nome da tarefa (por exemplo, "Editar Estudar React"), para que os leitores de ecrã saibam a que tarefa se referem.
- **Navegação por teclado:** todos os links, campos e botões são elementos nativos e por isso acessíveis com a tecla Tab.
- **Validação:** documentos verificados no [W3C Nu HTML Checker](https://validator.w3.org/nu/).

---

## 🗂️ Estrutura do repositório

```
taskflow/
├── Estudos/HTML/Conceitos/   # Exercícios de estudo dos conceitos de HTML
├── Exercícios/
│   ├── Algoritmos/           # Algoritmos do Módulo 1
│   └── Fluxogramas/          # Fluxogramas do Módulo 1
├── Projeto/taskflow/         # Aplicação TaskFlow (Módulo 2)
│   ├── index.html
│   ├── adicionarTarefa.html
│   └── listaTarefas.html
└── README.md
```

---

## 🚀 Como visualizar

```bash
# Clonar o repositório
git clone https://github.com/GuicesarS/taskflow.git

# Entrar na pasta da aplicação
cd taskflow/Projeto/taskflow
```

Depois, basta abrir o ficheiro `index.html` num navegador: não é preciso instalar nada nem iniciar um servidor. A partir da página inicial, o menu dá acesso às outras páginas.

---

## 🗺️ Roadmap de evolução

| Etapa | Tecnologia | O que será feito | Estado |
|:-----:|------------|------------------|:------:|
| 0 | **Lógica** | Algoritmos e fluxogramas | ✅ Concluído |
| 1 | **HTML** | Estrutura das páginas e marcação semântica | ✅ Concluído |
| 2 | **CSS** | Estilização, layout responsivo e identidade visual | ⏳ Pendente |
| 3 | **JavaScript** | Interatividade: adicionar, editar, concluir e eliminar tarefas | ⏳ Pendente |
| 4 | **TypeScript** | Tipagem do código para mais segurança e organização | ⏳ Pendente |
| 5 | **Node.js** | Back-end com API para guardar e obter as tarefas | ⏳ Pendente |
| 6 | **React** | Reconstrução do front-end com componentes reutilizáveis | ⏳ Pendente |

> Legenda: ⏳ Pendente · 🚧 Em curso · ✅ Concluído

---

## 🛠️ Tecnologias

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
</p>

---

## 👤 Autor

Desenvolvido por **Guilherme César Soares Silva** no âmbito da disciplina **Desenvolvimento Web FullStack** — **Universidade Twofold**.
