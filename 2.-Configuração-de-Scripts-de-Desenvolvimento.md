## Configuração de Scripts de Desenvolvimento

No arquivo 'package.json', vamos configurar o script para rodar o servidor pelo TS-Node-Dev e também já vamos aproveitar para criar um script de criação de migrations pelo Knex.
O TS-Node-Dev vai compilar nossos arquivos .ts (mesma função do TSC) e também reiniciar o projeto quando o arquivo é modificado (mesma função de um Nodemom, por exemplo).

<img src="https://ik.imagekit.io/dxwebster/Screenshot_2_UJfmFC1Zf.png" />

- A partir de agora, para iniciar o servidor, basta executar `yarn dev:server`
- E quando formos criar nossas migrations, utilizaremos o comando `knex:migrate`

## Configurações do Knex

Na pasta src, criar uma pasta 'database' e um arquivo 'connection.ts'. Esse arquivo será responsável pela nossa conexão com o banco de dados. Vamos criar uma função que do Knex que procura na pasta 'database' um arquivo chamado 'database.sqlite' para fazer a conexão com o banco de dados.

```ts
import knex from "knex";
import path from "path";

const db = knex({
  client: "sqlite3",
  connection: {
    filename: path.resolve(__dirname, "database.sqlite"),
  },
  useNullAsDefault: true,
});

export default db;
```

Agora na pasta 'src' vamos criar um arquivo 'knexfile.ts' para configuração do knex com o caminho da nossa pasta migrations:

```ts
import path from "path";

module.exports = {
  client: "sqlite3",
  connection: {
    filename: path.resolve(__dirname, "src", "database", "database.sqlite"),
  },
  migrations: {
    directory: path.resolve(__dirname, "src", "database", "database.sqlite"),
  },
  useNullAsDefault: true,
};
```

## Configurações do Sqlite

Para visualizarmos nossas tabelas, usaremos a extensão 'SQLite' do VScode. Depois de instalar, basta clicar com o botão direito em cima do arquivo 'database.sqlite' e selecionar 'Open Database'. Vai abrir uma aba SQLITE EXPLORER no menu lateral do VSCode para visualizarmos as tabelas que vamos criar para a aplicação.

# Server

Na pasta 'src', vamos criar um arquivo 'server.ts'. O server será o arquivo principal da nossa aplicação. Já configuramos um script para rodar ele no terminal. Vamos começar importando o express, o cors e as rotas. Depois usaremos a função use() para indicar que usaremos formato json, o cors e as nossas rotas. Pelo método listen(), vamos adicionar a porta que nossa aplicação vai rodar, e uma mensagem para aparecer no terminal quando executarmos o servidor.

```ts
import express from "express";
import cors from "cors";
import routes from "./routes";

const app = express();
app.use(cors());
app.use(express.json());
app.use(routes);

app.listen("3333", () => {
  console.log("> Servidor rodando em http://localhost:3333");
});
```