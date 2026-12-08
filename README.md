# EstacionamentoAPI

API de estudo em C# com ASP.NET Core Minimal API.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Retorna "Hello World!" |
| POST | `/login` | Recebe `email` e `senha` e valida o acesso (dados fixos de teste) |

## Como rodar

    dotnet run

## Próximos passos

- Substituir o login fixo por autenticação com banco de dados
