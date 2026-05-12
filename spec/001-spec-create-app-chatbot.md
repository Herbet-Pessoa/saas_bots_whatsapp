## 1) Contexto do App e Objetivo
- Produto: SaaS No-Code para criação e gestão de chatbots de WhatsApp.

- Público-alvo: Usuários leigos (donos de pequenos negócios, gestores de marketing).

- Objetivo: Permitir que qualquer pessoa conecte um número de WhatsApp (via API Oficial da Meta) e desenhe fluxos de atendimento automatizados, com transbordo humano e inteligência artificial.

### Planos (Draft Inicial):

- Free: Limite de 1 bot ativo, 1 instância de WhatsApp e sem integração com IA.

- Premium: Múltiplas instâncias, integração com LLMs (OpenAI/Gemini/Claude), dashboards de estatísticas avançados e remoção de branding.

### Requisitos Mínimos

- IDs: Sempre no formato UUID (v4).

- Consistência: Toda ação de fluxo deve ser processada em < 500ms para evitar latência no WhatsApp.

- Multi-tenancy: Isolamento total de dados entre usuários via Row Level Security (RLS) no Supabase.

## 2) Tech Stack & Coding Guideline
2.1 Tecnologias
- Backend: NestJS (v10.x) + TypeScript.

- Banco de Dados: Supabase (PostgreSQL).

- Realtime/Auth: Supabase Auth & Realtime.

- Mensageria: BullMQ + Redis (para processamento de filas de webhooks).

- Integração: WhatsApp Cloud API (Meta).

- IA: Wrapper modular (OpenAI / Gemini / Claude).

### 2.2 Padrões de Código

- Arquitetura: Modular (padrão NestJS: Modules, Controllers, Services).

- Paradigma: Funcional para lógica de negócio; Orientado a Objetos para estrutura de módulos e injeção de dependência.

- Documentação: Comentários explicativos para lógica complexa (o "porquê").

- Segurança: Uso rigoroso de RLS (Row Level Security) no Supabase para garantir o isolamento entre tenants (usuários).

- Nomenclatura:

    - Verbos para ações: sendMessage, validateInstance, processFlow.

    - Handlers de Webhook: handleIncomingMessage, handleDeliveryStatus.

    - Booleanos: isActive, isPremium, hasAiEnabled.

## 3) Arquitetura e Organização de Diretórios

### 3.1 Estrutura de Diretórios (Obrigatória - Backend NestJS)

Plaintext
project/
├── src/
│   ├── common/              # Decorators, Filters, Guards, Interceptors (Global)
│   ├── modules/
│   │   ├── auth/            # Integração com Supabase Auth & RLS
│   │   ├── whatsapp/        # Webhooks, Envio de Mensagens, Gestão de API da Meta
│   │   ├── flows/           # Engine do Chatbot (State Machine) e Builder
│   │   ├── ia/              # Integração com LLMs (OpenAI/Gemini/Anthropic)
│   │   ├── billing/         # Gestão de Planos e Assinaturas (Stripe)
│   │   └── dashboard/       # Estatísticas e Métricas de Atendimento
│   ├── database/            # Migrations, Seeds e Esquemas (SQL/Drizzle se aplicável)
│   ├── app.module.ts        # Módulo raiz
│   └── main.ts              # Entry point
├── docker/                  # Configurações de Redis e instâncias locais
├── .env                     # Variáveis de ambiente
└── test/                    # Testes E2E e Unitários

### 3.2 Responsabilidades dos Módulos Principais

- whatsapp/: Recebe o POST do webhook da Meta, valida o token, normaliza o JSON da mensagem e joga para a fila do BullMQ.

- flows/ (Engine): O "Cérebro". Lê o estado atual da conversa, consulta o próximo nó do fluxo desenhado pelo usuário no banco de dados e decide a resposta.

- ia/: Fornece uma interface única. O sistema não deve saber se usa OpenAI ou Gemini, apenas envia o contexto e recebe o texto.

- auth/: Garante que o Usuário A não consiga ver os fluxos ou mensagens do Usuário B (Multi-tenancy).

## 4) UI/UX — Especificação (SaaS Dashboard)

### 4.1 Módulos Principais

- Dashboard: Estatísticas gerais de mensagens (enviadas/recebidas) e uso.

- Manager de Instâncias: Local para o usuário configurar Phone ID e Access Token.

- Flow Builder: Interface visual para conectar "Nós" (Mensagem, Condição, IA, Transbordo).

- Live Chat: Painel em tempo real para intervenção humana (via Supabase Realtime).

### 4.2 Estados da UI

- Empty State: Guia de "Primeiros Passos" para conectar o WhatsApp.

- Loading: Spinners durante a validação de tokens da Meta.

- Erro: Logs amigáveis para o usuário leigo (ex: "Sua chave do WhatsApp expirou").

### 4.3 Interface Principal

- Side Panel (Navegação):

- Instâncias (Conexão WhatsApp).

- Bot Builder (Onde o usuário desenha o fluxo).

- Live Chat (Conversas em tempo real).

