O Logify é uma biblioteca padronizada para a geração de logs estruturados em múltiplas linguagens (Java, Node.js, Python e PHP). O objetivo é tornar os logs consistentes, consumíveis e fáceis de integrar com ferramentas de monitoramento como Grafana, Google Cloud Logging, Loki e ELK Stack.

 Alinhamento de expectativas:

Squads: implementam e mantêm logs padronizados com Logify (campos mínimos, correlação, PII/segredos), além de configurar LOG_LEVEL/ENV

Tech Leads: garantem conformidade do time e mantêm a Planilha XPTO app <-> responsável; divergências são alinhadas entre TLs

Engenharia: define padrões e mantém a lib Logify; orienta quando necessário, não implementa nos repositórios dos times

 Planilha de controle de aplicações

1. Visão geral

1.1. Propósito do documento

Este documento orienta como padronizar logs de aplicações usando a biblioteca Logify e como instrumentar o passo a passo (request journey) de uma aplicação. O objetivo é:

Padronizar o formato e o conteúdo de logs entre todas as aplicações (Java, Node.js/TypeScript, Python e PHP) para facilitar troubleshooting e observabilidade.

Ensinar onde logar: identificar pontos críticos do fluxo de uma request e quais tipos de logs usar em cada ponto.

Ensinar como correlacionar: práticas para propagar e correlacionar correlation_id, request_id e user_id de forma eficiente mesmo em alto RPS.

Difundir boas práticas da lib Logify (níveis de log, campos mínimos, captura de origem e stack trace, comportamento em produção, etc.).

Deixar claros papéis e responsabilidades do time, Tech Leads e Engenharia.

Motivação: hoje enfrentamos dores para padronizar logs e reconstruir a jornada da request em diferentes serviços. Este guia reduz variação, ruído e custo de suporte, e acelera o MTTR.

 O que você encontrará nesse documento (sugiro olhar esse sub-tópico)

Um checklist de instrumentação para cada etapa do ciclo da request.

Regras de nível de log (quando usar ERROR, WARN, INFO, DEBUG).

Modelo de payload padronizado (campos e semântica).

Estratégias de correlação e boas práticas de performance (ex.: limitar DEBUG, evitar alta cardinalidade, balancear volume vs. valor).

Referências para exemplos por linguagem e integrações com ferramentas de monitoramento.

1.2. Problemas atuais que queremos resolver

Padronização entre aplicações: cada equipe loga de um jeito (campos, níveis e formatos diferentes), o que atrapalha buscas, dashboards e correlação entre serviços.

Obter o passo a passo (request journey): faltam pontos de instrumentação consistentes (ex.: início/fim da request, autenticação, chamadas externas, acesso a dados, eventos de negócio), dificultando traçar a linha do tempo da request e identificar gargalos.

1.2.1. Padronização entre aplicações

Objetivo: todas as aplicações passam a emitir o mesmo formato de log estruturado. Campos mínimos do payload (produzidos pela Logify):

timestamp, level, msg, service, host, environment;

IDs de correlação: correlation_id, request_id, user_id;

origem do log: source.file, source.function, source.line;

stack_trace quando houver exceção.

Regras de nível (produção):

ERROR para falhas que exigem atenção imediata;

WARN para situações anormais que não quebram a aplicação;

INFO para eventos operacionais relevantes;

DEBUG apenas para investigação pontual (desativado por padrão em prod).

Comportamento recomendado:

Em produção, exibir somente até WARN por padrão (economia de custo/ruído).

Habilitar LOG_LEVEL apenas quando necessário para troubleshooting (ex.: ativar INFO ou DEBUG temporariamente).

1.2.2. Obter o passo a passo (request journey) em uma app

Meta: reconstruir o fluxo completo de uma request com poucos cliques.

Pontos de instrumentação obrigatórios (mínimo viável):

Início da request (middleware/filtro): gerar ou capturar correlation_id e registrar request_id, rota, método, cliente (se aplicável) e principais headers técnicos (sanitizados).

Autenticação/Autorização: logar resultado (sucesso/falha), identidade (ex.: user_id se houver), provedor e tempo.

Chamadas externas (HTTP/RPC/filas): registrar alvo, tempo, status/erro, payloads resumidos (evitar PII/segredos) e propagar correlation_id no header.

Acesso a dados (DB/Cache/FS): operação, coleção/tabela, tempo, quantidade de registros/bytes; NÃO logar dados sensíveis.

Eventos de negócio: marcos relevantes (ex.: pedido criado, pagamento aprovado) com IDs de domínio.

Erros/Exceções: com ERROR e stack_trace; incluir chaves funcionais (ex.: order_id).

Fim da request: tempo total, status final, principais contadores.

Quando logar e em qual nível (guia rápido):

INFO: início/fim da request, eventos de negócio, operações externas bem-sucedidas relevantes.

WARN: timeouts, retries, respostas parciais/degradadas, validações fora de padrão.

ERROR: exceções não tratadas, respostas 5xx, falhas definitivas.

DEBUG: detalhes de diagnóstico temporários; evitar em produção.

Boas práticas de correlação & performance:

Propagar correlation_id entre serviços (HTTP header padrão, ex.: X-Correlation-Id).

Padronizar chaves (request_id, user_id, IDs de negócio) para facilitar filtros.

Reduzir cardinalidade (evitar IDs aleatórios em campos livres; usar campos dedicados).

Evitar PII/segredos em logs; se inevitável, mascarar.

Backpressure: nunca bloquear o fluxo por falha de log.

1.3. Público-alvo e escopo

Público-alvo: Desenvolvedores(as), Tech Leads, SRE/Plataforma e QA que atuam em serviços backend e frontend com backend.

Escopo:

Aplicações escritas em Java, Node.js/TypeScript, Python e PHP com a lib Logify.

Integração com observabilidade (dashboards, busca de logs, painéis do Grafana/Loki ou GCP Logging).

Conteúdo didático: onde instrumentar, como escolher o nível de log e como correlacionar alto volume.

Fora de escopo (tratados em outros documentos): métricas customizadas, tracing distribuído completo (OpenTelemetry), custo detalhado por plataforma e governança de retenção.

Responsabilidades e acordos

Padronização de logs é responsabilidade de cada time e norma do time de Engenharia.

Engenharia não implementa a instrumentação pelos times; atua apenas como orientação quando necessário.

Existe uma Planilha de controle (LINK) de controle de aplicações (app/responsável). Tech Leads devem revisar a planilha para manter a relação correta. Dúvidas/ajustes devem ser alinhados entre os próprios TLs, sem acionar Engenharia para mediação.

Próximos passos sugeridos: (a) confirmar LOG_LEVEL padrão por ambiente; (b) definir/alinhar header padrão de correlação; (c) publicar checklists por linguagem; (d) preparar exemplos de middleware/filtro para captura de IDs e instrumentação mínima.

2. O que é a lib Logify

2.1. Conceito e benefícios

A Logify é uma biblioteca leve para geração de logs estruturados e padronizados em múltiplas linguagens (Java, Node.js/TypeScript, Python e PHP). Ela promove consistência entre aplicações, facilita correlação e integra-se com ferramentas de observabilidade (ex.: Grafana+Loki, Google Cloud Logging, ELK). Principais benefícios:

Padronização entre apps: todos emitem o mesmo modelo JSON, com campos e semântica comuns.

Diagnóstico mais rápido: campos obrigatórios (service, environment, source.*, correlation_id, request_id, user_id) reduzem o tempo de triagem (MTTR).

Integração simples: saída em JSON pronto para indexação por stacks de logs.

Controle por ambiente: habilite LOG_LEVEL quando necessário (ex.: INFO/DEBUG em cenários de troubleshooting) sem mudar código.

Baixo acoplamento: nenhuma dependência de back-end de logs específico.

Dores que endereça: (1) Padronização de logs entre serviços; (2) Traçar o request journey com pontos de instrumentação mínimos e IDs de correlação propagados.

2.2. Linguagens suportadas

Java - classe utilitária para imprimir JSON com timestamp, level, msg, service, host, environment, source.*, correlation_id, request_id, user_id e stack_trace quando houver.

Node.js - wrapper sobre pino com formatters que garantem o payload padronizado e captura de source.*.

TypeScript - mesma base do Node, com tipagem de LogLevel e LogData.

Python - logging.Formatter customizado para serializar registros em JSON e injetar campos padrão.

PHP - classe Logify com controle de nível e payload JSON consistente.

Exemplos mínimos de uso
Java

UnifiedLogger.info("auth-service", "Usuário autenticado", "abc-123", "42", null);
try {
  // ...
} catch (Exception e) {
  UnifiedLogger.error("auth-service", "Falha no fluxo X", null, null, null, e);
}


Node.js

const Logify = require('./Logify');
const log = new Logify('auth-service');
log.info({ msg: 'Usuário autenticado', request_id: 'abc-123', user_id: 42 });
log.error({ msg: 'Falha no fluxo X', stack_trace: new Error('boom').stack });


TypeScript

import Logify from './Logify';
const log = new Logify('auth-service');
log.info({ msg: 'Usuário autenticado', request_id: 'abc-123', user_id: 42 });


Python

from logify import logify
logger = logify('auth-service')
logger.info('Usuário autenticado')
try:
    1/0
except Exception:
    logger.error('Falha no fluxo X', exc_info=True)


PHP

$log = new Logify('auth-service');
$log->info(['msg' => 'Usuário autenticado', 'request_id' => 'abc-123', 'user_id' => 42]);
$log->error(['msg' => 'Falha no fluxo X', 'stack_trace' => (new Exception('boom'))->getTraceAsString()]);


2.3. Formato de saída (logs estruturados em JSON)

Modelo canônico que todas as apps devem almejar emitir:

{
  "timestamp": "2025-03-05T18:27:35.557Z",
  "level": "INFO",
  "msg": "Usuário autenticado",
  "service": "auth-service",
  "host": "my-server",
  "environment": "production",
  "correlation_id": "c-71a...",
  "request_id": "r-abc-123",
  "user_id": 42,
  "source": { "file": "handler.ts", "function": "login", "line": 87 },
  "stack_trace": null
}


Campos obrigatórios:

timestamp, level, msg, service, host, environment.

source.file, source.function, source.line.

correlation_id (entre serviços), request_id (na borda), user_id (quando aplicável).

stack_trace somente em erros/exceções.

Observações:

Evite campos de alta cardinalidade fora dos IDs padronizados.

Não logue PII/segredos; se inevitável, mascare.

Em PHP, o campo bindings pode incluir { host, environment, service }. O conteúdo é equivalente aos campos de topo e será alinhado nas próximas versões.

2.4. Padrão de níveis de log (ERROR, WARN, INFO, DEBUG)

ERROR - falhas que exigem atenção imediata (ex.: 5xx, exceções não tratadas).

WARN - condições anormais, degradação, timeouts com retry, respostas parciais.

INFO - eventos operacionais relevantes (início/fim de request, eventos de negócio, chamadas externas relevantes).

DEBUG - detalhes para depuração pontual; desativado por padrão em produção.

Diretrizes por ambiente:

Produção: LOG_LEVEL padrão até WARN (ou apenas ERROR), habilitando níveis mais verbosos temporariamente em incidentes.

