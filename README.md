# 🗂️ Organo — Organizador de Equipes e Colaboradores (React)

> 🚧 **Status do Projeto:** Em desenvolvimento (Formação *React: desenvolvendo com JavaScript* — Alura).

Aplicação web desenvolvida em **React** para cadastrar colaboradores e organizá-los visualmente em cards agrupados por times e áreas de atuação (como Programação, Front-End, Data Science, DevOps, UX e Design, Mobile e Inovação e Gestão).

---

## 🎯 Funcionalidades e Conceitos Aplicados

* **Arquitetura Baseada em Componentes:** Interface modularizada em componentes reutilizáveis (`Banner`, `Formulario`, `CampoTexto`, `ListaSuspensa`, `Botao`, `Time` e `Colaborador`).
* **Comunicação via Props:** Passagem dinâmica de dados, rótulos (*labels*), *placeholders* e opções de seleção entre componentes pai e filho.
* **Gerenciamento de Estado (`useState`):** Controle reativo dos campos de entrada (`Nome`, `Cargo`, `Imagem` e `Time`) utilizando *Controlled Components* e elevação de estado (*Lifting State Up*) para o formulário principal.
* **Submissão e Validação de Formulário:** Interceptação do evento `onSubmit` (`event.preventDefault()`), validação de campos obrigatórios (`required`) e registro de novos colaboradores no estado da aplicação.
* **Renderização Dinâmica de Times e Cards:** Exibição condicional de seções por equipe com paletas de cores personalizadas e filtragem dos colaboradores pertencentes a cada time.

---

## 🛠️ Tecnologias Utilizadas

* **React.js** (Create React App)
* **JavaScript (ES6+)**
* **HTML5 & CSS3** (estilização modular por componente)

---

## 📂 Estrutura do Projeto

```text
├── public/
│   └── imagens/          # Recursos estáticos (banner e identidade visual)
├── src/
│   ├── componentes/      # Componentes React isolados (JSX + CSS)
│   ├── App.js            # Componente raiz e gerenciamento dos times/colaboradores
│   └── index.js          # Ponto de entrada da aplicação
├── package.json          # Dependências e scripts do projeto
└── README.md             # Documentação do repositório
