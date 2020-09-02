Nossa aplicação gira em torno de duas entidades: aulas (classes) e conexões (connections). Para cada entidade, vamos fazer rotas para buscar (get) ou criar (post) alguma informação no banco de dados.

- Conexões

  - Rota para listar o total de conexões realizadas
  - Rota para criar uma nova conexão

- Aulas

  - Rota para criar uma aula
  - Rota para listar aulas (Filtrar por matéria, dia da semana e horário)

Na pasta 'src' vamos criar uma pasta 'controllers' e dois arquivos 'ClassesController.ts' e 'ConnectionController.ts'

## Controller de Aulas

No arquivo 'ClassesController.ts', nas primeiras linhas vamos importar o express, o banco de dados e nossa função criada 'convertHourToMinutes()'.

```ts
import { Request, Response } from "express";
import db from "../database/connection";
import convertHourToMinutes from "../utils/convertHourToMinutes";

// Interface que define o formato do ScheduleItem
interface scheduleItem {
  week_day: number;
  from: string;
  to: string;
}

// Cria a class ConnectionsController para englobar as querys
export default class ConnectionsController {
  // -------- Função que que lista as aulas filtradas --------
  async index(request: Request, response: Response) {
    const filters = request.query;

    const subject = filters.subject as string;
    const week_day = filters.week_day as string;
    const time = filters.time as string;

    // Nossa listagem só poderá ser feita caso tenha pelo menos um dos filtros.
    // Para isso vamos fazer um if para caso não existir esses filtros, retornamos um erro.
    if (!filters.week_day || !filters.subject || !filters.time) {
      return response.status(400).json({
        error: "Missing filters to search classes",
      });
    }

    // Converte o horário enviado em minutos usando nossa função convertHourToMinutes()
    const timeInMinutes = convertHourToMinutes(time);

    // Agora vamos para a query de busca na tabela 'classes'.
    // Com umas funções do knex conseguimos fazer algumas comparações para buscar aquilo que foi filtrado.
    const classes = await db("classes")
      .whereExists(function Exists() {
        this.select("class_schedule.*") // seleciona todos os campos da tabela 'class_schedule'
          .from("class_schedule")
          .whereRaw("`class_schedule`.`class_id` = `classes`.`id`")
          .whereRaw("`class_schedule`.`week_day` = ??", [Number(week_day)])
          .whereRaw("`class_schedule`.`from` <= ??", [timeInMinutes])
          .whereRaw("`class_schedule`.`to` > ??", [timeInMinutes]);
      })
      .where("classes.subject", "=", subject)
      .join("users", "classes.user_id", "=", "users.id")
      .select(["classes.*", "users.*"]);

    return response.json(classes);
  }

  // -------- Função que que cria uma aula --------
  // Pega todas as informações do corpo da requisição e inserir cada uma em sua própria tabela.
  async create(request: Request, response: Response) {
    const { name, avatar, whatsapp, bio, subject, cost, schedule } = request.body;

    // Com a função 'transaction()' as inserções serão feitas de uma só vez.
    // A inserção só é feita caso não dê erro em nenhuma delas.
    const trx = await db.transaction();

    // Agora vamos usar o 'try' para fazer a tentativa de inserção no banco de dados.
    // Colocamos as querys, que armazena os dados em suas respectivas tabelas.
    try {
      // Prepara a query de inserção na tabela 'users'
      const insertedUsersIds = await trx("users").insert({
        name,
        avatar,
        whatsapp,
        bio,
      });

      const user_id = insertedUsersIds[0];

      // Prepara a query de inserção na tabela 'classes'
      const insertedClassesIds = await trx("classes").insert({
        subject,
        cost,
        user_id,
      });

      const class_id = insertedClassesIds;

      // A preparação da inserção do schedule vai ser um pouco diferente.
      // Como o schedule é um array de vários dados, antes de inserir precisamos fazer configurações.
      // Com a função map() vamos percorrer cada item do array e transformá-los em um objeto.
      const classSchedule = schedule.map((scheduleItem: scheduleItem) => {
        return {
          class_id,
          week_day: scheduleItem.week_day,
          from: convertHourToMinutes(scheduleItem.from), // utilizando a função criada
          to: convertHourToMinutes(scheduleItem.to), // utilizando a função criada
        };
      });

      // Agora sim podemos inserir o objeto 'classSchedule' na tabela 'class_schedule'
      await trx("class_schedule").insert(classSchedule);

      // Com todas as querys preparadas, o commit() faz as inserções nas tabelas.
      await trx.commit();

      // Se as inserções derem certo, retorna sucesso
      return response.status(201).json({
        success: "User create with success",
      });

      // Aqui fechamos o 'try' e chamamos o chatch que vai expor se deu erro.
    } catch (e) {
      // desfaz qualquer alteração no banco
      await trx.rollback();

      // retorna a mensagem de erro
      return response.status(400).json({
        error: "Unexpected error while creating new class",
      });
    }
  }
}
```

## Controller de Conexões

Vamos criar o arquivo 'ConnectionsController.ts'. Nas primeiras linhas vamos importar o express e o banco de dados. Depois vamos escrever duas funções, uma pra listar e outra para criar.

```ts
import { Request, Response } from "express";
import db from "../database/connection";

export default class ConnectionsController {
  // -------- Função que lista o total de conexões feitas --------
  async index(request: Request, response: Response) {
    const totalConnections = await db("connections").count("* as total");

    const { total } = totalConnections[0];

    return response.json({ total });
  }

  // -------- Função que cria uma conexão --------
  async create(request: Request, response: Response) {
    const { user_id } = request.body;

    await db("connections").insert({
      user_id,
    });

    return response.status(201).send("Sucesso");
  }
}
```