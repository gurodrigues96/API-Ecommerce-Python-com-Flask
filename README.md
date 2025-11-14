# API-Ecommerce-Python-com-Flask 🐍

Olá! Eu sou **[Gustavo Rodrigues]** e este repositório contém o código-fonte de uma **API (Application Programming Interface)** desenvolvida para um sistema de E-commerce, utilizando **Python** e o microframework **Flask**.

---

## 💻 Sobre o Projeto

Este projeto tem como objetivo principal criar uma API RESTful robusta para gerenciar os principais recursos de um E-commerce, como produtos, usuários, pedidos e categorias.

É um estudo prático focado em:
* **Design de API RESTful:** Implementação correta dos métodos HTTP (GET, POST, PUT, DELETE).
* **Estrutura de Aplicação:** Organização de rotas, modelos e serviços dentro do Flask.
* **Integração com Banco de Dados:** (Ex: SQLite, PostgreSQL, ou MongoDB) utilizando um ORM como SQLAlchemy.

### 📌 Funcionalidades Principais (Endpoints)

| Recurso | Método HTTP | Rota de Exemplo | Descrição |
| :--- | :--- | :--- | :--- |
| **Produtos** | `GET` | `/api/produtos` | Lista todos os produtos. |
| **Produtos** | `POST` | `/api/produtos` | Cria um novo produto. |
| **Usuários** | `POST` | `/api/usuarios` | Registra um novo usuário. |
| **Pedidos** | `GET` | `/api/pedidos/<id>` | Busca um pedido específico. |

---

## 🛠️ Tecnologias e Dependências

* **Linguagem:** Python 3.x
* **Framework Web:** Flask
* **Banco de Dados:** [Selecione o DB, ex: SQLite3]
* **ORM (Se aplicável):** Flask-SQLAlchemy
* **Serialização:** Marshmallow ou Pydantic (Para validação e formatação de dados)

---

## 🚀 Como Executar o Projeto

Siga os passos abaixo para configurar e rodar a API em seu ambiente local.

### 1. Pré-requisitos

Certifique-se de ter o **Python 3.x** e o **pip** instalados.

### 2. Clonar o Repositório

```bash
git clone [https://github.com/seu-usuario/API-Ecommerce-Python-com-Flask.git](https://github.com/seu-usuario/API-Ecommerce-Python-com-Flask.git)
cd API-Ecommerce-Python-com-Flask
````

### 3\. Criar e Ativar o Ambiente Virtual

É uma boa prática isolar as dependências do projeto.

```bash
# Cria o ambiente virtual
python3 -m venv venv

# Ativa o ambiente virtual (Linux/macOS)
source venv/bin/activate

# Ativa o ambiente virtual (Windows)
venv\Scripts\activate
```

### 4\. Instalar as Dependências

```bash
pip install -r requirements.txt
```

*(Certifique-se de ter um arquivo `requirements.txt` com Flask, SQLAlchemy, etc.)*

### 5\. Rodar a Aplicação

```bash
python run.py
# Ou
flask run
```

A API estará rodando em `http://127.0.0.1:5000/`.

-----

## 📚 Documentação (Exemplos de Uso)

Você pode testar os endpoints usando ferramentas como Postman, Insomnia ou cURL.

**Exemplo: Criar Produto (POST)**

  * **URL:** `http://127.0.0.1:5000/api/produtos`
  * **Método:** `POST`
  * **Body (JSON):**

<!-- end list -->

```json
{
    "nome": "Smartphone X",
    "preco": 999.99,
    "estoque": 50,
    "categoria_id": 1
}
```

-----

## 🤝 Contribuição

Contribuições são bem-vindas, principalmente para aprimoramento da segurança, testes unitários ou otimização de consultas ao banco de dados.

1.  Faça o *fork* do projeto.
2.  Crie uma *branch* para sua funcionalidade (`git checkout -b feature/MinhaFuncionalidade`).
3.  Faça o *commit* das suas alterações (`git commit -m 'Adiciona MinhaFuncionalidade'`).
4.  Faça o *push* para a *branch* (`git push origin feature/MinhaFuncionalidade`).
5.  Abra um *Pull Request*.

-----

## 📧 Contato

  * **GitHub:** [https://github.com/gurodrigues96/]
  * **LinkedIn:** [https://www.linkedin.com/in/gustavo-rodrigues-978477237/]
