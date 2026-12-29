# Carteiro: design

**Data:** 29/12/2026. O Igor aprovou a ideia, a stack e as etapas. Os detalhes abaixo ele revisa antes da tarefa 1.

## Por que existe
No TicketTracker, quando um atendente responde um chamado, o solicitante só descobre se entrar no sistema. O carteiro resolve isso para ele e para outros sistemas, como o Vigia, sem que cada um precise saber enviar e-mail.

É também um projeto de estudo. Cada tecnologia entra quando resolve um problema que já apareceu.

## Objetivos
- Entregar avisos por e-mail, sem duplicar e sem perder o registro do que falhou.
- Ensinar Go, SQL, filas, GraphQL e observabilidade, com código que o Igor saiba explicar.
- Rodar inteiro de graça, no Docker.

## Fora do escopo
- Serviços pagos. A AWS saiu por isso.
- Tela própria, cadastro de usuários e envio em massa.
- Mudar o TicketTracker na etapa 1.
- ORM: ele esconde o SQL, que é parte do que se quer aprender.

## Etapas
Cada etapa termina com algo que funciona e tem design e plano próprios.

| Etapa | O que entrega | Bibliotecas |
|---|---|---|
| 1. Base | Receber, gravar, entregar e consultar avisos | `net/http`, `slog`, `pgx`, `goose`, `go-mail` |
| 2. Fila | Entregas simultâneas e novas tentativas | `amqp091-go` (RabbitMQ), `errgroup` |
| 3. Painel | Histórico e falhas em GraphQL | `gqlgen`, `sqlc` |
| 4. Observabilidade | Métricas e rastreio de cada aviso | Prometheus, Grafana, OpenTelemetry |

Em todas: pacote `testing`, `testcontainers-go`, `golangci-lint` e `lefthook`.

## Etapa 1

### Receber: `POST /avisos`
Cabeçalhos: `Authorization: Bearer <chave>` e `Idempotency-Key` (obrigatório).

```json
{
  "tipo": "chamado.respondido",
  "destinatario": { "nome": "Ana", "email": "ana@exemplo.com" },
  "dados": {
    "chamado_id": 14,
    "titulo": "Sistema de ponto fora do ar",
    "link": "https://exemplo.com/chamados/14"
  }
}
```

| Campo | Regra |
|---|---|
| `Idempotency-Key` | De 1 a 100 caracteres ASCII visíveis |
| `tipo` | `chamado.respondido` ou `chamado.resolvido` |
| `destinatario.nome` | De 1 a 100 caracteres, não só espaços |
| `destinatario.email` | Só o endereço, até 254 caracteres |
| `dados.chamado_id` | Inteiro maior que zero |
| `dados.titulo` | De 1 a 200 caracteres, não só espaços |
| `dados.link` | Endereço completo, `http` ou `https`, até 2000 caracteres |

O cliente vem da chave de API, nunca do corpo.

| Situação | Resposta |
|---|---|
| Aviso novo, entregue ou não | 201, com o aviso |
| Mesma chave e mesmo conteúdo | 200, com o aviso já gravado, sem novo e-mail |
| Mesma chave e conteúdo diferente | 409 |
| Campo inválido, tipo desconhecido, JSON malformado ou campo a mais | 400 |
| Sem chave de API, ou chave errada | 401 |
| Corpo acima de 64 KiB | 413 |

Uma falha na entrega ainda responde 201: o aviso foi aceito, e a situação dele diz `falhou`.

### Consultar
| Rota | O que mostra |
|---|---|
| `GET /avisos/{id}` | O aviso e suas tentativas; 404 se não existir ou for de outro cliente |
| `GET /avisos?situacao=falhou&limite=50` | Os mais novos primeiro, com o último erro; `limite` de 1 a 100, padrão 50 |
| `GET /avisos/resumo?dias=7` | Quantos avisos por tipo e situação; `dias` de 1 a 90, padrão 7 |
| `GET /saude` | 200, ou 503 se o banco não responder; não pede chave |

### Regras
1. A situação é `pendente`, `entregue` ou `falhou`.
2. A chave de idempotência vale por cliente: dois clientes podem usar a mesma.
3. Um cliente só vê os próprios avisos.
4. Nome e título não aceitam quebra de linha nem outro caractere de controle, para ninguém injetar cabeçalhos no e-mail.
5. O e-mail é texto puro.
6. Cada entrega tem 10 segundos. O erro é gravado como um código: `tempo_esgotado`, `servidor_indisponivel` ou `recusado`. A mensagem original não é gravada, porque pode conter o e-mail da pessoa.
7. O log nunca mostra nome, e-mail, título ou chave.

### Dados
- **`avisos`**: `id`, `cliente`, `chave_idempotencia`, `tipo`, `destinatario_nome`, `destinatario_email`, `dados` (`jsonb`), `situacao`, `criado_em`. Única por `cliente` e `chave_idempotencia`.
- **`tentativas`**: `id`, `aviso_id`, `numero`, `resultado`, `erro`, `criada_em`. Única por `aviso_id` e `numero`. `erro` só existe quando o resultado é `falhou`.

### Organização
| Pasta | Responsabilidade |
|---|---|
| `cmd/carteiro` | Lê a configuração, monta as peças e abre a porta |
| `internal/aviso` | Regras: tipos, validação, texto do e-mail e a ordem dos passos |
| `internal/banco` | SQL com `pgx` |
| `internal/correio` | Envio por SMTP |
| `internal/api` | HTTP: rotas, chave de API, erros e log |
| `internal/config` | Variáveis de ambiente |
| `migracoes` | Arquivos SQL do `goose` |

`internal/aviso` não importa `net/http`, `pgx` nem `go-mail`; o `golangci-lint` confere. É a inversão de dependência do SOLID, e o motivo é de hoje: testar as regras sem banco nem servidor de e-mail e, na etapa 2, trocar quem chama a entrega.

### Limites conhecidos
- **Sem nova tentativa.** Se o servidor de e-mail cair, o aviso fica em `falhou`.
- **Quem manda o aviso espera o e-mail.** Um servidor lento atrasa a resposta.
- **Se o processo cair no meio da entrega**, o aviso fica em `pendente`.

São os três problemas que a fila da etapa 2 resolve. Sentir isso antes é de propósito.

## Caminhos considerados
| Decisão | Escolha | Por que não o outro |
|---|---|---|
| Onde estudar | Projeto novo | O TicketTracker está completo, e fila e GraphQL ficariam forçados ali. O Vigia já é a apresentação de Go |
| Como entregar na etapa 1 | Dentro da requisição | Começar pelo RabbitMQ esconderia o problema que ele resolve |
| Roteador | `net/http` | O Gin é o mais usado, mas é feito sobre o `net/http`. Ele entra como treino no fim da etapa |
| Acesso ao banco | `pgx`, com SQL à mão | O `sqlc` gera esse código, e entra na etapa 3, quando já se sabe o que ele faz |
| No lugar da AWS | Observabilidade | O RabbitMQ já ensina filas (SQS), e Lambda e S3 não têm uso real aqui. Se surgir anexo, o Garage é gratuito e fala a API do S3 |

## Ambiente
- Go 1.27, PostgreSQL 18 e Mailpit, uma caixa de entrada falsa: nenhum e-mail sai de verdade.
- O notebook não tem Go nem Docker, então o desenvolvimento é no Codespaces, dentro da cota gratuita mensal. Desligue o codespace ao terminar.
