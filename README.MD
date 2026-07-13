<div align="center">

# 🏎️ Formula 1 API - Fastify

Uma API REST mínima desenvolvida com **Node.js**, **TypeScript**, **Fastify** e **@fastify/cors**, criada durante o curso da **Digital Innovation One (DIO)** ministrado por **Felipe Aguiar**.

O objetivo deste projeto é apresentar os conceitos fundamentais para construção de APIs REST utilizando o framework **Fastify**, implementando endpoints simples para consulta de equipes e pilotos da Fórmula 1.

</div>

---

# 📚 Sobre o projeto

Esta aplicação disponibiliza uma pequena API REST contendo informações de equipes e pilotos da Fórmula 1.

O projeto foi desenvolvido com foco em aprendizado, demonstrando:

- Configuração do Fastify
- Registro de plugins
- Configuração do CORS
- Criação de rotas GET
- Retorno de objetos JSON
- Uso de parâmetros na URL
- Tratamento de erros HTTP
- Utilização do TypeScript para tipagem das requisições

---

# 🚀 Tecnologias utilizadas

- Node.js
- TypeScript
- Fastify
- @fastify/cors

---

# 📦 Dependências

| Pacote        | Descrição                                      |
| ------------- | ---------------------------------------------- |
| fastify       | Framework web para Node.js de alta performance |
| @fastify/cors | Plugin para configuração do CORS               |
| typescript    | Superset do JavaScript                         |
| tsx           | Execução direta de arquivos TypeScript         |
| @types/node   | Tipagens do Node.js                            |

---

# 📂 Estrutura do projeto

```
src
│
├── server.ts
│
package.json
tsconfig.json
```

---

# ⚙️ Configuração do servidor

A API é iniciada utilizando o Fastify com o logger habilitado.

```ts
const server = fastify({
  logger: true,
});
```

O servidor fica disponível na porta:

```
http://localhost:3333
```

---

# 🌍 Configuração do CORS

A API permite chamadas de qualquer origem.

```ts
server.register(cors, {
  origin: "*",
});
```

---

# 📊 Dados disponíveis

A aplicação trabalha atualmente com duas coleções em memória:

- Equipes da Fórmula 1
- Pilotos

Não existe integração com banco de dados.

---

# 🔗 Endpoints

## Listar equipes

### GET

```
/teams
```

### Exemplo de resposta

```json
{
  "teams": [
    {
      "id": 1,
      "name": "McLaren",
      "base": "Woking, United Kingdom"
    }
  ]
}
```

---

## Listar pilotos

### GET

```
/drivers
```

### Exemplo

```json
{
  "drivers": [
    {
      "id": 1,
      "name": "Max Verstappen",
      "team": "Red Bull Racing"
    }
  ]
}
```

---

## Buscar piloto pelo ID

### GET

```
/drivers/:id
```

Exemplo:

```
GET /drivers/1
```

### Resposta de sucesso

```json
{
  "driver": {
    "id": 1,
    "name": "Max Verstappen",
    "team": "Red Bull Racing"
  }
}
```

### Resposta quando não encontrado

Código HTTP

```
404
```

Resposta

```json
{
  "message": "Driver not found"
}
```

---

# 📌 Códigos HTTP utilizados

| Código | Descrição                        |
| ------ | -------------------------------- |
| 200    | Requisição realizada com sucesso |
| 404    | Piloto não encontrado            |

---

# ▶️ Como executar o projeto

Clone o repositório

```bash
git clone <url-do-repositorio>
```

Entre na pasta

```bash
cd nome-do-projeto
```

Instale as dependências

```bash
npm install
```

Execute a aplicação

```bash
npm run dev
```

A API ficará disponível em

```
http://localhost:3333
```

---

# 🧪 Testando a API

Você pode utilizar ferramentas como:

- Postman
- Insomnia
- Thunder Client
- curl

Exemplo utilizando curl

```bash
curl http://localhost:3333/teams
```

```bash
curl http://localhost:3333/drivers
```

```bash
curl http://localhost:3333/drivers/1
```

---

# 📖 Conceitos abordados

Durante o desenvolvimento deste projeto foram utilizados os seguintes conceitos:

- APIs REST
- Rotas HTTP
- Métodos GET
- Parâmetros de rota
- Respostas JSON
- Status HTTP
- Plugins do Fastify
- CORS
- TypeScript
- Tipagem de parâmetros
- Organização de aplicações Node.js

---

# 🎓 Créditos

Projeto desenvolvido durante o curso da **Digital Innovation One (DIO)**.

Instrutor:

**Felipe Aguiar**

GitHub:
https://github.com/felipeAguiarCode

LinkedIn:
https://www.linkedin.com/in/felipe-aguiar-exe/

---

# 📄 Licença

Este projeto possui finalidade educacional e foi desenvolvido para fins de estudo durante o curso da DIO.
