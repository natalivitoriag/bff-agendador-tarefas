# Módulo BFF — Agendador de Tarefas

Microserviço orquestrador (*Backend for Frontend*) em Java e Spring Boot responsável por centralizar requisições do cliente para os microsserviços do **Projeto Agendador de Tarefas**, expor documentação OpenAPI/Swagger, tratar exceções globalmente e disparar a rotina agendada (*Cron*) de notificações.

## Responsabilidades
- Encaminhar requisições para o microsserviço de **Cadastro de Usuário** (`usuario`).
- Encaminhar requisições para o microsserviço de **Agendador de Tarefas** (`agendador`), incluindo atualização parcial (`PATCH`) e propagação do cabeçalho `Authorization: Bearer <token>`.
- Executar rotina periódica (`@EnableScheduling` / `@Scheduled`) para verificar tarefas pendentes na janela de 1 hora, acionar o envio de e-mail (**Notificação**) e atualizar o status da tarefa.

## Integração e Comunicação
- Cliente HTTP declarativo com **OpenFeign** e transporte **Apache HttpClient 5** (`feign-hc5` `13.20`) para suporte consistente a requisições `PATCH`.
- URLs e portas dos serviços configuradas via propriedades/variáveis de ambiente (sem credenciais ou segredos no código).

## Documentação (Swagger / OpenAPI)
- Endpoints agrupados por domínio (ex.: `usuário` e `agendador`), com parâmetros, schemas de DTOs e códigos de resposta (`200`, `400`, `401`, `404`, `500`).
- Disponível via Swagger UI e `/v3/api-docs` após iniciar a aplicação.

## Tratamento de Exceções
- `GlobalExceptionHandler` (`@RestControllerAdvice`) centralizando respostas de erro do BFF.
- Exceções específicas (como `UnauthorizedException`) e mapeamentos para `401`, `403` e tratamento *default*.

## Como Rodar Localmente
1. Configure as URLs dos microsserviços e variáveis de ambiente necessárias no arquivo de configuração da aplicação (sem versionar segredos).
2. Suba os serviços dependentes (`usuario`, `agendador` e `notificacao`).
3. Execute o BFF:

```bash
./gradlew bootRun
