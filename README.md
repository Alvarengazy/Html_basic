 <div align="center">

# 🌐 Front-End — HTML Fundamentals

**Structure the content. Give meaning to the web. Build solid foundations.**

A practical introduction to HTML and semantic web structure.

Um estudo prático de HTML e estruturação semântica para a Web.

![HTML](https://img.shields.io/badge/Language-HTML5-E34F26)
![Front-End](https://img.shields.io/badge/Area-Front--End-61DAFB)
![Status](https://img.shields.io/badge/HTML-Completed-success)
![Documentation](https://img.shields.io/badge/Documentation-Bilingual-blue)

[English](#-english) · [Português](#-português) · [Roadmap](#-roadmap) · [Project Structure](#-project-structure)

</div>

---

<details open>
<summary><h2>🇺🇸 English</h2></summary>

## 📌 About the project

This repository documents the first stage of my Front-End development studies, focused on HTML5.

The goal was to understand how web pages are structured, how HTML elements organize content, and how semantic elements improve document meaning and accessibility.

The practical project is a personal learning page that brings together the HTML concepts studied throughout this stage.

## 📚 What you will find here

- **HTML document structure** — understanding the basic structure of an HTML document.
- **Headings and paragraphs** — organizing content with heading levels and paragraphs.
- **Attributes** — using `id`, `class`, `href`, `src`, `alt`, and other attributes.
- **Lists** — organizing information with unordered lists and list items.
- **Links and navigation** — creating external links and navigation between page sections.
- **Semantic HTML** — structuring content with `header`, `nav`, `main`, `section`, and `footer`.
- **Images** — embedding images and understanding alternative text.
- **Forms** — collecting user input with `form`, `label`, `input`, `textarea`, and `button`.
- **Tables** — organizing structured information with `table`, `thead`, `tbody`, `tr`, `th`, and `td`.

## 🧱 1. HTML document structure

An HTML document follows a basic structure:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>My first HTML page.</p>
  </body>
</html>
```

- `<!doctype html>` declares the HTML document type.
- `<html>` is the root element.
- `<head>` contains document metadata.
- `<body>` contains the visible page content.

## 🧭 2. Semantic HTML

Semantic elements describe the purpose of each part of a page.

```html
<header>
  <h1>My First Page</h1>
  <nav>
    <a href="#content">Content</a>
  </nav>
</header>

<main>
  <section id="content">
    <h2>Learning HTML</h2>
    <p>Studying Front-End development.</p>
  </section>
</main>

<footer>
  <p>Made with consistency.</p>
</footer>
```

- `header` defines a header area.
- `nav` identifies a navigation area.
- `main` contains the main content.
- `section` groups related content.
- `footer` defines a footer area.

## 🖼️ 3. Images and lists

Images can be included with the `img` element.

```html
<ul>
  <li>
    <img src="imagens/java.png" alt="" width="24" height="24" />
    Java
  </li>
</ul>
```

- `src` defines the image location.
- `alt` provides alternative text.
- `width` and `height` define image dimensions.
- `ul` creates an unordered list.
- `li` represents a list item.

## 🔗 4. Links and navigation

HTML supports both external links and navigation within the same page.

```html
<a href="https://www.w3schools.com"
   target="_blank"
   rel="noopener noreferrer">
  W3Schools
</a>

<a href="#contact">Contact</a>
```

The `href` attribute defines the destination.

An internal link can point to an element through its `id`.

## 📝 5. Forms

Forms provide a structure for collecting information from users.

```html
<form>
  <label for="name">Name:</label>
  <input type="text" name="name" id="name" required />

  <label for="email">Email:</label>
  <input type="email" name="email" id="email" required />

  <label for="message">Message:</label>
  <textarea name="message" id="message"></textarea>

  <button type="submit">Send</button>
</form>
```

- `form` groups form controls.
- `label` identifies a field.
- `input` receives user input.
- `textarea` allows longer text.
- `button` creates an interactive button.
- `required` makes a field mandatory during browser validation.

The form in this project is structural. Sending and processing data requires additional functionality, such as JavaScript and a back-end API.

## 📊 6. Tables

Tables organize structured information into rows and columns.

```html
<table>
  <thead>
    <tr>
      <th scope="col">Technology</th>
      <th scope="col">Category</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Java</td>
      <td>Programming Language</td>
    </tr>
    <tr>
      <td>SQL</td>
      <td>Query Language</td>
    </tr>
  </tbody>
</table>
```

- `table` creates the table.
- `thead` groups the header.
- `tbody` groups the data.
- `tr` creates a row.
- `th` defines a header cell.
- `td` defines a regular data cell.

</details>

---

<details>
<summary><h2>🇧🇷 Português</h2></summary>

## 📌 Sobre o projeto

Este repositório documenta a primeira etapa dos meus estudos de desenvolvimento Front-end, com foco em HTML5.

O objetivo foi compreender como páginas Web são estruturadas, como os elementos HTML organizam o conteúdo e como os elementos semânticos melhoram o significado e a acessibilidade dos documentos.

O projeto prático consiste em uma página pessoal de estudos que reúne os conceitos de HTML praticados durante esta etapa.

## 📚 O que você encontrará aqui

- **Estrutura HTML** — compreensão da estrutura básica de um documento HTML.
- **Títulos e parágrafos** — organização do conteúdo com níveis de títulos e parágrafos.
- **Atributos** — utilização de `id`, `class`, `href`, `src`, `alt` e outros atributos.
- **Listas** — organização de informações com listas não ordenadas e itens.
- **Links e navegação** — criação de links externos e navegação entre seções da página.
- **HTML semântico** — organização do conteúdo com `header`, `nav`, `main`, `section` e `footer`.
- **Imagens** — incorporação de imagens e compreensão do texto alternativo.
- **Formulários** — recebimento de informações com `form`, `label`, `input`, `textarea` e `button`.
- **Tabelas** — organização de informações estruturadas com `table`, `thead`, `tbody`, `tr`, `th` e `td`.

## 🧱 1. Estrutura do documento HTML

Um documento HTML segue uma estrutura básica:

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Minha Primeira Página</title>
  </head>
  <body>
    <h1>Olá, mundo!</h1>
    <p>Minha primeira página HTML.</p>
  </body>
</html>
```

- `<!doctype html>` declara o tipo do documento.
- `<html>` é o elemento raiz.
- `<head>` contém os metadados do documento.
- `<body>` contém o conteúdo visível da página.

## 🧭 2. HTML semântico

Os elementos semânticos descrevem a finalidade de cada parte da página.

```html
<header>
  <h1>Minha Primeira Página</h1>
  <nav>
    <a href="#conteudo">Conteúdo</a>
  </nav>
</header>

<main>
  <section id="conteudo">
    <h2>Aprendendo HTML</h2>
    <p>Estudando desenvolvimento Front-end.</p>
  </section>
</main>

<footer>
  <p>Feito com consistência.</p>
</footer>
```

- `header` define uma área de cabeçalho.
- `nav` identifica uma área de navegação.
- `main` contém o conteúdo principal.
- `section` agrupa conteúdos relacionados.
- `footer` define uma área de rodapé.

## 🖼️ 3. Imagens e listas

As imagens podem ser incorporadas utilizando o elemento `img`.

```html
<ul>
  <li>
    <img src="imagens/java.png" alt="" width="24" height="24" />
    Java
  </li>
</ul>
```

- `src` define a localização da imagem.
- `alt` fornece um texto alternativo.
- `width` e `height` definem as dimensões da imagem.
- `ul` cria uma lista não ordenada.
- `li` representa um item da lista.

## 🔗 4. Links e navegação

O HTML permite criar links externos e navegação dentro da própria página.

```html
<a href="https://www.w3schools.com"
   target="_blank"
   rel="noopener noreferrer">
  W3Schools
</a>

<a href="#formulario">Formulário</a>
```

O atributo `href` define o destino do link.

Um link interno pode apontar para um elemento através do seu `id`.

## 📝 5. Formulários

Os formulários fornecem uma estrutura para receber informações dos usuários.

```html
<form>
  <label for="nome">Nome:</label>
  <input type="text" name="nome" id="nome" required />

  <label for="email">E-mail:</label>
  <input type="email" name="email" id="email" required />

  <label for="mensagem">Mensagem:</label>
  <textarea name="mensagem" id="mensagem"></textarea>

  <button type="submit">Enviar</button>
</form>
```

- `form` agrupa os campos do formulário.
- `label` identifica um campo.
- `input` recebe informações.
- `textarea` permite inserir textos maiores.
- `button` cria um botão interativo.
- `required` torna o preenchimento obrigatório durante a validação do navegador.

O formulário deste projeto é estrutural. O envio e processamento de dados exigem funcionalidades adicionais, como JavaScript e uma API no back-end.

## 📊 6. Tabelas

As tabelas organizam informações estruturadas em linhas e colunas.

```html
<table>
  <thead>
    <tr>
      <th scope="col">Tecnologia</th>
      <th scope="col">Categoria</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Java</td>
      <td>Linguagem de programação</td>
    </tr>
    <tr>
      <td>SQL</td>
      <td>Linguagem de consulta</td>
    </tr>
  </tbody>
</table>
```

- `table` cria a tabela.
- `thead` agrupa o cabeçalho.
- `tbody` agrupa os dados.
- `tr` cria uma linha.
- `th` define uma célula de cabeçalho.
- `td` define uma célula de dados.

</details>

---

## 🗺️ Roadmap

### HTML Fundamentals / Fundamentos de HTML

- [x] Understand the HTML document structure / Compreender a estrutura do documento HTML
- [x] Use headings and paragraphs / Utilizar títulos e parágrafos
- [x] Work with HTML attributes / Trabalhar com atributos HTML
- [x] Create lists and links / Criar listas e links
- [x] Implement semantic HTML / Implementar HTML semântico
- [x] Add images and alternative text / Adicionar imagens e textos alternativos
- [x] Build forms and form controls / Construir formulários e campos
- [x] Create structured tables / Criar tabelas estruturadas
- [x] Build a practical HTML page / Construir uma página prática com HTML

🏁 **HTML stage: Completed.** The planned HTML fundamentals have been studied and practiced.

🏁 **Etapa de HTML: Concluída.** Os fundamentos de HTML planejados foram estudados e praticados.

### Next stages / Próximas etapas

- [ ] CSS — Styling and visual presentation / Estilização e apresentação visual
- [ ] JavaScript — Programming and interactivity / Programação e interatividade
- [ ] DOM and browser events / DOM e eventos do navegador
- [ ] HTTP and API integration / Integração com HTTP e APIs

---

## 📂 Project Structure

```text
fundamentos-front-end/
├── README.md
├── index.html
└── imagens/
    ├── 226777.png
    ├── Postgresql_elephant.svg.webp
    └── 0bedd1a3-09b4-4bb0-b918-9e25e474e26f.png
```

### Project files / Arquivos do projeto

1. `README.md` — project documentation / documentação do projeto.
2. `index.html` — main HTML page / página principal em HTML.
3. `imagens/` — images used in the page / imagens utilizadas na página.

---

<div align="center">

## 🧠 Philosophy

> Structure first. Meaning matters. Build with purpose.

> Primeiro a estrutura. O significado importa. Construa com propósito.

Made with ☕, curiosity, and consistency.

Feito com ☕, curiosidade e consistência.

</div>
