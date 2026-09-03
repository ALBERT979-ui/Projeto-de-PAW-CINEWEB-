#  CINEWEB

Uma aplicação web desenvolvida em Python e Flask para explorar um catálogo de filmes, visualizar informações sobre diferentes títulos e salvar filmes em uma lista personalizada.

O projeto foi desenvolvido como atividade da disciplina de Programação de Aplicações Web (PAW), com foco na prática de desenvolvimento web utilizando Flask, HTML, CSS e manipulação de dados em JSON.

---

##  Sobre o projeto

O CINEWEB é uma plataforma de filmes que permite ao usuário navegar por um catálogo com diversos títulos, visualizar informações como nome, ano, categoria, avaliação e sinopse, além de salvar filmes para consultar posteriormente.

A aplicação possui uma interface com tema escuro e utiliza um layout baseado em cards para apresentar os filmes.

---

##  Funcionalidades

*  Página inicial com apresentação da aplicação
*  Catálogo de filmes
*  Visualização das informações dos filmes
*  Avaliação dos filmes
*  Categorias de filmes
*  Sinopse dos títulos
*  Salvar filmes em uma lista pessoal
*  Visualizar filmes salvos
*  Remover filmes da lista de salvos
*  Avisos quando um filme já está salvo
*  Layout responsivo para diferentes tamanhos de tela

---

##  Tecnologias utilizadas

### Backend

* **Python**
* **Flask**

### Frontend

* **HTML5**
* **CSS3**
* **Google Fonts**

### Armazenamento

* **JSON**

---

##  Estrutura do projeto

```text
Projeto-de-PAW-CINEWEB-/
│
├── database/
│   ├── dados.json
│   └── templates/
│       ├── home.html
│       ├── filmes.html
│       └── guardados.html
│
├── static/
│   ├── img/
│   └── style.css
│
└── app.py
```

### Principais arquivos

**`app.py`**
Contém a aplicação Flask, as rotas, o catálogo de filmes e a lógica responsável por salvar e remover filmes.

**`database/dados.json`**
Arquivo utilizado para armazenar os filmes salvos pelo usuário.

**`database/templates/`**
Contém os templates HTML utilizados pelas páginas da aplicação.

**`static/style.css`**
Arquivo responsável pela estilização e identidade visual do CINEWEB.

---

##  Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/ALBERT979-ui/Projeto-de-PAW-CINEWEB-.git
```

### 2. Entre na pasta do projeto

```bash
cd Projeto-de-PAW-CINEWEB-
```

### 3. Instale o Flask

Caso ainda não tenha o Flask instalado:

```bash
pip install flask
```

### 4. Execute a aplicação

```bash
python app.py
```

### 5. Acesse no navegador

Depois de iniciar o servidor, acesse:

```text
http://127.0.0.1:5000
```

---

##  Páginas da aplicação

###  Home

Página inicial do CINEWEB, responsável pela apresentação da plataforma.

###  Filmes

Exibe o catálogo de filmes disponíveis, apresentando informações como título, ano, categoria, avaliação e sinopse.

###  Guardados

Página onde ficam armazenados os filmes que o usuário decidiu guardar.

---

##  Funcionamento

O catálogo de filmes é definido na aplicação Flask. Quando o usuário salva um filme, os dados são registrados no arquivo `database/dados.json`.

A aplicação verifica se o filme já está salvo antes de adicioná-lo novamente. Também é possível remover filmes da lista posteriormente.

---

##  Interface

O CINEWEB utiliza uma interface com tema escuro, destacando elementos importantes com tons de azul.

A estilização utiliza as fontes **Bebas Neue** para títulos e **Montserrat** para textos, criando uma identidade visual inspirada em plataformas de entretenimento.

---

##  Objetivo acadêmico

O projeto foi desenvolvido com o objetivo de colocar em prática conceitos de desenvolvimento de aplicações web, trabalhando com:

* Desenvolvimento de aplicações utilizando Flask;
* Criação de rotas;
* Templates HTML;
* Estilização com CSS;
* Manipulação de dados;
* Persistência de informações em JSON;
* Organização de uma aplicação web;
* Interação entre frontend e backend.

---

##  Autor

ALBERT979-ui - (Gabriel Alves Trigueiro)

Projeto desenvolvido para a disciplina de Programação de Aplicações Web (PAW).

---

##  Licença

Este projeto foi desenvolvido para fins acadêmicos por um aluno do curso de Informática para Internet no Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte.
