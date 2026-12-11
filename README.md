[readme_api_de_tickets_de_suporte.md](https://github.com/user-attachments/files/36235515/readme_api_de_tickets_de_suporte.md)
# 🎫 API de Gerenciamento de Tickets de Suporte Técnico

Uma API RESTful desenvolvida do zero com **Node.js** para gerenciar chamados de suporte técnico. O sistema permite criar, listar, filtrar, atualizar, encerrar e excluir tickets, garantindo a integridade dos dados ao manter o solicitante original fixo e gerar identificadores únicos automaticamente.

---

## 📋 Funcionalidades

- **Criação de Tickets:** Registro de novos chamados contendo equipamento, descrição do problema e nome do usuário.
- **Geração Automática de IDs:** Cada ticket recebe um identificador único (UUID) gerado automaticamente no momento da criação.
- **Listagem e Filtragem:** Consulta de todos os tickets cadastrados, com suporte a filtros (como status: `open` ou `closed`).
- **Atualização Controlada:** Permite editar apenas o **equipamento** e a **descrição** do ticket, mantendo o **nome do usuário** inalterado para fins de auditoria e histórico.
- **Encerramento de Chamados:** Rota dedicada para alterar o status do ticket para fechado (`closed`), registrando a solução ou conclusão.
- **Exclusão de Tickets:** Remoção definitiva de chamados do sistema.

---

## 🚀 Tecnologias Utilizadas

- **[Node.js](https://nodejs.org/)** — Ambiente de execução JavaScript no servidor.
- **Módulos Nativos (`node:http`, `node:crypto`, `node:fs`)** *(ou framework de sua preferência, como Express/Fastify)* — Para roteamento, geração de UUIDs e persistência de dados.
- **JSON** — Formato padrão para troca de dados nas requisições e respostas.

---

## 📦 Estrutura de Dados do Ticket

Cada ticket armazenado na aplicação segue a seguinte estrutura:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "equipment": "Notebook Dell Latitude 5420",
  "description": "Tela piscando intermitentemente ao conectar o carregador.",
  "user_name": "Mariana Silva",
  "status": "open",
  "created_at": "2026-12-11T14:00:00.000Z",
  "updated_at": "2026-12-11T14:00:00.000Z"
}
```

---

## 🛣️ Rotas da API

### 1. Criar um novo ticket
* **Método:** `POST`
* **Rota:** `/tickets`
* **Corpo da Requisição (JSON):**
```json
{
  "equipment": "Monitor LG 24'",
  "description": "Não liga após queda de energia.",
  "user_name": "Carlos Eduardo"
}
```
* **Resposta:** `201 Created` (Retorna o ticket criado com ID e status `open`).

---

### 2. Listar e filtrar tickets
* **Método:** `GET`
* **Rota:** `/tickets`
* **Query Params (Opcionais):**
  * `?status=open` — Lista apenas tickets em aberto.
  * `?status=closed` — Lista apenas tickets encerrados.
* **Resposta:** `200 OK` (Retorna um array de tickets).

---

### 3. Atualizar um ticket
* **Método:** `PUT`
* **Rota:** `/tickets/:id`
* **Regra de Negócio:** Apenas os campos `equipment` e `description` podem ser alterados. O campo `user_name` permanece fixo.
* **Corpo da Requisição (JSON):**
```json
{
  "equipment": "Monitor LG 24' Ultrawide",
  "description": "Cabo de força substituído, mas o problema na fonte persiste."
}
```
* **Resposta:** `200 OK` (Retorna o ticket atualizado).

---

### 4. Fechar um ticket
* **Método:** `PATCH`
* **Rota:** `/tickets/:id/close`
* **Corpo da Requisição (Opcional):**
```json
{
  "solution": "Fonte externa substituída e equipamento testado."
}
```
* **Resposta:** `200 OK` (Atualiza o status do ticket para `closed`).

---

### 5. Excluir um ticket
* **Método:** `DELETE`
* **Rota:** `/tickets/:id`
* **Resposta:** `204 No Content` (Remove o ticket da base de dados).

---

## ⚙️ Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd nome-do-repositorio
   ```

3. **Instale as dependências (caso utilize pacotes externos):**
   ```bash
   npm install
   ```

4. **Inicie o servidor:**
   ```bash
   npm run dev
   # ou
   node src/server.js
   ```

5. **Teste a API:**
   O servidor estará rodando em `http://localhost:3333` (ou na porta configurada). Utilize ferramentas como **Insomnia**, **Postman** ou **cURL** para testar as rotas.

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para utilizá-lo e modificá-lo para fins de estudo e desenvolvimento.