Homologação/Dev: INFO/DEBUG quando agregar valor ao teste/investigação.

Mapeamento prático para o request journey (resumo):

Início/fim da request, eventos de negócio → INFO

Timeouts, circuit-breaker aberto, retry → WARN

Exceções, 5xx, falhas definitivas → ERROR

Diagnóstico detalhado temporário → DEBUG

2.5. Público-alvo e escopo

Público-alvo: devs, TLs, SRE/Plataforma e QA que lidam com serviços e precisam padronizar logs e reconstruir o passo a passo da request.

Escopo desta seção: explicar fundamentos da Logify (conceito, linguagens, formato, níveis) para suportar os próximos capítulos que ensinam onde logar, quais logs usar em cada ponto e como correlacionar em alto volume.

Responsabilidades e acordos

Padronização de logs é responsabilidade de cada time e padrão definido pela Engenharia.

Engenharia não implementa pelas squads; atua apenas como orientação quando necessário.

Planilha (LINK) de controle (app/responsável): TLs devem revisá-la e alinhar ajustes entre si, sem acionar Engenharia para mediação.

3. Governança e responsabilidades

3.1. Padronização de logs é responsabilidade dos times (padrão definido pela Engenharia)

A padronização é obrigatória para todas as aplicações. Cada time é responsável por:

Adotar a Logify e emitir logs estruturados em JSON conforme o modelo canônico (§2.3).

Instrumentar o request journey com os pontos mínimos (§1.2.2) e propagar correlation_id/request_id.

Aplicar os níveis de log conforme o padrão (§2.4) e configurar LOG_LEVEL por ambiente.

Evitar PII/segredos nos logs e reduzir alta cardinalidade.

Garantir a conformidade em PRs (ver checklist abaixo).

Checklist de conformidade (para PRs)

timestamp, level, msg, service, host, environment, source.* presentes.

correlation_id propagado (borda → serviços internos; header padrão, ex.: X-Correlation-Id).

Pontos mínimos do fluxo logados (início/fim, authn/z, chamadas externas, dados, eventos de negócio, erros).

Níveis corretos (INFO/WARN/ERROR/DEBUG) e DEBUG desativado em produção por padrão.

Sem PII/segredos; payloads resumidos e mascarados quando necessário.

LOG_LEVEL definido por ambiente e observabilidade validada (consulta/dashboards).

3.2. O papel da Engenharia (orientação, não implementação)

A Engenharia define o padrão, mantém a lib Logify e provê orientação, mas não implementa a instrumentação nas aplicações.

O que a Engenharia faz: mantém a documentação, exemplos por linguagem, arquitetura de demonstração, sessões de orientação, revisão sob demanda de PRs críticos e versão da biblioteca.

O que a Engenharia não faz: não escreve código de instrumentação nas squads; não gerencia a planilha de responsáveis; não intermedeia alinhamentos entre times.

Fluxo de contribuição

Proponha melhorias via PR para o repositório da Logify; descreva a mudança e impacto, e avise a Engenharia. Releases seguem versionamento semântico e changelog.

3.3. Planilha (LINK) de controle app/responsável

A Planilha de controle (LINK) é a fonte de verdade para app → responsável/TL.

3.3.1. Revisão periódica pelos Tech Leads

Frequência: ao menos mensal ou sempre que houver criação/transferência de apps.

Responsáveis: os Tech Leads de cada domínio/squad.

Ações: validar se cada app tem um responsável atual; conferir contatos/rotas de suporte; registrar mudanças.

3.3.2. Como proceder em caso de inconsistência (alinhamento entre Tech Leads; Engenharia fora)

Identificar o conflito (ex.: app sem TL, múltiplos TLs, dados desatualizados).

Alinhar entre os próprios Tech Leads afetados até convergir em um responsável único.

Atualizar a Planilha de controle (LINK) imediatamente após o acordo.

Comunicar internamente às squads impactadas (Engenharia não atua como mediadora).

RACI (resumo)

Item

Times/Squads

Tech Leads

Engenharia

Instrumentação com Logify

R executa

A garante

C orienta

Padrão e biblioteca

C

C

R/A mantém

Revisão da Planilha de controle (LINK)

C

R/A mantém

I

Alinhamento de responsáveis

C

R/A decide

I

Indicadores de governança (sugeridos)

Cobertura: % de apps que emitem o modelo canônico.

Correlação: % de requests com correlation_id válido ponta-a-ponta.

Sinal: razão INFO/WARN/ERROR adequada por serviço (ruído vs. valor).

Tempo de triagem (MTTR): redução após padronização.

Suporte e dúvidas

Consulte a documentação da Logify (§2) e exemplos por linguagem.

Use os canais de orientação da Engenharia para dúvidas pontuais ou revisão de PRs críticos.

4. Configuração de nível de log (Tsuru)

4.1. Comportamento padrão (exibir somente erros)

Por padrão, se LOG_LEVEL não estiver definido, a Logify exibe somente erros na aplicação. Essa postura reduz ruído e custo. Quando necessário para troubleshooting, os times podem elevar temporariamente o nível para WARN/INFO/DEBUG e depois reverter.

Regra prática: produção opera em ERROR (ou até WARN); níveis mais verbosos apenas de forma controlada e temporária.

4.2. Variáveis de ambiente

A configuração é 100% via env vars. Em Tsuru, use o CLI da plataforma para consultar, definir e remover variáveis.

4.2.1. LOG_LEVEL (controle por ambiente)

Valores aceitos: ERROR, WARN, INFO, DEBUG (case-insensitive).

Comandos (Tsuru CLI)

Ver valor atual:

tsuru env-get -a <app> LOG_LEVEL

Definir/alterar valor:

tsuru env-set -a <app> LOG_LEVEL=warn

Remover (voltar ao padrão de apenas erros):

tsuru env-unset -a <app> LOG_LEVEL

Dica: registre no ticket/incidente quando e por que o nível foi alterado e planeje o rollback.

4.2.2. ENV (production, staging, etc.)

Define o ambiente lógico exibido nos logs (environment). Recomendações de valores: production, staging, dev.

Comandos (Tsuru CLI)

Definir ambiente lógico da aplicação:

tsuru env-set -a <app> ENV=production

4.3. Diretrizes por ambiente (prod, qa, local)

Produção

Nível padrão: ERROR (ou WARN para serviços críticos que exigem mais sinal).

Elevações temporárias (ex.: INFO/DEBUG) devem ser time-boxed (ex.: 30 - 60 min) e acompanhadas de um plano de reversão.

Evite DEBUG contínuo. Use filtros por correlation_id/rota para reduzir volume quando precisar investigar.

QA

Nível recomendado: INFO durante validações.

Ative DEBUG somente em janelas curtas e com foco (feature específica, endpoint, correlation_id).

Local

Nível livre para desenvolvimento local. Em ambientes compartilhados de dev, prefira INFO e habilite DEBUG conforme a necessidade.

4.4. Contenção de volume (amostragem e rate limiting - visão geral)

Para alto RPS, combine amostragem, limitação de taxa e deduplicação:

Amostragem (sampling): registre apenas uma fração de mensagens verbosas (INFO/DEBUG). Exemplos: fixed-rate (p.ex., 10% das mensagens), by-key (p.ex., 1 por correlation_id).

Rate limiting: limite mensagens por chave (ex.: por service+rota+status) - p.ex. máx. 5 logs/seg por chave com cooldown de 30s. Registre contadores de suprimidos.

Deduplicação: compacte erros repetidos registrando o primeiro e, nos seguintes, apenas um resumo: {msg, stack_hash, ocorrencias, janela}.

Filtros por contexto: durante incidentes, priorize logs com correlation_id/request_id do caso em análise.

Backpressure: o caminho de log não deve bloquear a request; em queda do sink, degrade (buffer assíncrono → descartes com métricas).

Importante: contenção não substitui instrumentação mínima do request journey - ela apenas regula volume.

Perguntas rápidas (FAQ)

Posso deixar INFO fixo em produção? Não é recomendado. Use ERROR (ou até WARN) e eleve sob demanda.

Como reverter depois da análise? Remova/ajuste LOG_LEVEL com Tsuru CLI e valide o comportamento nos painéis de observabilidade.

E se preciso de muito detalhe? Prefira DEBUG para um subset (por correlation_id/endpoint) em vez de global.

5. Campos obrigatórios do log

Esta seção define o modelo canônico que todas as aplicações devem emitir usando a Logify. Os campos abaixo são obrigatórios salvo observações específicas. Eles viabilizam padronização entre apps e a reconstrução do request journey.

5.1. Metadados base

Cada evento deve conter os seguintes metadados de contexto:

5.1.1. timestamp (UTC, ISO-8601)

O que é: instante do evento, em UTC e ISO‑8601 com sufixo Z.

Exemplo: 2025-03-05T18:27:35.557Z

Motivo: ordenação temporal consistente entre serviços e regiões.

5.1.2. level

Valores: ERROR, WARN, INFO, DEBUG.

Uso: indica severidade/natureza do evento; reger as regras por ambiente (§4.3).

5.1.3. msg

O que é: mensagem curta e objetiva descrevendo o evento.

Boas práticas: evite PII/segredos; prefira IDs de domínio (ex.: order_id) a valores textuais de alta cardinalidade.

5.1.4. service, host, environment

service: nome lógico do serviço (ex.: auth-service).

host: hostname do pod/instância.

environment: production, staging ou dev (derivado de ENV).

Observação (PHP): a implementação pode incluir um bloco bindings com { host, environment, service }; o conteúdo é equivalente e será alinhado nas próximas versões.

5.2. Correlação e identidade

Esses campos permitem traçar a request ponta‑a‑ponta e identificar o contexto do usuário/negócio.

5.2.1. correlation_id

Função: ID ponta‑a‑ponta compartilhado por todos os serviços em uma mesma jornada.

Origem: gerado na borda (API Gateway/middleware) se não vier do cliente; propagar via header (recomendado: X-Correlation-Id).

Uso: sempre que chamar outro serviço/filas, inclua o header e registre o mesmo ID no log.

5.2.2. request_id

Função: ID por requisição dentro de um serviço de borda.

Origem: gerado no primeiro handler da request; pode mudar entre hops internos.

Uso: facilita isolar tentativas/retries em um mesmo correlation_id.

5.2.3. user_id

Função: identificação do usuário autenticado (quando existir).

Cuidados: não registrar PII (e‑mails, nomes, CPF); utilize IDs internos; não logar quando anônimo.

5.3. Origem e depuração

5.3.1. source.file, source.function, source.line

O que é: origem do evento no código.

Como é obtido: a Logify captura a origem a partir da stack atual (ignorando frames internos).

Exemplo: { "file": "handler.ts", "function": "login", "line": 87 }.

5.3.2. stack_trace (quando aplicável)

Quando usar: somente em ERROR (ex.: exceções, 5xx).

Formato: string com frames relevantes; pode ser compactado/hasheado para deduplicação.

Cuidado: não incluir dados sensíveis em mensagens de exceção.

Modelo canônico (referência)

