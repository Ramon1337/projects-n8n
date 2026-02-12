# 📦 Coleção de Workflows n8n

Repositório com automações n8n prontas para uso. Cada workflow pode ser importado diretamente no n8n via **Settings > Import Workflow**.

> **Importante:** Todos os dados sensíveis (API keys, IDs de credenciais, tokens) foram substituídos por placeholders. Antes de usar, substitua cada placeholder pelo seu valor real.

---

## 📑 Índice

1. [Post Automático no LinkedIn](#1--post-automático-no-linkedin)
2. [Embeddings Base RAG via Google Drive](#2--embeddings-base-rag-via-google-drive)
3. [Cálculo de Frete - Melhor Envio](#3--cálculo-de-frete---melhor-envio)
4. [Follow-Up Completo - Kiwify](#4--follow-up-completo---kiwify)
5. [Enviar Multi-Documentos via WhatsApp](#5--enviar-multi-documentos-via-whatsapp)
6. [Web Scraping Inteligente](#6--web-scraping-inteligente)

---

## 1. 📝 Post Automático no LinkedIn

**Arquivo:** `post-automatico-linkedin.json`

### Descrição

Workflow que gera e publica automaticamente um post no LinkedIn todos os dias às 8h da manhã. Utiliza IA para buscar notícias relevantes, redigir o post com tom técnico e visionário, gerar uma imagem personalizada com DALL-E e publicar em uma página de organização no LinkedIn.

### Fluxo Resumido

```
Schedule (8h) → Agente IA (GPT-5 mini) → Validação de Output → Salva Tema no Redis
→ Contador de Posts → Geração de Prompt de Imagem (DeepSeek via OpenRouter) → DALL-E (imagem HD)
→ Publicação no LinkedIn
```

### Nós Principais

| Nó                               | Função                                                                                                    |
| -------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **News** (Schedule Trigger)      | Dispara todos os dias às 8h                                                                               |
| **Ia1** (AI Agent)               | Busca notícias via NewsData API, verifica ineditismo no Redis e redige o post com System Prompt detalhado |
| **noticias** (HTTP Request Tool) | Ferramenta usada pelo agente para buscar notícias                                                         |
| **TemasFeitos** (Redis Tool)     | Ferramenta usada pelo agente para consultar temas já publicados                                           |
| **Structured Output Parser1**    | Garante output estruturado com `content` e `Tema`                                                         |
| **If1**                          | Valida se o output contém frases válidas; caso contrário, reexecuta o agente                              |
| **Redis / Redis1**               | Salva o tema publicado e incrementa contador                                                              |
| **Redis3 → If2**                 | Verifica se já foram feitos mais de 5 posts; se sim, limpa o histórico de temas                           |
| **AI Agent1** (DeepSeek R1)      | Gera o prompt de imagem baseado no tema do post                                                           |
| **Generate an image** (DALL-E)   | Gera imagem HD em estilo natural/corporativo                                                              |
| **Create a post1** (LinkedIn)    | Publica o post na página da organização                                                                   |

### Lógica de Ineditismo

- O agente consulta o Redis antes de escrever para evitar repetição de ângulos
- Após 5 posts, o histórico de temas é limpo automaticamente para renovar o ciclo

### Credenciais Necessárias

| Placeholder                    | Serviço                    | Onde configurar                     |
| ------------------------------ | -------------------------- | ----------------------------------- |
| `SUA_NEWSDATA_API_KEY`         | NewsData.io                | [newsdata.io](https://newsdata.io/) |
| `SEU_OPENAI_CREDENTIAL_ID`     | OpenAI (GPT + DALL-E)      | Credenciais n8n → OpenAI API        |
| `SEU_REDIS_CREDENTIAL_ID`      | Redis                      | Credenciais n8n → Redis             |
| `SEU_LINKEDIN_CREDENTIAL_ID`   | LinkedIn OAuth2            | Credenciais n8n → LinkedIn OAuth2   |
| `SEU_LINKEDIN_ORGANIZATION_ID` | ID da organização LinkedIn | Configurações da página LinkedIn    |
| `SEU_OPENROUTER_CREDENTIAL_ID` | OpenRouter (DeepSeek)      | Credenciais n8n → OpenRouter        |
| `SEU_INSTANCE_ID`              | n8n Instance ID            | Gerado automaticamente              |

### Modelos de IA Utilizados

- **GPT-5 mini** — Redação do post e parsing estruturado
- **DeepSeek R1 0528** (via OpenRouter) — Geração de prompt de imagem
- **DALL-E** (HD, estilo natural) — Geração da imagem do post

---

## 2. 🧠 Embeddings Base RAG via Google Drive

**Arquivo:** `embbedings-base-rag-via-drive.json`

### Descrição

Workflow de ingestão de documentos para construção de uma base de conhecimento vetorial (RAG). Faz download de um documento do Google Drive, divide o texto em chunks, gera embeddings via OpenAI e armazena no Supabase Vector Store.

### Fluxo Resumido

```
Trigger Manual → Download Google Drive → Supabase Vector Store (insert)
                                              ├── Embeddings OpenAI
                                              └── Default Data Loader → Recursive Text Splitter
```

### Nós Principais

| Nó                                    | Função                                              |
| ------------------------------------- | --------------------------------------------------- |
| **When clicking 'Execute workflow'**  | Trigger manual para iniciar a ingestão              |
| **Download file** (Google Drive)      | Baixa o documento (formato binário)                 |
| **Supabase Vector Store**             | Insere os embeddings na tabela `documents`          |
| **Embeddings OpenAI**                 | Gera vetores de embedding para cada chunk           |
| **Default Data Loader**               | Carrega os dados binários do documento              |
| **Recursive Character Text Splitter** | Divide o documento em chunks menores para embedding |

### Credenciais Necessárias

| Placeholder                      | Serviço                         |
| -------------------------------- | ------------------------------- |
| `SEU_GOOGLE_DRIVE_FILE_ID`       | ID do documento no Google Drive |
| `SEU_GOOGLE_DRIVE_CREDENTIAL_ID` | Google Drive OAuth2             |
| `SEU_SUPABASE_CREDENTIAL_ID`     | Supabase API                    |
| `SEU_OPENAI_CREDENTIAL_ID`       | OpenAI API (Embeddings)         |
| `SEU_INSTANCE_ID`                | n8n Instance ID                 |

### Pré-requisitos

- Tabela `documents` criada no Supabase com suporte a `pgvector`
- Documento de texto disponível no Google Drive

---

## 3. 🚚 Cálculo de Frete - Melhor Envio

**Arquivo:** `fluxo-calculo-frete-melhor-envio.json`

### Descrição

Sub-workflow que recebe um CEP de destino, calcula o frete via API do Melhor Envio e retorna uma mensagem formatada para WhatsApp com as melhores opções (mais barata e mais rápida). Ideal para integrar com chatbots de e-commerce.

### Fluxo Resumido

```
Execute Workflow Trigger → Normalizar Entrada (Code) → HTTP Request (Melhor Envio API)
→ Agrupar Cotações (Code) → AI Agent (GPT-5 mini) → Output Estruturado (JSON)
```

### Nós Principais

| Nó                                | Função                                                              |
| --------------------------------- | ------------------------------------------------------------------- |
| **Execute Workflow Trigger**      | Recebe dados de outro workflow (CEP, produtos)                      |
| **Normalizar Entrada** (Code)     | Valida e normaliza input (aceita string ou objeto)                  |
| **HTTP Request - Calcular Frete** | Chama `melhorenvio.com.br/api/v2/me/shipment/calculate`             |
| **Code in JavaScript**            | Agrupa todas as 14 cotações em um único item                        |
| **AI Agent** (GPT-5 mini)         | Formata cotações em mensagem para WhatsApp                          |
| **Structured Output Parser**      | Retorna JSON com `mensagem_formatada`, `mais_barata`, `mais_rapida` |

### Formato de Entrada Esperado

```json
{
  "to": { "postal_code": "01001000" },
  "from": { "postal_code": "13334070" },
  "products": [
    {
      "id": "1",
      "width": 20,
      "height": 10,
      "length": 8,
      "weight": 0.3,
      "insurance_value": 500,
      "quantity": 1
    }
  ]
}
```

### Formato de Saída

```json
{
  "mensagem_formatada": "📦 *Opções de frete disponíveis:* ...",
  "tem_opcoes_validas": true,
  "total_opcoes": 4,
  "mais_barata": { "transportadora": "...", "preco": 15.9, "prazo_max": 8 },
  "mais_rapida": { "transportadora": "...", "preco": 29.9, "prazo_max": 3 }
}
```

### Credenciais Necessárias

| Placeholder                | Serviço                          |
| -------------------------- | -------------------------------- |
| `SEU_MELHOR_ENVIO_TOKEN`   | Token Bearer do Melhor Envio     |
| `SEU_CEP_ORIGEM`           | CEP de origem padrão (remetente) |
| `SEU_OPENAI_CREDENTIAL_ID` | OpenAI API (GPT-5 mini)          |
| `SEU_INSTANCE_ID`          | n8n Instance ID                  |

---

## 4. 🛒 Follow-Up Completo - Kiwify

**Arquivo:** `fluxo-completo-follow-up-kiwify.json`

### Descrição

Automação completa de follow-up para vendas na plataforma Kiwify. Recebe webhooks de eventos de compra e dispara ações personalizadas via WhatsApp (Evolution API) e registra tudo no Google Sheets. Cobre **5 cenários** de evento.

### Fluxo Resumido

```
Webhook (Kiwify) → Edit Fields (normaliza dados) → Wait (5s) → Switch (tipo de evento)
    ├── Pix Gerado       → Sheets + Wait 15min + WhatsApp (follow-up) + Notifica Produtor
    ├── Compra Aprovada   → Sheets + Wait 50s + WhatsApp (boas-vindas) + Notifica Produtor
    ├── Carrinho Abandonado → Sheets + Wait 1min + WhatsApp (recuperação) + Notifica Produtor
    ├── Compra Recusada   → Sheets + Wait 1min + WhatsApp (ajuda) + Notifica Produtor
    └── Reembolso         → Sheets + Wait 50s + WhatsApp (feedback) + Notifica Produtor
```

### Cenários Tratados

#### 1. Pix Gerado (`pix_created`)

- Registra na aba "Pix Gerado" do Google Sheets
- Aguarda 15 minutos
- Envia mensagem de acompanhamento para o cliente
- Notifica o produtor com dados do comprador
- Em caso de erro no envio, notifica o produtor para contato manual

#### 2. Compra Aprovada (`order_approved`)

- Registra na aba "Compra Aprovada" com data de compra e data de envio (+3 dias)
- Aguarda 50 segundos
- Envia mensagem de boas-vindas completa com instruções de acesso
- Notifica o produtor

#### 3. Carrinho Abandonado (`abandoned`)

- Registra na aba "Carrinho Abandonado"
- Aguarda 1 minuto
- Envia mensagem de recuperação com tom empático
- Notifica o produtor

#### 4. Compra Recusada (`order_rejected`)

- Registra na aba "Compra Recusada"
- Aguarda 1 minuto
- Envia mensagem oferecendo ajuda para resolver o pagamento
- Notifica o produtor

#### 5. Reembolso (`order_refunded`)

- Registra na aba "Reembolso"
- Aguarda 50 segundos
- Envia mensagem solicitando feedback
- Notifica o produtor

### Funcionalidades Extras

- **Saudação dinâmica:** Envia "Bom dia", "Boa tarde" ou "Boa noite" com base no horário de Brasília (UTC-3)
- **Tratamento de erros:** Se o WhatsApp falhar, notifica o produtor para contato manual
- **Formatação de valores:** Converte centavos para formato `R$ X,XX`
- **Normalização de telefone:** Remove `+` e caracteres especiais

### Planilha Google Sheets (Abas)

| Aba                 | Colunas                                                                                |
| ------------------- | -------------------------------------------------------------------------------------- |
| Pix Gerado          | Data, Nome, Telefone, E-mail, Produto, Valor                                           |
| Compra Aprovada     | Data da Compra, Data do Envio, Nome, Telefone, E-mail, Produto, Valor, Comissão Kiwify |
| Carrinho Abandonado | Data, Nome, Telefone, E-mail, Produto, Valor                                           |
| Compra Recusada     | Data, Nome, Telefone, E-mail, Produto, Valor                                           |
| Reembolso           | Data, Nome, Telefone, E-mail, Produto, Valor                                           |

### Credenciais Necessárias

| Placeholder                             | Serviço                                          |
| --------------------------------------- | ------------------------------------------------ |
| `SEU_WEBHOOK_ID_1` a `SEU_WEBHOOK_ID_4` | Webhook IDs internos do n8n                      |
| `SEU_GOOGLE_SHEETS_ID`                  | ID da planilha Google Sheets                     |
| `SEU_GOOGLE_SHEETS_CREDENTIAL_ID`       | Google Sheets OAuth2                             |
| `SEU_EVOLUTION_API_CREDENTIAL_ID`       | Evolution API (WhatsApp)                         |
| `SUA_INSTANCIA_EVOLUTION`               | Nome da instância no Evolution API               |
| `SEU_TELEFONE_PRODUTOR`                 | Telefone do produtor (formato: `+5511999999999`) |
| `SEU_INSTANCE_ID`                       | n8n Instance ID                                  |

### Configuração do Webhook Kiwify

1. Acesse o painel Kiwify → Configurações → Webhooks
2. Adicione a URL do webhook gerada pelo n8n: `https://SEU_N8N/webhook/kiwify`
3. Selecione os eventos: `pix_created`, `order_approved`, `order_rejected`, `order_refunded`, `abandoned`

---

## 5. 📎 Enviar Multi-Documentos via WhatsApp

**Arquivo:** `fluxo-enviar-multi-documentos.json`

### Descrição

Sub-workflow que recebe uma query em linguagem natural, classifica o tipo de documento desejado (PDF, imagem ou vídeo) usando IA e envia o arquivo correto via WhatsApp (Evolution API). Ideal para integrar com chatbots de atendimento.

### Fluxo Resumido

```
Execute Workflow Trigger (query, numero, instancia)
→ AI Agent (classificação) → Structured Output Parser → Switch
    ├── #PDF → Enviar documento (PDF via Google Drive)
    ├── #IMG → Enviar imagem (IMG via Google Drive)
    └── #VID → (saída disponível para vídeo)
```

### Nós Principais

| Nó                           | Função                                                 |
| ---------------------------- | ------------------------------------------------------ |
| **enviaDoc** (Trigger)       | Recebe `query`, `numero` (WhatsApp) e `instancia`      |
| **AI Agent** (GPT-5 mini)    | Classifica a query em `#PDF`, `#IMG` ou `#VID`         |
| **Structured Output Parser** | Garante output no formato `{ documento_tipo: "#PDF" }` |
| **Switch**                   | Direciona para o nó correto conforme o tipo            |
| **Enviar documento**         | Envia PDF via Evolution API                            |
| **Enviar imagem**            | Envia imagem via Evolution API                         |

### Formato de Entrada

```json
{
  "query": "Enviar diferencial Casa de EPS Brasil",
  "numero": "5511999999999",
  "instancia": "nome-da-instancia"
}
```

### Classificação por IA

| Tipo   | Quando usar                                           |
| ------ | ----------------------------------------------------- |
| `#PDF` | Documentos textuais, contratos, relatórios, propostas |
| `#IMG` | Fotos, gráficos, QR codes, capturas de tela           |
| `#VID` | Tutoriais, demonstrações, apresentações gravadas      |

### Credenciais Necessárias

| Placeholder                            | Serviço                               |
| -------------------------------------- | ------------------------------------- |
| `[CREDENCIAL DE API OPENAI AQUI]`      | OpenAI API (GPT-5 mini)               |
| `[CREDENCIAL DE API EVOLUTION AQUI]`   | Evolution API (WhatsApp)              |
| `[ID DO ARQUIVO NO GOOGLE DRIVE AQUI]` | ID do arquivo PDF/IMG no Google Drive |

---

## 6. 🌐 Web Scraping Inteligente

**Arquivo:** `webscrap.json`

### Descrição

Sub-workflow que extrai e estrutura dados de qualquer site usando Jina Reader (`r.jina.ai`) e IA. Recebe uma query como trigger, faz scraping do conteúdo do site e retorna dados organizados em formato estruturado semântico.

### Fluxo Resumido

```
Execute Workflow Trigger (query) → AI Agent (extrator de dados)
    ├── GPT-5 mini (LLM)
    └── scraping (HTTP Request Tool via Jina Reader)
```

### Nós Principais

| Nó                                    | Função                                                  |
| ------------------------------------- | ------------------------------------------------------- |
| **When Executed by Another Workflow** | Recebe a query de outro workflow                        |
| **extrator de dados** (AI Agent)      | Agente com System Prompt para extração estruturada      |
| **gpt 5 mini**                        | Modelo de linguagem para análise do conteúdo            |
| **scraping** (HTTP Request Tool)      | Usa `r.jina.ai` para obter conteúdo renderizado do site |

### Formato de Saída Estruturada

O agente retorna o conteúdo organizado com delimitadores:

```
[SEÇÃO] Título principal
  Descrição do negócio...

[SEÇÃO] Serviços
  • Serviço 1
  • Serviço 2

[CTA] "Solicite um orçamento" → link

[CONTATO] WhatsApp: +55...
[CONTATO] E-mail: email@...
```

### Personalização

Para usar com um site específico, altere:

1. A URL no nó **scraping**: `https://r.jina.ai/https://SEU_SITE_AQUI`
2. A descrição da tool no nó **scraping**
3. O nome do site no System Prompt do nó **extrator de dados**

### Credenciais Necessárias

| Placeholder                       | Serviço                        |
| --------------------------------- | ------------------------------ |
| `[CREDENCIAL DE API OPENAI AQUI]` | OpenAI API (GPT-5 mini)        |
| `[COLOQUE_SUA_URL_AQUI]`          | URL do site alvo para scraping |

---

## 🔧 Como Importar os Workflows

1. Abra o n8n
2. Clique em **"..."** → **Import from File**
3. Selecione o arquivo `.json` desejado
4. Configure as credenciais substituindo os placeholders
5. Ative o workflow

## 🔑 Resumo de Credenciais por Serviço

| Serviço                      | Workflows que utilizam                                      |
| ---------------------------- | ----------------------------------------------------------- |
| **OpenAI API**               | LinkedIn, Embeddings, Frete, Multi-Documentos, Web Scraping |
| **Redis**                    | LinkedIn                                                    |
| **LinkedIn OAuth2**          | LinkedIn                                                    |
| **NewsData.io**              | LinkedIn                                                    |
| **OpenRouter**               | LinkedIn                                                    |
| **Google Drive OAuth2**      | Embeddings                                                  |
| **Supabase API**             | Embeddings                                                  |
| **Melhor Envio API**         | Frete                                                       |
| **Google Sheets OAuth2**     | Follow-Up Kiwify                                            |
| **Evolution API (WhatsApp)** | Follow-Up Kiwify, Multi-Documentos                          |

## ⚠️ Notas Importantes

- **Versão do n8n:** Estes workflows utilizam nós de versão recente (Agent v3+, LangChain nodes). Recomenda-se n8n **v1.40+**
- **Node customizado necessário:** O workflow de Follow-Up Kiwify e Multi-Documentos usa o nó `n8n-nodes-evolution-api` (precisa ser instalado separadamente)
- **Modelos de IA:** Os workflows usam `gpt-5-mini` e `deepseek-r1-0528`. Verifique disponibilidade e custos
- **Redis:** Necessário instância Redis rodando para o workflow do LinkedIn
- **Supabase + pgvector:** Necessário para base RAG de embeddings
