# Especificação Técnica: SaaS WhatsApp Bot Builder (v1.0)

Este documento define os requisitos, arquitetura e padrões técnicos para o desenvolvimento do sistema de automação de WhatsApp voltado para usuários leigos.

---

## 1. Visão Geral do Produto
O objetivo é fornecer uma plataforma No-Code onde usuários possam desenhar fluxos de conversa, integrar Inteligência Artificial (LLMs) e gerenciar atendimentos humanos em tempo real via WhatsApp.

## 2. Stack Tecnológica (The Veteran Stack)
Baseada em performance de I/O e segurança de tipos:

- **Runtime:** Node.js (v20.x ou superior)
- **Backend Framework:** NestJS (v10.x) - Escolhido pela arquitetura modular e suporte nativo a TypeScript.
- **Linguagem:** TypeScript - Garantia de contratos de dados via interfaces e tipos.
- **Banco de Dados & Infra:** Supabase (PostgreSQL) - Gerenciamento de Auth, RLS (Row Level Security) e Realtime.
- **Mensageria/Fila:** BullMQ + Redis - Para processamento assíncrono de Webhooks da Meta.
- **Integração Externa:** WhatsApp Cloud API (Oficial).

## 3. Pré-Requisitos de Desenvolvimento
Antes de iniciar o `npm install`, os seguintes itens devem estar configurados:

### 3.1. Ambiente Local
- [ ] Node.js instalado (v20+).
- [ ] Docker instalado (para rodar instância local de Redis).
- [ ] NestJS CLI instalado (`npm i -g @nestjs/cli`).

### 3.2. Contas e Credenciais
- [ ] **Meta for Developers:** Aplicativo criado com permissão de `whatsapp_business_messaging`.
- [ ] **Supabase Project:** Projeto ativo com as chaves `SUPABASE_URL` e `SUPABASE_ANON_KEY`.
<!-- - [ ] **OpenAI API Key:** (Opcional para o MVP) Para funcionalidades de IA. -->
- **Definir qual a IA vamos utilizar para desenvolvimento** 
---

## 4. Requisitos Funcionais Prioritários (MVP)

### RF01: Gerenciador de Instâncias (Multi-tenant)
O sistema deve permitir que cada usuário conecte seu próprio `Phone ID` e `Access Token` da Meta.
- **Status:** A ser desenvolvido.

### RF02: Flow Engine (Motor de Estados)
Interpretador que recebe um evento de mensagem e decide o próximo nó baseado no JSON de configuração do bot.
- **Requisito Técnico:** Deve processar a resposta em menos de 500ms (I/O não bloqueante).

### RF03: Dashboard de Atendimento (Live Chat) - Modulo a parte 
Interface em tempo real para visualização de conversas ativas.
- **Tecnologia:** Uso de Supabase Realtime para evitar polling no banco.

### RF04: Dashboard de Estatisticas - Modulo a parte 
Interface para acompanhamento de estatisticas relacionadas aos chats e atendimento ao público.

---

## 5. Estrutura de Pastas Sugerida
```text
/src
  /modules
    /auth         # Integração com Supabase Auth
    /whatsapp     # Webhooks e envio de mensagens
    /flows        # Lógica do Builder e Motor de Estados
    /ia           # Wrapper para OpenAI/Anthropic/Gemini
    /billing      # Gestão de assinaturas (ex: Stripe)
    /dashbord     # Dashbords de gestão para os usuários 
  /common         # Filters, Interceptors e Decorators globais
  /database       # Esquemas do Prisma ou Drizzle (se não usar
                    Supabase Client puro)