{
  "timestamp": "2025-03-05T18:27:35.557Z",
  "level": "INFO",
  "msg": "Usuário autenticado",
  "service": "auth-service",
  "host": "my-server",
  "environment": "production",
  "correlation_id": "c-71a...",
  "request_id": "r-abc-123",
  "user_id": 42,
  "source": { "file": "handler.ts", "function": "login", "line": 87 },
  "stack_trace": null
}

Checklist de conformidade (por evento)

timestamp UTC ISO‑8601 (...Z).

level correto para o tipo de evento.

msg clara, sem PII/segredos.

service/host/environment preenchidos.

correlation_id propagado; request_id na borda; user_id quando autenticado.

source.* presente; stack_trace apenas em ERROR.

Lembrete: Esses campos são a base para os pontos do request journey (início/fim, auth, chamadas externas, acesso a dados, eventos de negócio e erros). Eles viabilizam buscas e dashboards padronizados e reduzem MTTR.

6. Como identificar pontos importantes na aplicação

Objetivo: ajudar cada time a mapear onde instrumentar e o que logar para reconstruir o request journey ponta‑a‑ponta com logs estruturados (ver §5 para campos obrigatórios). As diretrizes abaixo valem para HTTP/gRPC/GraphQL, jobs/schedulers e mensageria, além de interações externas, eventos de domínio, falhas e autenticação/autorização/auditoria.

6.1. Pontos de entrada

6.1.1. HTTP/gRPC/GraphQL (handlers)

Onde identificar: middlewares/filters (ex.: Express/Nest, Spring Filter/Interceptor, Django/Flask middleware), resolvers GraphQL, interceptadores gRPC.

O que logar

Início da request (INFO): correlation_id (gerar se ausente), request_id, method/rota (use template da rota, não a URL completa), cliente/aplicação (se aplicável) e timestamp.

Fim da request (INFO): status, latency_ms, bytes_in/out, contadores relevantes (ex.: itens retornados).

Erro (ERROR): stack_trace, error.class, error.msg (sem PII), attempts se houver retry.

Campos essenciais: ver §5 (metadados base, correlação e origem). Propague X-Correlation-Id para downstream.

Antipadrões: logar corpo completo de request/resposta; logar PII/segredos; usar caminho completo com IDs dinâmicos (alta cardinalidade); usar DEBUG global em produção.

6.1.2. Jobs e schedulers

Onde identificar: agendadores (Cron, Quartz, Celery/Beat, Cloud Schedulers) e workers.

O que logar

Início do job (INFO): job_name, schedule, correlation_id do run (novo por execução).

Progresso (INFO): totais/percentual, checkpoints de etapas relevantes.

Conclusão (INFO): duration_ms, processed, skipped, failed.

Erro (ERROR): com stack_trace, batch window (ex.: intervalo processado) e chaves de domínio (ex.: date_ref).

Boas práticas: não logar cada item em lotes grandes; use amostragem e agregação (ex.: processed=10k, failed=3).

6.1.3. Mensageria (consumidores/produtores)

Onde identificar: consumidores (Kafka/SQS/Rabbit/NSQ etc.), produtores e dead-letter queues.

Produtor  -  o que logar (INFO)

topic/queue, message_id, key/partition (se aplicável), correlation_id propagado, size_bytes, attempt/retry e resultado (ACK/NACK).

Consumidor  -  o que logar

Recebimento (INFO): topic/queue, message_id, correlation_id extraído, offset/delivery_tag, headers técnicos.

Processamento (INFO/WARN/ERROR): latency_ms, attempt, retry_policy, ack (ACK/NACK/REQUEUE/DLQ).

DLQ (ERROR): motivo final, contagem de tentativas, hash de stack_trace (para dedupe).

Boas práticas: sempre extrair/injetar correlation_id em headers de mensagens.

6.2. Interações externas

6.2.1. Chamadas a outros serviços (REST/gRPC)

O que logar

INFO (sucesso): target.service, method, path_template (ex.: /orders/:id), status, latency_ms, attempt, circuit (se houve fallback).

WARN: timeout, retry_scheduled, degraded=true.

ERROR: falha final após retries, stack_trace/error.class.

Antipadrões: logar URL completa com IDs; logar payloads completos; não registrar attempt/retry quando houver política de reenvio.

6.2.2. Banco de dados, cache e filas

Banco de dados (INFO em sucesso; WARN em slow query; ERROR em falha)

db.system (ex.: postgres), operation (SELECT/INSERT/UPDATE/DELETE), resource (tabela/coleção, sem dados), rows/bytes, latency_ms, tx_id (se houver).

Cache (INFO): cache.system, op (GET/SET/DEL), key_template (não a chave completa), latency_ms, hit/miss.

Filas internas (INFO/WARN/ERROR): queue, op (PUSH/PULL/ACK), latency_ms, size, backlog.

6.2.3. Integrações de terceiros

O que logar

vendor, endpoint_template, status, latency_ms, attempt, external_request_id (se o parceiro enviar), rate_limit_remaining (quando disponível).

WARN para throttling/timeouts; ERROR para falha final; mascarar tokens/segredos.

6.3. Eventos de domínio e regras de negócio

O que é um evento de domínio: marcos de negócio que representam mudança de estado (ex.: order.created, payment.approved).

O que logar (INFO)

event, entity, entity_id (ex.: order_id), previous_state → new_state, idempotency_key (se houver), context keys (ex.: store_id).

Correlação: inclua sempre correlation_id/request_id para encadear com o restante da jornada.

Boas práticas: defina um vocabulário de eventos por domínio; evite nomes genéricos como process.ok.

6.4. Falhas, timeouts, retries e circuit breakers

Classificação e níveis

WARN: falha temporária com retry ou fallback bem‑sucedido; timeout recuperado; circuit breaker OPEN/HALF_OPEN.

ERROR: falha definitiva após máximo de tentativas; queda de dependência sem fallback; DLQ.

O que logar

error.class, error.msg (sanitizado), stack_trace (hash + primeiro frame ajuda na dedupe), attempt_cur/attempt_max, backoff_ms, circuit_state, fallback (bool), latency_ms.

Transições de circuit breaker

Logar estado e motivo das transições CLOSED <-> OPEN <-> HALF_OPEN (nível WARN/INFO).

6.5. Autenticação, autorização e auditoria

Autenticação

Sucesso (INFO): user_id, auth_method (ex.: oauth, mfa), client_id/app, scopes (resumo), latency_ms.

Falha (WARN): reason (ex.: invalid_credentials, token_expired), client_id/app, ip_hash (se necessário para auditoria; evitar PII), contagem de tentativas.

Autorização

Negado (WARN): user_id, resource, action, policy/rule envolvida.

Concedido (INFO): opcional, apenas quando necessário para auditoria de ações sensíveis.

Auditoria

Mudanças de permissões/roles e operações sensíveis (ex.: exportação de dados): actor_id, target, action, result, reason → nível INFO.

6.6. Tabela de referência rápida (o que logar x nível)

Ponto

Nível

Sempre logar

Evitar

Início/Fim da request

INFO

correlation_id, request_id, rota template, status, latency_ms

Corpo completo, URL com IDs

Outbound HTTP/gRPC

INFO/WARN/ERROR

target.service, path_template, status, latency_ms, attempt

URL completa, payloads

DB/Cache/Filas

INFO/WARN/ERROR

system, operation, resource, rows/bytes, latency_ms

Dados/keys completos

Mensageria (consumo)

INFO/WARN/ERROR

topic, message_id, offset, ack, attempt

Ignorar DLQ/retries

Eventos de domínio

INFO

event, entity(_id), state, idempotency_key

Nomes genéricos

Auth/Authz

INFO/WARN

user_id, auth_method/policy, reason

Tokens/segredos

Falhas/Timeouts/CB

WARN/ERROR

error.class/msg, stack_trace, attempts, circuit_state

Repetição sem dedupe

6.7. Notas de performance & correlação em alto volume

Amostragem direcionada: amostre DEBUG e INFO verboso por correlation_id/rota (evita barulho global).

Reduza cardinalidade: normalize rotas (/orders/:id), templates de chaves e IDs dedicados nos campos de correlação (em vez de texto livre).

Propagação consistente: correlation_id em headers (HTTP/gRPC/mensageria) e request_id gerado na borda.

Dedupe de erros: associe stack_hash + janela de tempo para consolidar ocorrências.

Backpressure: logging não pode bloquear a request; preferir buffers assíncronos e queda controlada.

Checklists por linguagem: reutilize os exemplos de §2 e o modelo canônico de §5. Para cada ponto, chame info/warn/error da Logify preenchendo os campos mínimos e propagando IDs de correlação.

7. Qual tipo de log usar em cada ponto

Este guia aplica o padrão de níveis (§2.4) aos pontos mapeados (§6) para garantir sinal útil com baixo ruído. Sempre inclua os campos obrigatórios (§5) e propague correlation_id entre serviços.

7.1. Entrada da request

7.1.1. INFO: início da operação (sem PII)

Quando: toda request recebida no handler HTTP/gRPC/GraphQL.
O que logar: method, path_template (ex.: /orders/:id), client/app (se aplicável), request_id (gerado na borda), correlation_id (novo ou herdado).
No fim da request (INFO): status, latency_ms, bytes_in/out, contadores.

Antipadrões: corpo completo; URL com IDs; headers sensíveis; PII.

7.1.2. DEBUG: payload resumido/amostrado (ambientes não‑prod)

Quando: investigação em dev/staging.
Como: habilite LOG_LEVEL=debug apenas temporariamente (§4). Se necessário em produção, use amostragem dirigida por correlation_id/rota e máscaras.

7.2. Validações e regras

7.2.1. WARN: entradas inconsistentes (sem impedir fluxo)

Exemplos: campos opcionais malformados; limite não crítico excedido; feature flag degradada.
O que logar: violations[] (resumo), policy/regra, fallback=true se houver.

7.2.2. ERROR: falhas de regra crítica

Exemplos: violação de integridade; pré‑condição obrigatória; idempotência quebrada.
O que logar: error.class/msg (sanitizado), rule, entity(_id)/domain keys, stack_trace.

7.3. Chamadas externas

7.3.1. INFO: chamada + latência

O que logar (sucesso): target.service, method, path_template, status, latency_ms, attempt, circuit (se houve fallback).
Boas práticas: normalize path_template; não logue payloads.

7.3.2. WARN: respostas 4xx inesperadas

Exemplos: 400/404 fora do contrato; 401/403 eventuais; throttling.
O que logar: status, attempt, retry_scheduled, rate_limit_remaining (se houver).

7.3.3. ERROR: timeouts/5xx/exceções

Quando: falha final após política de retry.
O que logar: timeout_ms/error.class, attempt_cur/attempt_max, stack_trace.

7.4. Persistência e cache

7.4.1. INFO: operações críticas concluídas

DB: operation (INSERT/UPDATE/…), resource (tabela/coleção), rows/bytes, latency_ms, tx_id (se houver).
Cache: op (GET/SET/DEL), key_template, latency_ms, hit/miss.

7.4.2. WARN/ERROR: locks, deadlocks, falhas de escrita

WARN: slow query, lock temporário, retry com sucesso.
ERROR: deadlock, violação de chave única, indisponibilidade do cluster.

7.5. Jobs e mensageria

