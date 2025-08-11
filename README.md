# API de Gerenciamento de Atletas com FastAPI, Python e Docker

Este projeto foi desenvolvido como parte do desafio **"Desenvolvendo sua primeira API com FastAPI, Python e Docker"** da [DIO](https://www.dio.me). 
A aplicação consiste em uma API RESTful para gerenciamento de atletas, utilizando tecnologias modernas como FastAPI, SQLAlchemy, Docker e paginação com `fastapi-pagination`.

## 🚀 Tecnologias Utilizadas

- [FastAPI](https://fastapi.tiangolo.com/)

- [Python 3.11+](https://www.python.org/)

- [Docker](https://www.docker.com/)

- [SQLAlchemy](https://www.sqlalchemy.org/)

- [fastapi-pagination](https://github.com/uriyyo/fastapi-pagination)

- [Uvicorn](https://www.uvicorn.org/)

## 📦 Como Executar o Projeto

### Pré-requisitos

- Docker instalado na máquina
- Git para clonar o repositório

### Passos

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio

# Execute o container Docker
docker-compose up --build
```

A API estará disponível em: `http://localhost:8000`

## 📌 Funcionalidades Implementadas

- ✅ Cadastro de atletas com validação de CPF único

- ✅ Consulta de atletas com filtros por nome e CPF (query parameters)

- ✅ Customização da resposta dos endpoints

- ✅ Paginação com `limit` e `offset`

- ✅ Tratamento de exceções de integridade com mensagem personalizada:

  - `Já existe um atleta cadastrado com o cpf: x` (HTTP 303)

## 🔍 Exemplos de Endpoints

### Listar todos os atletas (com paginação)

```http
GET /atletas?limit=10&offset=0
```

### Buscar atleta por nome ou CPF

```http
GET /atletas?nome=João&cpf=12345678900
```

### Cadastro de novo atleta

```http
POST /atletas
Content-Type: application/json

{
  "nome": "Maria Silva",
  "cpf": "98765432100",
  "centro_treinamento": "CT Rio",
  "categoria": "Profissional"
}
```

## 🗂 Estrutura do Projeto

```
📁 app/
├── main.py
├── models.py
├── schemas.py
├── database.py
├── crud.py
├── routers/
│   └── atletas.py
└── utils/
    └── exceptions.py
```

## 📄 Links Úteis

- [Template no Figma](#) *(adicione aqui o link se houver)*

- [Repositório original do desafio](https://github.com/digitalinnovationone/workout_api)

## 👨‍💻 Autor

Desenvolvido por **Ubiratan** como parte do portfólio de projetos da DIO.  

Conecte-se comigo no [LinkedIn](https://www.linkedin.com) *(adicione seu link!)*
