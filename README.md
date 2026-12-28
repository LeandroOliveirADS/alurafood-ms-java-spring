# Alura Food | Revisão de microsserviços

Notas do curso [Microsserviços na prática com Java e Spring](https://cursos.alura.com.br/classpage/microsservicos-implementando-java-spring), da Alura.

## Como os serviços se comunicam

O cliente acessa as duas APIs pelo **Gateway** em `http://localhost:8082`. Para confirmar uma compra, envie `PATCH /pagamentos-ms/pagamentos/{id}/confirmar` com o **ID do pagamento**. Pagamentos usa o `pedidoId` salvo para avisar Pedidos, que marca o pedido como `PAGO`.

```text
Cliente → Gateway :8082 ─┬─ /pedidos-ms/**    → pedidos-ms    → alurafood-pedidos
                         └─ /pagamentos-ms/** → pagamentos-ms → alurafood-pagamento

pagamentos-ms → OpenFeign → pedidos-ms  (PUT /pedidos/{id}/pago)
```

| Aplicação | Porta | Responsabilidade |
| --- | --- | --- |
| [Server](server/src/main/resources/application.properties) | 8081 | Mantém o catálogo de instâncias no Eureka. |
| [Gateway](gateway/src/main/resources/application.properties) | 8082 | Descobre as rotas pelo Eureka e remove o prefixo do serviço antes de encaminhar a requisição. |
| [Pedidos](pedidos/src/main/resources/application.properties) | Dinâmica | Gerencia pedidos, itens e status da entrega. |
| [Pagamentos](pagamentos/src/main/resources/application.properties) | Dinâmica | Registra pagamentos e comunica a confirmação a Pedidos. |

Com `server.port=0`, cada instância das APIs recebe uma porta livre. O Gateway e o cliente OpenFeign usam os nomes registrados no Eureka para localizar as instâncias. A chamada interna de Pagamentos para Pedidos vai diretamente ao serviço.

## Siga uma compra pelo código

### 1. O cliente faz um pedido

O [PedidoController](pedidos/src/main/java/br/com/alurafood/pedidos/controller/PedidoController.java) recebe o JSON em um DTO, o objeto que representa os dados da requisição. Em [PedidoService.criarPedido](pedidos/src/main/java/br/com/alurafood/pedidos/service/PedidoService.java), o ModelMapper converte o DTO em entidade JPA. O serviço define data e hora, atribui `REALIZADO`, associa os itens ao pedido e salva pelo repositório. A API devolve o DTO com o ID gerado e HTTP 201.

### 2. O cliente cadastra o pagamento

O [PagamentoController](pagamentos/src/main/java/br/com/alurafood/pagamentos/controller/PagamentoController.java) recebe o ID do pedido em `pedidoId`. O [PagamentoService](pagamentos/src/main/java/br/com/alurafood/pagamentos/service/PagamentoService.java) define `CRIADO` e salva o pagamento. Guarde os dois IDs. Eles podem ter o mesmo valor por coincidência.

Compare as migrations do Flyway para enxergar o limite entre os serviços.

| Onde | O que significa `pedido_id` |
| --- | --- |
| [item_do_pedido](pedidos/src/main/resources/db/migration/V2__cria_tabela_item_pedido.sql) | Chave estrangeira para a tabela de pedidos. O MySQL garante que o pedido existe. |
| [pagamentos](pagamentos/src/main/resources/db/migration/V1__criar_tabela_pagamentos.sql) | Número obrigatório, sem chave estrangeira para o outro banco. O cadastro também não consulta a API de pedidos para validar o ID. |

### 3. O pagamento é confirmado

O [PagamentoController](pagamentos/src/main/java/br/com/alurafood/pagamentos/controller/PagamentoController.java) recebe o `PATCH` sem corpo. O método `PagamentoService.confirmarPagamento` salva o pagamento como `CONFIRMADO` e chama o [PedidoClient](pagamentos/src/main/java/br/com/alurafood/pagamentos/http/PedidoClient.java). O OpenFeign envia `PUT /pedidos/{id}/pago` a `pedidos-ms`. Em Pedidos, `aprovaPagamentoPedido` grava `PAGO`.

**Atenção ao método HTTP.** O `PUT /pagamentos/{id}` atualiza os dados do pagamento. Mesmo que o corpo contenha `"status":"CONFIRMADO"`, esse método não chama Pedidos.

### 4. O que acontece se Pedidos estiver indisponível?

O Resilience4j protege a confirmação com o circuit breaker `atualizaPedido`. A [configuração](pagamentos/src/main/resources/application.properties) considera as últimas 3 chamadas, exige pelo menos 2 para avaliar a taxa de falhas e define 50 segundos de espera no estado aberto.

Se a chamada a Pedidos falhar ou o circuito estiver aberto, o método de fallback tenta salvar `CONFIRMADO_SEM_INTEGRACAO`. Como o fallback pode terminar sem erro, consulte os dois recursos após o `PATCH` para verificar o resultado. O projeto não reprocessa automaticamente as confirmações pendentes.

## Como reproduzir no computador

Use JDK 17, Maven e MySQL em `localhost:3306`. Confira usuário e senha nos dois arquivos de configuração das APIs. As URLs incluem `createDatabaseIfNotExist=true`, então o usuário precisa de permissão para criar os bancos caso ainda não existam. O Flyway aplica os scripts de cada projeto na inicialização.

No IntelliJ, execute `ServerApplication`, `PedidosApplication`, `PagamentosApplication` e `GatewayApplication`. Pelo PowerShell, abra quatro terminais na raiz do projeto e rode um comando em cada um. Aguarde o Eureka iniciar antes de subir os demais módulos.

Se tudo estiver na mesma máquina e o Gateway retornar HTTP 500 com `UnknownHostException` para o nome do computador, defina `$env:EUREKA_INSTANCE_HOSTNAME = 'localhost'` nos terminais de Pedidos e Pagamentos antes de iniciar as APIs. No IntelliJ, use a variável de ambiente `EUREKA_INSTANCE_HOSTNAME=localhost` nas configurações de execução.

```powershell
mvn -f server/pom.xml spring-boot:run
mvn -f pedidos/pom.xml spring-boot:run
mvn -f pagamentos/pom.xml spring-boot:run
mvn -f gateway/pom.xml spring-boot:run
```

No [painel do Eureka](http://localhost:8081/), aguarde `GATEWAY`, `PEDIDOS-MS` e `PAGAMENTOS-MS` aparecerem como `UP`. Aguarde mais 30 a 60 segundos para os clientes atualizarem seus catálogos. Durante a inicialização, o Gateway pode retornar 404 e Pagamentos pode registrar `CONFIRMADO_SEM_INTEGRACAO` mesmo quando a rota de Pedidos já responde.

Em outro PowerShell, execute o exemplo com **dados fictícios**. O projeto grava os campos do cartão no banco.

```powershell
$gateway = 'http://localhost:8082'
$pedidos = "$gateway/pedidos-ms/pedidos"
$pagamentos = "$gateway/pagamentos-ms/pagamentos"

$json = 'application/json'

$pedido = Invoke-RestMethod -Method Post -Uri $pedidos -ContentType $json -Body '{
  "itens": [{"descricao": "Pizza", "quantidade": 1}]
}'

$dados = @{
  pedidoId = $pedido.id
  formaDePagamentoId = 1
  valor = 45.90
  nome = 'Teste'
  numero = '0000000000000000'
  expiracao = '12/2030'
  codigo = '000'
}
$pagamento = Invoke-RestMethod -Method Post -Uri $pagamentos -ContentType $json -Body ($dados | ConvertTo-Json)

$urlPedido = "$pedidos/$($pedido.id)"
$urlPagamento = "$pagamentos/$($pagamento.id)"
(Invoke-RestMethod -Uri $urlPedido).status      # REALIZADO
(Invoke-RestMethod -Uri $urlPagamento).status   # CRIADO

Invoke-RestMethod -Method Patch -Uri "$urlPagamento/confirmar"

# Resultado esperado com os dois serviços disponíveis
(Invoke-RestMethod -Uri $urlPagamento).status   # CONFIRMADO
(Invoke-RestMethod -Uri $urlPedido).status      # PAGO
```

Para observar o balanceamento, inicie uma segunda instância de Pedidos e aguarde o registro no Eureka. Execute o comando abaixo na mesma sessão e compare as portas retornadas.

```powershell
1..6 | ForEach-Object { Invoke-RestMethod -Uri "$pedidos/porta" }
```

## Consulta rápida das APIs

Os caminhos abaixo são relativos ao serviço. Pelo Gateway, use `http://localhost:8082/pedidos-ms` ou `http://localhost:8082/pagamentos-ms` antes do caminho da coluna correspondente.

| Operação | Pedidos | Pagamentos |
| --- | --- | --- |
| Listar | `GET /pedidos` | `GET /pagamentos?page=0&size=10` |
| Detalhar | `GET /pedidos/{id}` | `GET /pagamentos/{id}` |
| Criar | `POST /pedidos` | `POST /pagamentos` |
| Atualizar | `PUT /pedidos/{id}/status` com `{"status":"PRONTO"}` | `PUT /pagamentos/{id}` |
| Confirmar pagamento | — | `PATCH /pagamentos/{id}/confirmar` sem corpo |
| Consultar porta | `GET /pedidos/porta` | — |
| Marcar como pago | `PUT /pedidos/{id}/pago` sem corpo | — |
| Excluir | — | `DELETE /pagamentos/{id}` |

Os dois serviços têm um estado chamado `CONFIRMADO`. Confira a qual recurso o status pertence. Os enums definem os valores aceitos, e o código atual não impõe uma sequência de transições.

- [Estados de pedido](pedidos/src/main/java/br/com/alurafood/pedidos/model/Status.java) — `REALIZADO`, `CANCELADO`, `PAGO`, `NAO_AUTORIZADO`, `CONFIRMADO`, `PRONTO`, `SAIU_PARA_ENTREGA`, `ENTREGUE`.
- [Estados de pagamento](pagamentos/src/main/java/br/com/alurafood/pagamentos/model/Status.java) — `CRIADO`, `CONFIRMADO`, `CONFIRMADO_SEM_INTEGRACAO`, `CANCELADO`.