7.5.1. INFO: início/fim do processamento

Jobs: job_name, schedule, duration_ms, processed/skipped/failed.
Mensageria (consumo): recebimento com topic/queue, message_id, offset, ack.

7.5.2. WARN: reentregas e backoffs

O que logar: attempt, backoff_ms, retry_policy, degraded=true.

7.5.3. ERROR: mensagens abandonadas (DLQ)

O que logar: motivo final, attempt_max, stack_hash (para dedupe), headers úteis.

7.6. Auditoria

7.6.1. INFO: eventos relevantes de segurança/negócio

Exemplos: alteração de permissões/roles, export de dados, comandos administrativos.
O que logar: actor_id, action, target, result, reason e chaves de contexto.

7.7. Quando (não) usar DEBUG em produção

Regra: produção opera em ERROR (ou até WARN) (§4). DEBUG só com janela curta e escopo restrito.

Escopo: amostre por correlation_id, rota/endpoint ou feature flag de diagnóstico.

Risco: custo/ruído e risco de expor dados; aplique máscaras e evite payloads.

Exemplos rápidos por linguagem

Os trechos abaixo ilustram o uso do nível adequado em pontos típicos. Adapte os campos ao seu domínio.

Node.js/TypeScript - entrada e chamada externa

import Logify from './Logify';
const log = new Logify('orders-service');

// Início da request
log.info({
  msg: 'request.start',
  request_id: req.id,
  correlation_id: req.headers['x-correlation-id'] || newId(),
  user_id: req.user?.id || null
});

// Chamada externa
const start = Date.now();
const res = await http.get('/inventory/:id');
log.info({ msg: 'outbound.http', request_id: req.id, correlation_id, 
  target: 'inventory', path_template: '/inventory/:id', status: res.status, latency_ms: Date.now()-start, attempt });


Java - validação e erro final

if (!validator.isValid(cmd)) {
  UnifiedLogger.info("orders-service", "validation.warn", reqId, userId, corrId);
}
try {
  // ... operação crítica
} catch (Exception e) {
  UnifiedLogger.error("orders-service", "operation.error", reqId, userId, corrId, e);
}


Python - DB/Cache

logger.info(json.dumps({"msg":"db.write","operation":"INSERT","resource":"orders","rows":1}))
logger.warn(json.dumps({"msg":"cache.slow","op":"GET","key_template":"order:{id}","latency_ms":250}))


PHP - mensageria

$log = new Logify('billing-service');
$log->info(['msg'=>'mq.consume','topic'=>'payments','message_id'=>$mid,'attempt'=>$attempt]);
$log->error(['msg'=>'mq.dlq','topic'=>'payments','message_id'=>$mid,'attempt_max'=>5,'stack_trace'=>$e->getTraceAsString()]);


Resumo visual (nível recomendado por ponto)

Ponto

Nível

Entrada/saída da request

INFO

Validações

WARN (inconsistência) / ERROR (crítica)

Outbound (REST/gRPC)

INFO / WARN / ERROR (conforme resultado)

Persistência/Cache

INFO (sucesso) / WARN (lento) / ERROR (falha)

Jobs/Mensageria

INFO (start/end) / WARN (retry) / ERROR (DLQ)

Auditoria

INFO

Dicas finais: normalize rotas/chaves, mascare dados sensíveis e registre tentativas/retries. Combine com §4 (contenção de volume) para evitar ruído em alto RPS.

8. Como correlacionar logs de forma eficiente (alto throughput)

Objetivo: garantir que toda jornada (front → borda → serviços → filas/DB → terceiros) possa ser reconstruída com poucos filtros. Use sempre os campos obrigatórios (§5) e os níveis adequados (§7).

8.1. Geração e propagação de correlation_id

O correlation_id é único por jornada e deve acompanhar todas as hops internas/externas.

8.1.1. HTTP headers (ex.: X-Correlation-Id)

Entrada: no primeiro handler/middleware, capture X-Correlation-Id; se ausente, gere (ex.: UUID v4) e injete no contexto da request.

Saída: propague X-Correlation-Id em todas as chamadas outbound (REST/gRPC/terceiros) e retorne no response header quando fizer sentido.

Logs: inclua correlation_id em todos os eventos.

8.1.2. gRPC metadata e mensageria (message attributes)

gRPC: usar x-correlation-id no metadata; interceptadores devem ler/escrever o valor.

Mensageria (Kafka/SQS/Rabbit): gravar o ID em message headers/attributes (ex.: correlation_id) e logar no consumo/produção.

Padrões práticos: padronize a chave do header/atributo e encapsule em middlewares/interceptors por linguagem para não depender de chamada manual.

8.2. request_id local vs. correlation_id distribuído

correlation_id: constante ponta‑a‑ponta. Serve para unir eventos de múltiplos serviços de uma mesma jornada.

request_id: por requisição em um serviço (pode mudar a cada hop/retry). Útil para depurar retries/latências locais.

Regra: sempre logar ambos quando existirem. Gere request_id na borda; nunca gere novo correlation_id no meio da jornada.

8.3. Estratégia para alta cardinalidade e sampling

Templates: normalize rotas/chaves (ex.: /orders/:id, key_template="order:{id}") em vez de valores crus.

Amostragem direcionada: amostre DEBUG/INFO verboso por correlation_id/rota (flag de diagnóstico) em vez de global.

Rate limiting: limite logs redundantes por chave (service+rota+status), mantendo contadores de suprimidos.

Dedupe de erros: agregue por stack_hash + janela (primeiro completo; seguintes como resumo).

Não bloquear: logging não deve travar a request; use buffers assíncronos e queda controlada (§4.4).

8.4. Padrões de chave de busca e consultas sugeridas

Chaves mínimas para busca: correlation_id, request_id, service, environment, path_template/event, status.

Exemplos (adapte ao seu stack de observabilidade):

Grafana/Loki (LogQL)

Jornada por correlation_id (todos os serviços):

{environment="production"} |= `correlation_id="c-123"`


Requests lentas em um serviço/rota:

{service="orders-service", environment="staging"} | json | path_template="/orders/:id" and latency_ms>500


GCP Logging (Consulta avançada)

Jornada:

jsonPayload.correlation_id="c-123" AND jsonPayload.environment="production"


Outbound com falha/timeout:

jsonPayload.msg="outbound.http" AND jsonPayload.status>=500


Kibana (KQL)

DLQ por serviço:

msg:"mq.dlq" and service:"billing-service" and environment:"production"


Padronize nomes de eventos (request.start, request.end, outbound.http, db.write, mq.consume, mq.dlq, auth.success, etc.) para facilitar consultas e dashboards reutilizáveis.

8.5. Boas práticas para manter o contexto em threads/async

Garanta que correlation_id/request_id acompanhem threads/tarefas assíncronas.

Node.js/TypeScript: AsyncLocalStorage para contexto por request; middleware injeta/propaga; wrappers em clients HTTP/mensageria leem do contexto.

Java: MDC (SLF4J/Logback) + interceptadores (Servlet/Spring/Quarkus); para reactive, usar Reactor Context/ThreadLocal controlado.

Python: contextvars + Filter do logging para injetar IDs; middleware (Flask/Django/FastAPI) cria/propaga.

PHP: request-scoped container ou PSR-3 processors para anexar IDs em cada chamada de log.

Dica: centralize utilitários de get/set do contexto por linguagem (ex.: getCorrelation()) e teste com cenários de async/retry para evitar perda de IDs.

9. Passo a passo (request journey) com logs

Objetivo: padronizar marcadores de fase e campos mínimos para reconstruir a jornada com poucos filtros, correlacionando serviços via correlation_id (ver §8) e seguindo o modelo canônico (§5) e os níveis por ponto (§7).

9.1. Marcadores de fase (start, validate, call_X, persist, end)

Use mensagens (msg) padronizadas e consistentes entre serviços:

request.start (INFO) - início do atendimento: method, path_template, request_id, correlation_id, client/app (se aplicável).

validate.* - regras e pré‑condições:

validate.ok (INFO) - validações principais passaram;

validate.warn (WARN) - inconsistências não bloqueantes (resumo em violations[]);

validate.error (ERROR) - falha crítica com error.class/msg e stack_trace.

outbound.http / outbound.grpc / outbound.mq - interação externa (cada tentativa): target.service, path_template/method/topic, status/ack, latency_ms, attempt, circuit. Nível conforme §7.3.

db.read / db.write - persistência: operation (SELECT/INSERT/…), resource (tabela/coleção), rows/bytes, latency_ms, tx_id (se houver).

cache.* - op (GET/SET/DEL), key_template, latency_ms, hit/miss.

request.end (INFO) - término do atendimento: status, latency_ms_total, bytes_in/out, contadores de domínio.

Dica: mantenha os nomes exatamente iguais para habilitar dashboards reutilizáveis (§8.4).

9.2. Medições de latência por etapa

Total: medir do request.start → request.end (latency_ms_total).

Etapas: cada interação externa ou I/O registra latency_ms própria.

Precisão: use relógio monotônico (quando disponível) para evitar drift; arredonde para ms.

SLO/SLI: agregue por service+path_template (ou event) para identificar hot paths e picos.

9.3. Encadeamento entre serviços (entrada  <->  saída)

Na saída (Serviço A): registre outbound.http|grpc com target.service, path_template, status, latency_ms, attempt e propague X-Correlation-Id (§8.1).

Na entrada (Serviço B): request.start deve reutilizar o mesmo correlation_id e gerar seu próprio request_id (§8.2).

Como seguir a trilha: filtre todos os serviços por correlation_id e ordene por timestamp para ver a jornada ponta‑a‑ponta; combine com request_id para isolar retries locais.

9.4. Modelos de mensagem (templates de msg)

Padronize os valores do campo msg. Exemplos recomendados (adapte ao seu domínio):

Requisição: request.start, request.end.

Validações: validate.ok, validate.warn, validate.error.

Outbound: outbound.http, outbound.grpc, outbound.mq.

Persistência/Cache: db.read, db.write, cache.get, cache.set, cache.del.

Mensageria: mq.produce, mq.consume, mq.ack, mq.nack, mq.dlq.

Segurança: auth.success, auth.failure, authz.denied.

Campos mínimos por template (sempre além dos obrigatórios do §5):

request.start → method, path_template, client/app?

outbound.http → target.service, method, path_template, status, latency_ms, attempt

db.write → operation, resource, rows/bytes, latency_ms

mq.consume → topic/queue, message_id, offset/delivery_tag, ack, attempt

request.end → status, latency_ms_total, contadores de domínio

Exemplo de jornada (resumo)

Borda → request.start (gera request_id, captura/gera correlation_id).

Validação → validate.ok|warn|error (conforme regras).

Chamada externa → outbound.http (propaga correlation_id).

Persistência → db.write/db.read.

Fim → request.end (total).

Serviço downstream inicia com request.start usando o mesmo correlation_id.

Benefícios: com nomes e campos padronizados, consultas como “tudo por correlation_id” e “lentas por service+path_template” funcionam em qualquer linguagem/serviço.

10. Boas práticas de uso do Logify