- Dashboards (Estatísticas).

- Configurações/Billing.

### 4.4 Bot Builder (No-Code)

- Canvas Visual: Interface drag-and-drop para ligar blocos de mensagem.

- Blocos:

    - Mensagem de Texto (com suporte a variáveis {{nome}}).

    - Opções/Botões.

    - Captura de Dados (ex: "Peça o e-mail do cliente").

    - Transbordo para Humano.

    - Bloco de IA (Prompt inteligente).

### 4.3 Live Chat

- Tecnologia: Supabase Realtime.

- Funcionalidade: Quando um humano assume a conversa, o flows/ deve ser pausado para aquela conversationId. O humano deve ter acesso a todo o chat de antes dele assumir a conversa. O humano deve ser identificado pelo nome nas mensagens quando essas tiverem sido enviadas por ele.

## 5) Funcionamento das Features (Passo a Passo)

- Feature 01: Conexão de Instância (RF01)
Usuário insere Phone Number ID, Permanent Access Token da Meta e chave da IA.

Backend valida o token via requisição GET para a API da Meta.(whatsapp.service faz uma chamada de teste para validar.)

Se válido, salva criptografado no Supabase e ativa o Webhook.

api.js (ou controller) registra os dados no banco associados ao userId.

Sistema gera a URL de Webhook exclusiva para aquele usuário.

- Feature 02: O Motor de Fluxos (RF02)
Recebimento do Webhook (POST). Webhook recebe mensagem -> Fila (Redis).

Worker processa:

Engine identifica o sender_id e recupera o estado atual no Supabase.

Verifica se há conversa ativa no banco.

Se não houver, inicia pelo nó "Start".

Se houver, busca o currentNodeId.

Interpretador JSON define a próxima ação baseada no "Nó" do fluxo.

Envio da resposta via BullMQ para garantir que não haja bloqueio de I/O.

Avalia a resposta do usuário (se clicou em botão ou enviou texto).

Envia resposta via WhatsApp API.

Atualiza o estado da conversa no Supabase.

- Feature 03: Transbordo Humano (RF03)
Se o fluxo chegar em um nó "Atendimento Humano":

Altera status da conversa para pending_human.

Supabase Realtime notifica o Dashboard do atendente.

Interrompe o processamento automático da Flow Engine. Bot é silenciado até o ticket ser "Resolvido".

## 6) Modelo de Dados (Supabase/PostgreSQL)

### 6.1 Tabelas Principais

- profiles: id (UUID), email, plan_type, meta_access_token.

- instances: Configurações de cada número de WhatsApp conectado: id, user_id, phone_number_id, status.

- flows: Armazena o JSON representativo do desenho feito no builder: id, user_id, name, definition (JSONB).

- conversations: Estado atual de cada chat (remetente, nó atual do fluxo, status): id, instance_id, customer_number, current_state_id, last_message, atendente.

- messages: Histórico de mensagens enviadas e recebidas (para o Live Chat).

## 7) Critérios de Aceite (CA)

- CA-001: O sistema deve validar a assinatura do webhook da Meta (X-Hub-Signature) antes de permitir a criação de fluxos, por segurança.

- CA-002: Se o banco de dados cair, as mensagens na fila do Redis devem ser persistidas para reprocessamento.

- CA-003: O tempo de resposta entre o Webhook e a lógica da Engine não deve exceder 500ms.

- CA-004: O transbordo humano deve ser instantâneo (visto no dashboard sem refresh).

- CA-005: O limite de instâncias deve ser bloqueado via RLS/Middleware conforme o plano do usuário.

- CA-006: Usuários do plano Free não podem acessar nós de integração com IA

- CA-007: O sistema deve receber e fazer uso da chave do usuário para consumo das funcionalidades de IA.

- CA-008: Todas as mensagens enviadas/recebidas devem ser logadas para o Dashboard de Estatísticas (RF04).


## 8) Contrato da API (api.js / Integration Layer)

- Mesmo sendo um backend NestJS, as chamadas internas seguem contratos rigorosos:

- Instâncias:

    registerInstance(payload): { userId, phoneId, token }

- Fluxos:

    saveFlow(payload): { flowId, jsonDefinition }

- IA:

    processAI(payload): { prompt, context, provider: 'gemini' }

## 9) Tratamento de Robustez e Falhas

- Retentativas: Se a API da Meta falhar (Erro 500), a fila do BullMQ deve tentar o reenvio 3 vezes com backoff exponencial.

- Segurança: Uso de Webhook Verification Token para garantir que apenas a Meta envie dados para o endpoint.

- Escalabilidade: Uso de Redis para gerenciar o estado da sessão, evitando sobrecarga do PostgreSQL em conversas simultâneas.


## 10) Definições Técnicas de Inicialização

- Seed de Banco: Criar tabela de planos padrão.

- Environment:

    SUPABASE_KEY, SUPABASE_URL.

    WHATSAPP_VERIFY_TOKEN.

    REDIS_URL.

- Queue Policy: Máximo de 3 tentativas para processamento de mensagem de bot antes de marcar como erro.