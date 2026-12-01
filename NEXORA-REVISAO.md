# NEXORA — revisão técnica da versão enviada

## Ajustes aplicados

1. **Datas e PostgreSQL:** eventos sem `OccurredAt` continuam aceitos e recebem a data/hora atual em UTC. Quando a data é enviada, ela é normalizada para UTC antes da gravação, evitando enviar `DateTime` com `Kind=Local` para uma coluna PostgreSQL `timestamp with time zone`. Datas padrão inválidas e datas mais de cinco minutos no futuro são rejeitadas.
2. **Status da conexão:** `/api/status` agora verifica o retorno booleano de `CanConnectAsync`. Se o PostgreSQL não estiver acessível, retorna HTTP 503 em vez de informar conexão bem-sucedida.
3. **Leitura de métricas JSON:** se uma chave aceita existir mas não contiver número, a leitura continua procurando outras chaves alternativas (por exemplo, `amount` e `valorTotal`).
4. **Ordem da detecção:** eventos com a mesma data são desempatatados pelo identificador, tornando a escolha do evento mais recente determinística.
5. **Prioridade na interface:** a central de alertas agora consulta `/api/alerts/prioritized`, usando a pontuação/classificação calculada pelo backend em vez de ordenar gravidades alfabeticamente.
6. **Build do frontend:** o comando `npm run build` executa o build do Vite. A checagem TypeScript (`tsc`) foi retirada do comando de produção porque o pacote enviado não inclui os tipos de React necessários; o Vite transpila os arquivos, mas isso não equivale a uma verificação completa de tipos.
7. **Exemplo HTTP:** a consulta de alertas pendentes foi corrigida para `resolved=false`.

## Validações que ainda precisam ser feitas no computador do projeto

Esta entrega **não pode ser declarada 100% validada**: o ambiente desta revisão não tem .NET SDK nem PostgreSQL, e a instalação das dependências Node não terminou dentro do ambiente. Portanto, não foi possível executar o build real do backend, os testes de integração com o banco ou o build final do frontend nesta sessão.

No computador de desenvolvimento, execute:

### Backend

Requisito indicado pelo próprio projeto: **.NET SDK 10**. O arquivo `.csproj` está em `net10.0`; não foi rebaixado para .NET 8 porque isso exigiria alinhar versões dos pacotes e validar compatibilidade.

Na pasta `Nexora.Api`:

```bash
dotnet --version
dotnet restore
dotnet build
dotnet run
```

Configure `ConnectionStrings:DefaultConnection` por User Secrets ou variável de ambiente, conforme o `README.md`.

### Frontend

Na pasta `Nexora.Web`:

```bash
npm install
npm run build
npm run dev
```

Abra `http://localhost:5173` e confirme que a API está em `http://localhost:5241`.

### Teste funcional mínimo

1. Consulte `GET /api/status`; deve informar API online e banco conectado.
2. Envie dois eventos com `recordId` e `eventType` iguais, mas sistemas diferentes e valores `amount` diferentes.
3. Confirme que o segundo POST retorna a inconsistência e que aparece um alerta em `GET /api/alerts?resolved=false`.
4. Consulte `GET /api/events/anomalies`; a consulta deve apenas ler e não criar novos alertas.
5. Resolva um alerta pelo botão da interface e confirme o registro em `GET /api/alerts/{id}/history`.
6. Envie novamente o mesmo `SystemName + EventId`; deve retornar HTTP 409.
7. Teste divergência de `quantity`/`quantidade` e compare o resultado com a regra de negócio esperada pelo grupo.

## Cuidados importantes

- O ZIP recebido não contém uma pasta de testes automatizados nem o módulo `integrante-3`; a revisão cobre os arquivos que vieram neste ZIP.
- `EnsureCreated` não atualiza tabelas/índices de um banco que já existe. Antes da demonstração, confirme que o banco possui o índice único de `Events(SystemName, EventId)` e o índice único parcial de alertas pendentes em `(RecordId, EventType)`. Não apague nem recrie o banco para tentar corrigir isso.
- `Monitoring:ExpectedSystems` é uma lista global. Só a preencha se os mesmos sistemas forem esperados para todos os tipos de evento; caso contrário, pode produzir alertas falsos de sistema ausente.
- O sistema ainda não implementa autenticação/autorização. Não exponha esta API publicamente sem essa camada.
- A senha que constava em uma versão anterior deve ser considerada comprometida e trocada no PostgreSQL. Esta versão não mantém a senha no `appsettings.json`.