Este capítulo consolida práticas para extrair sinal máximo com ruído mínimo, respeitando o modelo de log estruturado (JSON) e o padrão de níveis definidos para a Logify. O foco é acelerar troubleshooting e reconstruir o request journey com poucos filtros.

10.1. Semântica das mensagens (clareza e ação)

Escreva msg como evento curto e padronizado (ex.: request.start, outbound.http, db.write, validate.warn, request.end). Isso permite buscas e dashboards reutilizáveis entre serviços.

Prefira termos de domínio e operação a frases livres: payment.approved, auth.failure, mq.dlq. Evite “deu erro aqui”.

Inclua chaves úteis no payload (IDs de domínio, status, latency_ms, attempt)  -  mas nunca PII (ver §10.3).

10.2. Estruturado > texto livre (campos-chave)

Sempre logue o modelo canônico: timestamp, level, msg, service, host, environment, correlation_id, request_id, user_id, source.{file,function,line}, stack_trace (em erro).

Normalize valores de alta cardinalidade:

Rotas como path_template: "/orders/:id" (em vez de URL completa).

Chaves como key_template: "order:{id}" (não a chave final).

10.3. Evitar PII/segredos (LGPD), mascaramento e hashing

Não registre dados pessoais (nome, e-mail, CPF), tokens, credenciais, headers sensíveis.

Quando inevitável, mascare (****) ou faça hash (ex.: sha256) e registre apenas o resumo (ex.: email_hash).

Em stack_trace, sanitizar mensagens de exceção para evitar vazamento de valores; em dedupe, use stack_hash.

10.4. Tamanho do log e limites de payload

Não logue corpos completos de requisição/resposta; em investigação, use amostragem e resumos (payload_sample com campos-chave).

Preferir contagens e métricas derivadas (ex.: items=153, bytes_out=2048) em vez de listas extensas.

Para alto RPS, aplique rate limiting, sampling por chave (ex.: por correlation_id/rota) e deduplicação (primeiro evento completo + eventos agregados com {stack_hash, ocorrencias, janela}).

10.5. Idempotência e deduplicação (chaves úteis)

Registre idempotency_key quando aplicável (pagamentos, criação de pedido).

Em falhas repetidas, não replique o mesmo erro integralmente: use stack_hash + attempt_cur/attempt_max + contadores agregados.

10.6. Observabilidade integrada: logs × métricas × traces (quando usar cada um)

Logs (Logify): fatos discretos com contexto rico (IDs, origem, status). Base para busca e auditoria.

Métricas: tendências e SLO/SLI (latência P95, taxa de erro)  -  agregue latency_ms por service + path_template.

Traces: causalidade e tempo entre spans; complemente a correlação de logs propagando correlation_id (header X-Correlation-Id) e mantendo request_id local.

Diretriz de produção: operar por padrão até ERROR/WARN, elevando LOG_LEVEL apenas temporariamente para investigação.

10.7. Padrões de nomenclatura (service, eventos, operações)

service: nome lógico e estável do sistema (ex.: auth-service, orders-service).

Eventos (msg) recomendados (consistentes entre stacks):
request.start, request.end, validate.ok|warn|error,
outbound.http|grpc|mq, db.read|write, cache.get|set|del,
mq.produce|consume|ack|nack|dlq, auth.success|failure, authz.denied.

Campos de apoio por classe de evento (sempre além do canônico):

Outbound: target.service, method, path_template, status, latency_ms, attempt.

DB/Cache: operation/op, resource/key_template, rows/bytes, latency_ms, hit/miss.

Mensageria: topic/queue, message_id, offset/delivery_tag, ack, attempt.

Dicas operacionais (resumo)

Propagação: gere/extraia correlation_id na borda e propague em HTTP/gRPC/mensageria; gere request_id localmente.

Contexto em async/threads: use AsyncLocalStorage (Node), MDC/Reactor Context (Java), contextvars (Python) ou processors PSR-3 (PHP) para não “perder” os IDs.

Produção: LOG_LEVEL não definido ⇒ apenas erros (recomendado); defina LOG_LEVEL=warn|info|debug só quando necessário e com janela/rollback.

11. Diretrizes por linguagem (uso do Logify)

Nota: os exemplos abaixo assumem as implementações de Logify/formatters que já compartilhamos para Java, Node.js, Python, PHP e TypeScript (código no anexo do documento). Ajuste nomes de pacotes/imports conforme o seu projeto.

11.1. Java

11.1.1. Inicialização e uso básico

Use a classe UnifiedLogger diretamente nos pontos importantes (entrada de handler, chamadas externas, persistência, falhas):

String service = "orders-service";
UnifiedLogger.info(service, "start: getOrder", reqId, userId, corrId);

// ...
try {
  // regra de negócio / chamada externa
  UnifiedLogger.info(service, "call: inventory.reserve", reqId, userId, corrId);
} catch (Exception e) {
  UnifiedLogger.error(service, "error: inventory.reserve failed", reqId, userId, corrId, e);
}


Campos como source.file/function/line e timestamp já são preenchidos pela lib. Em produção, mantenha mensagens sem PII.

11.1.2. Injeção/propagação de IDs de correlação

Em Spring Boot, propague X-Correlation-Id com um OncePerRequestFilter. Gere um UUID se não houver header e reutilize para logs:

@Component
public class CorrelationFilter extends OncePerRequestFilter {
  @Override
  protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    String corrId = Optional.ofNullable(req.getHeader("X-Correlation-Id"))
                            .orElse(UUID.randomUUID().toString());
    String reqId  = UUID.randomUUID().toString();
    try {
      req.setAttribute("corrId", corrId);
      req.setAttribute("reqId", reqId);
      chain.doFilter(req, res);
    } finally {
      // nada a limpar
    }
  }
}


No controller/serviço, recupere corrId/reqId do HttpServletRequest e passe ao UnifiedLogger. (Opcional: usar MDC para tornar o acesso thread-safe e automático em camadas internas.)

11.1.3. Captura de stack trace

Sempre que houver exceção, use o método error(..., Throwable e) da lib - o stack_trace já será serializado:

catch (IOException e) {
  UnifiedLogger.error("orders-service", "error: s3.putObject", reqId, userId, corrId, e);
}


11.2. Node.js

11.2.1. Inicialização e uso básico

const Logify = require('./logify');
const log = new Logify('payments-service');

log.info({ msg: 'start: POST /charge', correlation_id: corrId, request_id: reqId, user_id });


11.2.2. Middlewares para HTTP e mensageria

Express (HTTP):

const { v4: uuid } = require('uuid');
const { AsyncLocalStorage } = require('node:async_hooks');
const als = new AsyncLocalStorage();

app.use((req, res, next) => {
  const corrId = req.header('X-Correlation-Id') || uuid();
  const reqId  = uuid();
  als.run({ corrId, reqId }, () => {
    res.set('X-Correlation-Id', corrId);
    next();
  });
});


Produtores/consumidores de mensageria: ao publicar, inclua correlation_id em message attributes; ao consumir, leia e injete no ALS antes do processamento (mesma lógica do middleware).

11.2.3. Async context (CLS/AsyncLocalStorage)

Dentro do seu código, recupere o contexto sem repassar manualmente:

function withCtx() {
  return als.getStore() || {};
}

const log = new Logify('payments-service');
function charge() {
  const { corrId, reqId } = withCtx();
  log.info({ msg: 'call: gateway.charge', correlation_id: corrId, request_id: reqId });
}


Dica: evite armazenar objetos grandes no ALS. Guarde apenas chaves (corrId, reqId, userId) para custo baixo.

11.3. Python

11.3.1. Inicialização e uso básico

from logify import logify  # sua função utilitária
logger = logify("catalog-service")

logger.info("start: GET /items")


11.3.2. Handlers/formatters e extra/adapter

Use LoggerAdapter (ou extra=) para não repetir IDs em cada chamada:

import logging, uuid
from logify import logify

base = logify("catalog-service")
corr_id = request.headers.get("X-Correlation-Id") or str(uuid.uuid4())
req_id  = str(uuid.uuid4())

adapter = logging.LoggerAdapter(base, {
    "correlation_id": corr_id,
    "request_id": req_id,
    "user_id": getattr(g, "user_id", None)
})

adapter.info("validate: query")


Isso injeta correlation_id, request_id e user_id no JSON final via formatter da lib.

11.3.3. Exceções e exc_info

Para incluir stack_trace automaticamente:

try:
    do_work()
except Exception:
    adapter.error("error: do_work failed", exc_info=True)


Em frameworks (Flask/FastAPI), crie um middleware que lê X-Correlation-Id, gera request_id e constrói o LoggerAdapter no contexto da requisição.

11.4. PHP

11.4.1. Inicialização e uso básico

$log = new Logify('billing-service');
$log->info(['msg' => 'start: POST /invoice', 'correlation_id' => $corrId, 'request_id' => $reqId, 'user_id' => $userId]);


11.4.2. Captura de backtrace

A implementação já chama debug_backtrace() para popular source.*. Para erros:

try {
  doCritical();
} catch (Throwable $e) {
  $log->error(['msg' => 'error: doCritical', 'stack_trace' => $e->getMessage()]);
}


Dica: em middlewares (Laravel/Symfony), padronize a leitura/geração de X-Correlation-Id e a criação do Logify por request.

11.4.3. Emissão para stdout/streams

A classe imprime JSON em stdout (ideal para plataformas PaaS/contêiner). Evite file_put_contents locais; deixe o runtime/sidecar coletar logs.

11.5. TypeScript

11.5.1. Tipagem de LogData

A lib já expõe LogData:

interface LogData {
  msg: string;
  level?: LogLevel;
  correlation_id?: string | null;
  request_id?: string | null;
  user_id?: number | null;
  stack_trace?: string | null;
}


Uso:

import Logify from './logify';
const log = new Logify('checkout-service');

log.info({ msg: 'persist: order saved', correlation_id: corrId, request_id: reqId, user_id });


11.5.2. Stack parsing e filtros (node_modules, internos)

O parser já ignora frames de node_modules/internal. Isso mantém source.file/function/line úteis para triagem. Não desative esses filtros em prod.

11.5.3. Integração com frameworks (Nest/Express)

Express (TS) - middleware + AsyncLocalStorage:

import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';
const als = new AsyncLocalStorage<{ corrId: string; reqId: string }>();

app.use((req, res, next) => {
  const corrId = req.header('X-Correlation-Id') ?? randomUUID();
  const reqId  = randomUUID();
  res.setHeader('X-Correlation-Id', corrId);
  als.run({ corrId, reqId }, next);
});


NestJS - Interceptor global:

import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Observable, tap } from 'rxjs';
import Logify from './logify';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private log = new Logify('checkout-service');

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const req = context.switchToHttp().getRequest();
    const corrId = req.header('X-Correlation-Id') ?? crypto.randomUUID();
    const reqId  = crypto.randomUUID();

    this.log.info({ msg: 'start', correlation_id: corrId, request_id: reqId });
    const t0 = Date.now();

    return next.handle().pipe(
      tap(() => this.log.info({
        msg: `end`,
        correlation_id: corrId,
        request_id: reqId,
        // exemplo simples de latência total
        stack_trace: null
      }))
    );
  }
}


Em módulos de mensageria (Nest Microservices, Bull), injete correlation_id nos headers/properties ao publicar e recupere no consumer.

