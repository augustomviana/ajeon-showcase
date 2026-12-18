# AJEON — atendimento condominial pelo WhatsApp, com IA que sabe a hora de parar

[English](README.md)

> O código-fonte é privado. Disponível para apresentação técnica sob demanda.

## O problema

Moradores perguntam as mesmas coisas o dia todo: o que diz o regulamento, o que aconteceu com uma reclamação, se alguém pode consertar um
vazamento. O síndico responde do celular, no meio de outras tarefas, e as mensagens urgentes se perdem. O AJEON é uma plataforma multi-condomínio
em que o morador conversa com um assistente no WhatsApp; o assistente responde com base no regulamento do próprio condomínio, registra
ocorrências e passa a conversa ao síndico, com um dossiê pronto, quando não deve decidir sozinho.

## Arquitetura

```mermaid
flowchart TD
    M["Morador (WhatsApp)"] --> W["Gateway de WhatsApp (Evolution API)"]
    W --> H["Webhook: confirma, descarta reentrega, fila por conversa"]
    H --> I["Identifica condomínio e morador"]
    I --> T{"Emergência ou pedido de humano?"}
    T -- "sim (regras em código)" --> E["Escala na hora"]
    T -- "não" --> U["LLM escolhe um comando de um conjunto fechado"]
    U --> C["O código executa o comando"]
    C --> RAG["Busca no regulamento (pgvector) + resposta do LLM"]
    C --> OC["Ocorrências e status (PostgreSQL)"]
    RAG --> S["Score de escalação sobre a mensagem bruta"]
    OC --> S
    S --> V["Redação natural opcional, validada (modo sombra)"]
    V --> R["Resposta ao morador"]
    S -- "score alto" --> E
    E --> D["Painel do síndico: dossiê, rascunho de IA, atualização ao vivo (SSE)"]
    D -- "respostas resolvidas" --> L["Ciclo de aprendizado: síndico aprova novas automações"]
    L --> RAG
```

## Decisões técnicas e o porquê de cada uma

**1. As regras críticas rodam em código, antes de qualquer LLM.** Palavras de emergência (incêndio, inundação, processo) e pedidos explícitos de
humano são reconhecidos por regras e escalam na hora. Não há chamada de modelo, então os piores casos não dependem de uma API estar no ar,
rápida ou se comportando bem.

**2. O LLM escolhe de um cardápio fechado e nunca toca em identificadores.** A etapa de entendimento devolve um comando de um conjunto fixo (listar
ocorrências, consultar status, perguntar o motivo, pedir urgência, regras, fora do escopo). Valores desconhecidos são descartados. Os ids de
condomínio e de morador nunca vêm do modelo, e o resumo do diálogo enviado a ele não contém códigos de protocolo. O código consulta o banco, escolhe a
ocorrência e escala. Isso também limita o que uma injeção de prompt consegue fazer.

**3. Camadas novas de IA começam em modo sombra, por condomínio.** Cada camada (foco da conversa, comandos, redação natural, extração
estruturada, gravidade) tem uma flag de ativo e uma de sombra. Em sombra, a camada roda e o resultado é registrado, mas o morador continua
recebendo o comportamento antigo. É assim que uma camada é medida em tráfego real antes de ter permissão para falar.

**4. O assistente só afirma o que o banco sustenta.** Um validador em código reprova a redação que acrescente código, número, data, status,
quantidade, prazo ou promessa que não esteja no modelo de resposta. "Enviado" nunca vira "recebido": o bot diz que avisou o síndico e que não
consegue ver se ele leu. Em sombra, 407 de 1.478 redações foram reprovadas pelo validador (25% a 28%), e é por isso que a redação natural
ainda não foi ligada.

**5. Escalar é uma pontuação, não um palpite.** Cinco dimensões de 0 a 3 (clareza da intenção, sensibilidade do assunto, sentimento, pedido
explícito de humano, falha da ação anterior) somam no máximo 15. Faixas: 0 a 4 o assistente resolve; 5 a 7 tenta, mas desconfia; 8 a 9 escala
normalmente; 10 a 15 escala como emergência. O score sempre lê a mensagem bruta do morador, para que uma reescrita suavizada não esconda uma
mensagem agressiva.

**6. Uma mensagem por vez em cada conversa, sem processar duas vezes.** Mensagens do mesmo chat são serializadas com lock no Redis e, opcionalmente,
com uma fila que junta rajadas rápidas em um só turno. Ocorrências e mensagens são idempotentes por chave única no id da mensagem do WhatsApp:
uma reentrega do webhook não cria um segundo protocolo nem responde duas vezes.

**7. O LLM é intercambiável.** Uma configuração escolhe Gemini, OpenAI, Anthropic ou um provedor de mentira para testes, e o nome do modelo mora em
um só lugar. As chamadas têm timeout rígido e circuit breaker; se o modelo ficar lento ou cair, o fluxo volta para o roteador por regras em
menos de um segundo.

**8. Isolamento entre condomínios e entre moradores em toda consulta.** Toda leitura e escrita é filtrada pelo id do condomínio extraído do
token verificado, e a busca por protocolo também é filtrada pelo morador. Um protocolo de outra pessoa recebe a mesma resposta de "não encontrei"
que um protocolo inexistente, então não serve para sondar.

**9. Falha segura, e teste contra o banco real.** Qualquer erro no turno responde sem prometer ação e é registrado com contexto. Os testes de
integração rodam em PostgreSQL e Redis reais, porque mocks esconderam um literal de enum inválido que deixou moradores sem resposta.

**10. O síndico controla o que o assistente aprende.** Quando a mesma pergunta é respondida várias vezes pelo síndico, o sistema sugere
transformá-la em resposta automática; nada entra na base de conhecimento sem aprovação.

## Stack

React + Vite + Tailwind, Node.js/Express, PostgreSQL + pgvector, Redis + Bull, gateway de WhatsApp (Evolution API), Gemini (provedor intercambiável), Docker Compose.

## Evidências

- A busca no regulamento usa limiar de similaridade de 0,66, reduzido de 0,70 depois de calibrar com documentos reais. Uma busca híbrida (vetor mais
  cobertura lexical) foi medida e descartada.
- Uma avaliação com moradores simulados, com verificações escritas em código e um juiz de LLM apenas informativo, deu resultados entre 78% e 91% no
  mesmo código ao longo das rodadas. A avaliação foi encerrada sem passar no seu portão estrito e é tratada como ferramenta de regressão, não como certificação.
- As chamadas ao LLM na etapa de entendimento são curtas: timeout de 3,5 segundos e circuit breaker de 60 segundos.

## Screenshots

Adicionar em `docs/screenshots/`, só com dados fictícios:

1. Dashboard do síndico com atualização ao vivo.
2. Fila de escalações com dossiê pronto e rascunho de resposta da IA.
3. Aba de aprovação de moradores (pendentes, ativos, bloqueados, recusados).
4. Tela de auditoria de conversas.
5. Upload de regulamento com status de processamento.
6. Configurações do chatbot (nome do assistente, horário, regras de escalação).
7. Uma conversa de WhatsApp: dúvida de regra respondida e, em seguida, ocorrência registrada.

## Demo

Vídeo: _link a ser adicionado_ (roteiro em [docs/roteiro-video.md](docs/roteiro-video.md)).

## Status

**Operação piloto**, com as camadas mais novas de IA em modo sombra. A redação natural não está ligada, e a camada de gravidade alta está
implementada, mas desligada. Não há cliente pagante documentado.

---

O código-fonte é privado. Disponível para apresentação técnica sob demanda.