Checklist rápido por linguagem

Sempre preencher correlation_id (distribuído), request_id (local) e user_id (quando aplicável).

HTTP: ler X-Correlation-Id, gerar se ausente e devolver no response.

Mensageria: propagar correlation_id em atributos/metadados.

Async/Threads: use ALS/CLS (Node/TS), MDC/ThreadLocal (Java), LoggerAdapter/context local (Python), escopo por request (PHP).

Exceções: usar métodos/flags que populam stack_trace (Java Throwable, Python exc_info=True, PHP Throwable, Node/TS error({ stack_trace })).

Semântica: mensagens curtas e acionáveis (ver §10). Evitar PII.

12. Integração com plataformas de observabilidade (visão geral)

Objetivo: mostrar exemplos de como aproveitar o payload padronizado do Logify para consultar, visualizar e alertar em Loki/Grafana e no Google Cloud Logging, sem amarrar o time a uma única stack. Os exemplos abaixo usam as chaves mínimas e os eventos canônicos definidos no guia (ex.: correlation_id, request_id, service, environment, path_template/event, status) , com consultas de referência já sugeridas no PDF.

12.1. Grafana + Loki

12.1.1. Labels/chaves de indexação

Regra de ouro (cardinalidade): transforme em label apenas o que tem variedade controlada; o restante fica como campo JSON parseado. Baseie-se nas “chaves mínimas para busca” do guia.

Recomendado como label (Loki):

service, environment, level (baixa cardinalidade)

Opcional: host (se o número de instâncias for controlado)

Opcional e com parcimônia: path_template ou event (já normalizados, não valores crus)

Não colocar como label: correlation_id, request_id, user_id, stack_hash - altíssima cardinalidade; mantenha como campos do JSON.

Ingestão (Promtail)  -  exemplo de pipeline (resumo):

pipeline_stages:
  - json:
      expressions:
        timestamp: timestamp
        level: level
        msg: msg
        service: service
        environment: environment
        correlation_id: correlation_id
        request_id: request_id
        event: msg          # quando msg é o evento canônico (ex.: request.start)
        path_template: path_template
        status: status
  - labels:
      level: level
      service: service
      environment: environment
      # Avalie path_template/event como label somente se estiver normalizado

12.1.2. Exemplos de queries (LogQL)

Jornada por correlation_id (todos os serviços):

{environment="production"} |= `correlation_id="c-123"`

(exemplo do guia).

Requests lentas por serviço/rota:

{service="orders-service", environment="staging"} | json | path_template="/orders/:id" and latency_ms>500

(exemplo do guia).

Outbound com falha/timeout (adapte para seu msg canônico outbound.http|grpc + status):
(referência presente no PDF como “Outbound com falha/timeout”).

Dica: use os eventos canônicos (request.start, request.end, outbound.http, db.write, mq.consume, mq.dlq, auth.success etc.) para montar consultas reutilizáveis e dashboards consistentes entre times.

12.1.3. Dashboards recomendados

Fluxo ponta-a-ponta (por correlation_id): tabela ordenada por timestamp mostrando service, event/msg, status, latency_ms.

Desempenho por rota: gráficos de latency_ms (p50/p95/p99) agregados por service + path_template.

Erros & Resiliência: contagem de ERROR por service, outbound.* com status>=500 e resumo por stack_hash.

Jobs/MQ: mq.consume/mq.dlq por topic/service com taxa de reentregas.

12.1.4. Alertas recomendados

SLO/SLA de latência (p95) por service + path_template.

Taxa de erro (level="ERROR" ou outbound.* status>=500) acima de limiar.

DLQ (mq.dlq) > 0 em janelas curtas.

Cache lento (cache.slow) com contagem acima de N por minuto (amarrado a key_template), usando dedupe por stack_hash quando aplicável (ver seção de cardinalidade/sampling).

12.1.5. Exemplos de uso prático com Grafana + Loki e Logify

“Request journey” investigativa: comece pela query de jornada por correlation_id, abra os logs de request.start → outbound.* → db.* → request.end (o PDF padroniza os nomes e campos mínimos).

Achar gargalos: combine o gráfico de p95 (por path_template) com uma “drill-down” que já filtra latency_ms>500 (consulta acima).

Isolar retry/timeout externo: filtre outbound.http/outbound.grpc e inspecione attempt, status, latency_ms, circuit. (campos listados no guia).

12.2. Google Cloud Logging

12.2.1. Mapeamento de campos

O Logify emite JSON consistente - no GCL, esses dados ficam em jsonPayload.*. Exemplos do guia:

Filtro por correlation_id em produção:

jsonPayload.correlation_id="c-123" AND jsonPayload.environment="production"

Outbound com erro:

jsonPayload.msg="outbound.http" AND jsonPayload.status>=500

Além do jsonPayload, o GCL também usa:

severity ⇔ mapeie level (INFO/WARN/ERROR) nas bibliotecas de appender/export.

labels.service/resource.labels.* ⇔ mantenha service/environment como campos do JSON e, se desejarem, promovam os mais estáveis para labels/metadata do recurso (evite correlation_id/request_id como label).

12.2.2. Sinks e filtros

Sinks úteis (exemplos):

BigQuery (auditoria/BI): filtro severity>=ERROR OR jsonPayload.msg="mq.dlq".

Pub/Sub (automatizações/alertas customizados): filtro por jsonPayload.event="outbound.http" AND jsonPayload.status>=500.

Bucket (retenção fria/custos): todo o tráfego de severity<=INFO exceto auditoria.

Use os eventos canônicos e chaves mínimas para compor filtros simples e robustos (como no PDF).

12.2.3. Exemplos de uso prático com Google Cloud Logging e Logify

Traçar a jornada: pesquise por correlation_id e ordene por timestamp (mesma abordagem do Loki).

Hot paths e SLO: agregue latency_ms_total por service + path_template; detalhe por fase seguindo os eventos (o PDF orienta medir total e por etapa).

Resiliência externa: crie um Log-Based Metric para outbound.* status>=500 e alerte quando ultrapassar o limiar por minuto.

Notas finais (importante para o time)

Padronização é responsabilidade dos times e é um padrão da Engenharia - mantenham os nomes de eventos exatamente iguais para habilitar dashboards e consultas reaproveitáveis entre serviços.

Planilha de controle (LINK) (app/responsável): Tech Leads devem revisar e alinhar entre si sempre que houver divergência; Engenharia não faz alterações nem implementa pelos times - apenas orienta quando necessário.

Performance e custo: apliquem as práticas de cardinalidade, sampling direcionado, rate-limit e dedupe do guia para alto RPS.

13. Qualidade e conformidade

Esta seção define os critérios mínimos para que uma aplicação seja considerada “em conformidade” com o padrão de logs via Logify. Ela é usada em Code Review/DoD, em auditorias internas e como referência rápida para Tech Leads revisarem a Planilha de controle (LINK) (app/responsável).
Importante: a padronização de logs é responsabilidade dos times; a Engenharia define o padrão e orienta, mas não implementa pelos times. Em caso de inconsistência na Planilha de controle (LINK), alinhar entre os Tech Leads (Engenharia fica fora).

13.1. Checklist de revisão (Code Review / Definition of Done)

Marque todos os itens antes de aprovar o PR / concluir a história:

Modelo e campos obrigatórios (§5):

Logs em JSON estruturado (não texto livre).

Presença de timestamp (UTC, ISO-8601), level, msg.

Presença de service, host, environment.

Presença de origem: source.file, source.function, source.line.

Correlação: correlation_id (distribuído) e request_id (local) quando aplicáveis.

stack_trace somente em erros/exceções.

Níveis e semântica (§7):

INFO para início/fim de operações e passos relevantes (sem PII).

WARN para anomalias que não interrompem o fluxo.

ERROR para falhas, timeouts, exceções, 5xx.

DEBUG fora de produção (ou sob sampling/rate limit documentado).

Mensagens claras e acionáveis (o que aconteceu + próximo passo).

Jornada e rastreabilidade (§9):

Marcadores de fase: start → validate → call_X → persist → end.

Medições de latência por etapa (ex.: duration_ms).

Encadeamento entre serviços: log de entrada e saída com o mesmo correlation_id.

Correlação e propagação (§8):

Geração/propagação de correlation_id por HTTP header (X-Correlation-Id), gRPC metadata ou atributos de mensagem (fila).

Middlewares/filtros ativos para injetar e extrair IDs (por linguagem/framework).

request_id renovado a cada request/job; correlation_id preservado entre hops.

Segurança, privacidade e LGPD (§10):

Sem PII/segredos em msg ou campos (usar mascaramento/hash quando inevitável).

Política de retenção atendida (ver §13.3).

Tamanho de log sob limite definido; truncamento seguro de payloads extensos.

Denylist/regex para chaves sensíveis (ex.: password, token, card, cpf).

Operação e volume (§4/§10):

LOG_LEVEL configurado por ambiente (prod: ERROR/WARN, staging: INFO, dev: DEBUG).

Sampling/rate limiting documentado quando houver alto throughput.

Saída para stdout (12-factor), sem prints soltos (console.log/print) fora do Logify.

Governança:

App mapeada na Planilha de controle (LINK) (app → responsável).

Tech Lead revisou a Planilha de controle (LINK) e confirmou a responsabilidade correta.

Engenharia não implementou: apenas orientou quando solicitado.

Critério de Aceite (DoD): PR aprovado pelo Tech Lead com Checklist 13.1 100% OK e Planilha de controle (LINK) atualizada.

13.2. Linters e testes de logging (quando aplicável)

Objetivo: impedir regressões de formato/privacidade e garantir que a instrumentação mínima exista.

Linters / CI (exemplos):

Ban de prints soltos: regra que falha o build se houver console.log, print, System.out.println, echo fora do Logify.

Denylist de PII: verificação estática para strings-chave (password, secret, token, cpf, email, etc.).

Guardas de configuração: checar no CI se LOG_LEVEL não está hardcoded e é lido de variável de ambiente.

Tamanho de payload: regra para truncar/limitar campos de request/response (quando serializados).

Testes automatizados (sugestões práticas por linguagem):

Validação de esquema JSON do log (1 amostra por cenário):

Node/TS: ajv (JSON Schema).

Java: Jackson + JSONAssert.

Python: jsonschema.

PHP: justinrainbow/json-schema ou asserções customizadas.
-> Valide presença e tipos de: timestamp, level, msg, service, environment, source, correlation_id, request_id, stack_trace (somente em erro).

Teste de jornada (e2e/integração): ao fazer uma request de exemplo, capturar os logs e assegurar que existem pelo menos: start, validate, call_X, persist, end com mesmo correlation_id e latências.

Teste de propagação: chamada A→B deve preservar X-Correlation-Id; consumidores de fila devem copiar o atributo de mensagem para correlation_id do Logify.

Teste de ERROR: lançar exceção simulada e validar que stack_trace veio preenchido e sem dados sensíveis.

Teste de volume (opcional em serviços críticos): simular N req/s e verificar amostragem e rate limit de DEBUG (não contaminar INFO/ERROR).

Teste de privacidade: rodar regex sobre o JSON do log para garantir ausência de PII/segredos; quando aplicável, verificar hash/mascara de identificadores.

Exemplos de asserções úteis (pseudo):

assert log.level in {"INFO","WARN","ERROR","DEBUG"}

assert log.correlation_id (não-vazio)

if level=="ERROR": assert log.stack_trace

assert not containsPII(log) (denylist)

assert log.source.file and log.source.line

13.3. Política de retenção e privacidade (alto nível)

Propósito: minimizar risco e custo, mantendo capacidade de diagnóstico.

Retenção (hot/warm/cold):

Hot (consulta rápida): até 30 dias para operação diária e incidentes recentes.

Warm/Cold (opcional): retenções maiores apenas para exigência regulatória/forense, em storage de menor custo, com acesso controlado.

Expurgo automático: implementar rotação/expurgo alinhado à política; exceções devem ser justificadas e aprovadas.

Princípios de privacidade (LGPD):

Minimização: só logue o necessário para operar/investigar.

PII/segredos: não logar; quando inevitável, aplique mascaramento ou hash irreversível e mantenha o dado bruto fora dos logs.

Base legal e finalidade: logs devem ter finalidade operacional/segurança claramente definida.

Acesso e trilha: restrição por papel (least privilege) e auditoria de acesso a logs sensíveis.

Direitos do titular: quando tecnicamente aplicável, prever mecanismos para anonimização e expurgo de registros correlacionáveis.

Criptografia: em trânsito (TLS) e em repouso conforme política da plataforma.

Boas práticas operacionais:

Pontos de controle: revisões trimestrais dos dashboards/consultas mais usados e do custo de ingestão; ajuste de sampling/níveis se necessário.

Separação por ambiente: environment correto em todos os logs; nunca misturar prod/staging.

Catálogo de serviços: manter service padronizado (ex.: checkout-api, auth-worker) e Planilha de controle (LINK) atualizada.

Incidentes: para RCA, anexar consultas/dashboards/trechos de log relevantes ao post-mortem, com correlation_id de referência.

Observações finais

Times: donos de implementar e manter a instrumentação em conformidade.

Tech Leads: revisam periodicamente a Planilha de controle (LINK) e cobram o Checklist 13.1 nos PRs.

Engenharia: orienta (templates, exemplos, libs), não implementa.

14. Operação e troubleshooting

Objetivo: dar um kit de sobrevivência para incidentes usando Tsuru (nível de log sob demanda), Google Cloud Logging (busca/análise) e Grafana (dashboards via métricas/Logs-based Metrics). Tudo baseado no formato padronizado da Logify (timestamp, level, msg, service, environment, correlation_id, request_id, user_id, source.*, stack_trace).

14.1. Consultas rápidas para incidentes (GCP Logging)

Use o Query Builder ou “Consulta avançada” do Cloud Logging. Todos os exemplos assumem logs JSON da Logify (campo jsonPayload.*).

Jornada por correlation_id (ponta-a-ponta)

jsonPayload.correlation_id="c-123" 
labels."k8s-pod/app"= "orders-service" OR jsonPayload.service="orders-service"
timestamp >= "NOW() - 1H"


Erros recentes por serviço (produção)

jsonPayload.level="ERROR"
jsonPayload.environment="production"
jsonPayload.service="orders-service"
timestamp >= "NOW() - 15M"


Timeouts / falhas em chamadas externas

jsonPayload.msg="outbound.http"
jsonPayload.environment="production"
(jsonPayload.status>=500 OR jsonPayload.timeout_ms>0)
timestamp >= "NOW() - 30M"


Requests lentas por rota (padrão)

jsonPayload.msg="request.end"
jsonPayload.environment="production"
jsonPayload.service="checkout-service"
jsonPayload.latency_ms>1000
timestamp >= "NOW() - 30M"


DLQ / mensagens abandonadas

jsonPayload.msg="mq.dlq"
jsonPayload.environment="production"
timestamp >= "NOW() - 2H"


Validações problemáticas (sem quebrar fluxo)

jsonPayload.msg="validate.warn"
jsonPayload.environment="production"
timestamp >= "NOW() - 1H"


Erro com pilha (dedupe por hash se aplicável)

jsonPayload.level="ERROR"
jsonPayload.stack_trace:*
jsonPayload.environment="production"
timestamp >= "NOW() - 1H"


Dicas

Prefira path_template (ex.: /orders/:id) para reduzir cardinalidade.

Combine service + environment + msg para buscas rápidas.

Durante incidentes, sempre comece pelo correlation_id do caso.

14.2. Padrões de alerta baseados em logs (visão geral)

Mesmo sem Loki, dá para alertar no Cloud Logging criando Logs-based Metrics (contadores/gauges) e alertas no Cloud Monitoring. Essas métricas também alimentam Grafana (datasource: Google Cloud Monitoring).

Métricas sugeridas (Logs-based Metrics)

error_rate_by_service: contagem de eventos com level="ERROR" agrupado por service.

warn_rate_by_service: level="WARN" (detectar degradação).

slow_request_count: msg="request.end" com latency_ms > X por service + path_template.

outbound_error_count: msg="outbound.http" com status>=500 ou timeout_ms>0.

dlq_count: msg="mq.dlq" por service/topic.

auth_failure_count: msg="auth.failure" por client/app.

Regras de alerta (exemplos)

Erro em pico: error_rate_by_service > N/min por 5 min OU ERROR/WARN > baseline + 3σ.

Lentidão: slow_request_count > N/min por 10 min em rota crítica.

Dependência instável: outbound_error_count > X/min por 5 min para target.service=inventory.

Fila degradada: dlq_count > 0 por 5 min (qualquer DLQ em prod notifica).

Autenticação: auth_failure_count cresce > Y/min por 10 min (pode indicar provedor fora).

Boas práticas

Use janelas de suavização (5 - 10 min) e histerese para evitar flapes.

Alerte por serviço + ambiente; adicione rota apenas para endpoints SLO.

Notifique on-call do responsável da Planilha de controle (LINK). Engenharia não faz a triagem pelo time.

14.3. Playbook de investigação (fluxo sugerido)

Passo a passo opinado para reduzir MTTR sem perder o controle de volume.

Confirmar gatilho

Qual alerta disparou? (erro, lentidão, DLQ, auth, dependência)

Escopo: service, environment, rota/integração afetada, início do problema.

Aumentar o sinal (Tsuru) - sob demanda e temporário

Ver nível atual:

tsuru env-get -a <app> LOG_LEVEL


Elevar para WARN (mais seguro) ou INFO/DEBUG (janela curta!):

tsuru env-set -a <app> LOG_LEVEL=warn
# ou
tsuru env-set -a <app> LOG_LEVEL=info
tsuru env-set -a <app> LOG_LEVEL=debug


Planeje o rollback e registre no ticket.

Reverter ao fim:

tsuru env-unset -a <app> LOG_LEVEL


Pegar um caso concreto (ID)

Colete um correlation_id afetado (do alerta, do header do cliente, da DLQ, etc.).

Rode a consulta “Jornada por correlation_id” (14.1/1).

Mapear a linha do tempo

request.start → validate.* → outbound.* → db.* → request.end.

Procure lacunas de tempo e pontos com WARN/ERROR.

Verificar dependências

Use a consulta “Timeouts / falhas outbound” (14.1/3) por target.service.

Se externo, checar status do parceiro; se interno, ver outros serviços com o mesmo correlation_id.

Persistência e filas

db.write/read lentas/fracassadas? (latency_ms, locks, deadlocks).

mq.dlq/mq.consume com attempt alto? Ver políticas de backoff e backlog.

Erros repetidos (dedupe)

Filtrar ERROR com stack_trace. Se houver stack_hash, agregue por hash e janela.

Priorize primeira ocorrência e mudanças de padrão.

Mitigações rápidas

Ativar fallback/feature flag de degradação se existir.

Reduzir taxa de retries se saturando dependência.

Aumentar sampling de DEBUG por correlation_id/rota (em vez de DEBUG global).

Confirmar recuperação

Queda em error_rate_by_service e slow_request_count nas métricas.

Volume normal de mq.dlq → zero.

Reverter LOG_LEVEL e encerrar

tsuru env-unset -a <app> LOG_LEVEL

Valide nos dashboards. Registre o horário do rollback no ticket.

10) Pós-incidente (curto)

Abrir action items: bugfix, timeouts/retries/circuit breaker, cobertura de logs nos pontos faltantes.

Atualizar dashboard do Grafana e regras de alerta (thresholds e filtros).

Reforçar o checklist de padronização no PR (campos mínimos, msg padronizada, níveis corretos).

Grafana (sem Loki, hoje)

Use o datasource “Google Cloud Monitoring” e plote as Logs-based Metrics:

Painel “Saúde por serviço”: error_rate_by_service e warn_rate_by_service (stacked, 1h).

Painel “Lentidão por rota”: % de requests > X ms por service + path_template.

Painel “Dependências”: outbound_error_count por target.service.

Painel “Filas”: dlq_count e taxa de reentregas.

Anotações: marque janelas de elevação de LOG_LEVEL para correlacionar com picos de volume.

Lembretes de governança

Padronização de logs é responsabilidade do time (padrão definido pela Engenharia).

Engenharia não implementa instrumentação; apenas orienta quando necessário.

Planilha de controle (LINK): Tech Leads devem revisar a relação app/responsável e se alinhar entre si (sem acionar Engenharia).

15. FAQ e decisões de arquitetura

Esta seção consolida respostas rápidas e decisões do padrão. Serve para reduzir dúvidas recorrentes, acelerar troubleshooting e manter a padronização entre times. Reforço: padronização de logs é responsabilidade de cada time (padrão definido pela Engenharia). Engenharia orienta quando necessário; não implementa. Tech Leads devem manter a Planilha de controle (LINK) (app  <->  responsável) atualizada entre si.

15.1. Quando elevar de WARN para ERROR

Eleve para ERROR quando houver:

Falha definitiva após o máximo de tentativas (retry esgotado) ou sem fallback disponível.

Impacto ao usuário/negócio: resposta 5xx, quebra de SLA/SLO da rota, perda de dados, inconsistência de estado.

Risco à segurança/compliance: violação de autorização, token inválido reutilizado, acesso não previsto, corrupção de integridade.

Recorrência/volume anormal: o mesmo evento em alta taxa (ex.: > N/min por serviço/rota) por > Y minutos.

Dependência crítica indisponível sem degradação controlada.

Permaneça em WARN quando:

Condição anômala porém recuperada: timeout com retry bem-sucedido, circuit breaker abrindo e fechando com fallback OK.

4xx esperado por contrato (ex.: validação de entrada retornando 422) - registre INFO/WARN conforme o caso.

Degradação parcial com operação mantida (feature flag, caminho de contingência, resposta incompleta porém documentada).

Antipadrões

“Esconder” erro em WARN para reduzir ruído/custo. Se tem impacto, é ERROR.

Usar INFO para sinalizar falha.

Dica: formalize limites por serviço (N/Y acima) no Playbook de Incidentes: gatilho de severidade = ERROR.

15.2. Quando registrar DEBUG em produção

Pode em produção, desde que:

Motivado por incidente/ticket (ID do incidente no commit/rollout do nível).

Time-boxed: janelas curtas (p.ex. 30 - 60min) com plano de rollback definido.

Escopo restrito:

por correlation_id específico,

por endpoint (path_template),

por feature flag de diagnóstico,

com amostragem (ex.: 5 - 10% dos eventos verbosos).

Sem PII/segredos (aplicar máscara/ocultação).

Sem bloquear a request (emissão assíncrona; queda controlada se o sink falhar).

Como habilitar (Tsuru)

# elevar temporariamente
tsuru env-set -a <app> LOG_LEVEL=debug
# rebaixar ao final da janela
tsuru env-unset -a <app> LOG_LEVEL   # volta ao padrão (ERROR ou até WARN)


Registre no ticket quando elevou/baixou. Em ambientes compartilhados, prefira INFO e DEBUG direcionado.

15.3. Como lidar com PII e tokens

Princípios (LGPD/segurança)

Minimização: logue só o necessário para operar/investigar.

Allowlist > Denylist: defina campos permitidos (IDs internos como user_id, order_id) e bloqueie o resto por padrão.

Nunca logar segredos: senhas, tokens/JWT, API keys, segredos de configuração, dados de pagamento.

Mascaramento obrigatório quando um fragmento é útil (ex.: email: j***@dominio.com, cpf: ***.***.***-**, card_last4).

Hash seguro (p.ex. SHA-256 com salt por ambiente) apenas para correlação/dedupe quando precisar comparar valores sensíveis sem expô-los (ex.: ip_hash).

Headers sensíveis: remova/redija (Authorization, Set-Cookie, X-Api-Key).

JWT: não logar. Se imprescindível para diagnóstico, logue apenas kid e claims não sensíveis (ex.: iss, aud) já sanitizadas.

Boas práticas de implementação (na Logify e middlewares)

Redatores/mascaradores centralizados (hook de saída de log).

Campos padronizados: user_id (ID interno), ip_hash (quando necessário), nunca e-mail/nome/CPF puros.

Testes unitários para garantir que payloads e headers proibidos nunca chegam ao sink de logs.

15.4. Decisões e trade-offs conhecidos

Formato e biblioteca

Decisão: logs estruturados em JSON via Logify em todas as linguagens (Java/Node/TS/Python/PHP).
Trade-off: pequena sobrecarga para coletar source.*; ganho enorme de correlação e buscas.

Correlação

Decisão: correlation_id ponta-a-ponta (HTTP header X-Correlation-Id, metadata gRPC, atributos de mensagem). request_id é local ao serviço.
Trade-off: dois IDs para propagar, mas investigações ficam muito mais rápidas (isolando retries por request_id).

Níveis por ambiente

Decisão: produção opera em ERROR (ou até WARN em serviços críticos), elevação pontual e dirigida (INFO/DEBUG) conforme §15.2.
Trade-off: menos ruído/custo diário vs. mais passos quando precisar detalhar (mitigado por elevação rápida via env var).

Volume e custo

Decisão: amostragem, rate limiting por chave (serviço+rota+status), deduplicação por stack_hash em janelas.
Trade-off: pode-se perder alguns detalhes verbosos; mantém o sinal útil sob alto RPS.

Payloads

Decisão: estruturado > texto livre; evitar payloads completos; usar *_template (rota/chave) para reduzir cardinalidade.
Trade-off: menos “história” literal, mais chaves consultáveis (melhor pra dashboards e alertas).

Observabilidade integrada

Decisão: logs para o que aconteceu; métricas para quão frequentemente/quão rápido; traces para cadeia de latências.
Trade-off: nem tudo vira log; eventos de domínio e marcadores do journey (start/validate/call_X/persist/end) viram painéis e alertas mais úteis.

Conformidade e governança

Decisão: checklist de PR/DoD obrigatório (campos mínimos, níveis corretos, sem PII, correlação propagada).
Trade-off: disciplina no desenvolvimento; evita incidentes caros depois.

Recados finais (governança)

Responsabilidade: cada time implementa e mantém a padronização; Engenharia não implementa.

Planilha de controle (LINK): Tech Leads devem revisar a relação app  <->  responsável. Divergências são resolvidas entre TLs, sem envolver Engenharia.

Where to start: garantir request journey mínimo (start/validate/call_X/persist/end), propagar correlation_id, e validar consultas/dashboards nos ambientes alvo.

Dúvidas pontuais? Abra um PR na lib Logify ou peça orientação. Para operação diária, siga os checklists e os limites aqui definidos.

16. Anexos

16.1. Código-fonte por linguagem (links/paths internos)

Repositório da biblioteca (mono-repo): gitlab.globoi.com/editora-globo/devops/logify
Observação: os serviços de cada squad devem importar/embutir a lib ou copiar o wrapper local mantendo o modelo canônico de campos.

16.1.1. Python

Path sugerido da lib: logify/python/logify.py

Exemplo de uso em app: apps/<app-name>/src/logs/logify.py (se optarem por copiar wrapper)

Pontos de integração: middleware (Flask/FastAPI/Django), logging.Filter/Adapter para injetar IDs.

16.1.2. Java

Path sugerido da lib: logify/java/src/main/java/br/com/<org>/logify/UnifiedLogger.java

Exemplo de uso em app: services/<app-name>/src/main/java/.../logging/UnifiedLogger.java

Pontos de integração: Servlet/Spring Filter/HandlerInterceptor, captura de stack no catch.

16.1.3. Node.js

Path sugerido da lib: logify/node/Logify.js

Exemplo de uso em app: apps/<app-name>/src/logs/Logify.js

Pontos de integração: middlewares Express/Nest; wrapper de HTTP client e produtor/consumidor de filas.

16.1.4. PHP

Path sugerido da lib: logify/php/Logify.php

Exemplo de uso em app: apps/<app-name>/app/Logging/Logify.php

Pontos de integração: PSR-15 middleware, processors PSR-3 para anexar contexto.

16.1.5. TypeScript

Path sugerido da lib: logify/typescript/src/Logify.ts

Exemplo de uso em app: apps/<app-name>/src/logs/Logify.ts

Pontos de integração: AsyncLocalStorage p/ contexto de request; interceptors Nest/Express.

Importante: manter os campos mínimos em todos os eventos: timestamp, level, msg, service, host, environment, correlation_id, request_id, user_id, source.{file,function,line}, stack_trace (somente em erro).

16.2. Exemplos de mensagens (por nível)

Use mensagens padronizadas no campo msg para habilitar consultas e dashboards reutilizáveis.

INFO (operacional relevante)

{
  "msg": "request.start",
  "service": "orders-api",
  "environment": "production",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "user_id": 42,
  "method": "GET",
  "path_template": "/orders/:id"
}


{
  "msg": "outbound.http",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "target": "inventory-api",
  "method": "GET",
  "path_template": "/inventory/:id",
  "status": 200,
  "latency_ms": 87,
  "attempt": 1
}


{
  "msg": "db.write",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "operation": "INSERT",
  "resource": "orders",
  "rows": 1,
  "latency_ms": 12
}


WARN (anormal, recuperado/degradado)

{
  "msg": "validate.warn",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "violations": ["quantity.out_of_range"],
  "fallback": true
}


{
  "msg": "outbound.http",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "target": "payment-api",
  "method": "POST",
  "path_template": "/payments",
  "status": 429,
  "latency_ms": 520,
  "retry_scheduled": true
}


ERROR (falha definitiva/5xx)

{
  "msg": "operation.error",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "error.class": "DeadlockDetected",
  "error.msg": "deadlock on orders table",
  "stack_trace": "StackTrace: ...",
  "entity": "order",
  "order_id": "o-123"
}


DEBUG (diagnóstico pontual; desligado por padrão em prod)

{
  "msg": "debug.payload.sampled",
  "service": "orders-api",
  "correlation_id": "c-0f2a...",
  "request_id": "r-9b1c...",
  "sampled": true,
  "hint": "enabled via LOG_LEVEL=debug for correlation_id=c-0f2a..."
}


16.3. Exemplos de configuração no Tsuru (env vars)

Regra geral de produção: operar em ERROR (ou WARN para serviços críticos) e elevar temporariamente quando necessário. Evitar DEBUG contínuo.

Ver valor atual:

tsuru env-get -a <app> LOG_LEVEL

Definir nível (válidos: error, warn, info, debug  -  case-insensitive):

tsuru env-set -a <app> LOG_LEVEL=warn

Remover (volta ao padrão de apenas erros):

tsuru env-unset -a <app> LOG_LEVEL

Definir ambiente lógico exibido no campo environment:

tsuru env-set -a <app> ENV=production

Dicas operacionais

Registre no ticket/incidente quando/por que o nível foi alterado e planeje o rollback.

Prefira elevar nível por janela curta e escopo restrito (filtrar por correlation_id/rota na análise).

Reinício/rollout conforme seu pipeline de deploy (se aplicável).

16.4. Modelos de query para correlação (receitas)

Stack alvo agora: Google Cloud Logging (Logs Explorer).
Use os campos padronizados (correlation_id, request_id, service, environment, msg, status, latency_ms, etc.).

Jornada completa por correlation_id

jsonPayload.correlation_id="c-0f2a..." AND
jsonPayload.environment="production"

No Logs Explorer, ordene por timestamp para ver o passo a passo ponta-a-ponta.

Filtrar por serviço/rota e ver lentas

jsonPayload.service="orders-api" AND
jsonPayload.environment="production" AND
jsonPayload.msg="outbound.http" AND
jsonPayload.path_template="/inventory/:id" AND
jsonPayload.latency_ms>500

Erros em chamadas externas (5xx/timeouts)

jsonPayload.msg="outbound.http" AND
jsonPayload.environment="production" AND
(jsonPayload.status>=500 OR textPayload:("timeout" OR "ETIMEDOUT"))

Dead-letter (DLQ) de mensageria

jsonPayload.msg="mq.dlq" AND
jsonPayload.environment="production"

Validações em WARN

jsonPayload.msg="validate.warn" AND
jsonPayload.environment="production"

Início/fim de request (para medir totals rapidamente)

jsonPayload.service="orders-api" AND
jsonPayload.environment="production" AND
(jsonPayload.msg="request.start" OR jsonPayload.msg="request.end")

Grafana:

Use painéis com dados do Google Cloud (Cloud Monitoring/Logs Explorer datasource, quando disponível) ou crie logs-based metrics no GCP (ex.: error_rate, p95_latency, timeouts) e consuma no Grafana.

Exemplos de métricas baseadas em logs:

error_rate: contagem de jsonPayload.level="ERROR" por service/path_template.

warn_rate: contagem de jsonPayload.level="WARN" (throttling, retries).

latency_ms_p95: distribuição de jsonPayload.latency_ms para outbound.http/request.end.

Painéis úteis: Erro por serviço (stacked), P95/P99 de request.end por rota, TOP endpoints lentos, Retries/429 por dependência.

Notas finais (governança e responsabilidade)

Padronização é responsabilidade de cada time manter e é um padrão definido pela Engenharia.

A Engenharia não implementa nos times; orienta quando necessário.

Planilha de controle (LINK) (app/responsável) deve ser revisada pelos Tech Leads; alinhem divergências entre TLs (sem acionar Engenharia).

