# Plataforma SaaS para Geração de Vídeos com IA para YouTube (Sem Legendas)

## 1) Visão do Produto

Plataforma SaaS focada em creators brasileiros para transformar **tema ou roteiro** em vídeo pronto para YouTube, com:
- geração de roteiro otimizado para retenção;
- narração em **português do Brasil**, voz feminina natural e expressiva;
- montagem automática de cenas sem legendas embutidas;
- editor inteligente para ajustes rápidos;
- exportação em MP4 (1080p e 4K), 16:9 e 9:16.

---

## 2) Arquitetura de Alto Nível (Escalável e Modular)

### 2.1 Componentes

1. **Frontend Web (Next.js/React)**
   - Dashboard, wizard de criação, player de preview, editor simplificado.
   - Comunicação com API Gateway via REST + WebSocket/SSE para status em tempo real.

2. **API Gateway (Node.js/Fastify ou Python/FastAPI)**
   - Autenticação, autorização, billing, orquestração de requests.
   - Rate limit, idempotência e versionamento de API.

3. **Serviços de Domínio (microserviços)**
   - `auth-service`: cadastro/login, sessões, OAuth.
   - `projects-service`: projetos, versões, assets.
   - `script-service`: geração e otimização de roteiro com LLM.
   - `voice-service`: TTS BR feminino (parametrização de emoção, pausas, velocidade, ênfase).
   - `media-service`: seleção/geração de mídia (stock + IA), composição de cena.
   - `render-service`: renderização final via FFmpeg + workers GPU/CPU.
   - `billing-service`: créditos, planos, consumo.
   - `notification-service`: e-mail, webhook, push de status.

4. **Infra de processamento assíncrono**
   - Fila: Redis Streams/RabbitMQ/SQS.
   - Workers horizontais por tipo de job (script, voz, mídia, render).
   - Orquestração de etapas com estado por pipeline (state machine).

5. **Data Layer**
   - PostgreSQL (dados transacionais).
   - Redis (cache, locks distribuídos, rate limiting).
   - Object Storage (S3/GCS) para áudio, vídeo, imagens, exports.
   - CDN para entrega e download rápido.

6. **Observabilidade e Segurança**
   - OpenTelemetry + Prometheus + Grafana + logs centralizados.
   - WAF, gestão de segredos, criptografia em trânsito/repouso.

### 2.2 Fluxo macro

`Frontend -> API Gateway -> Orquestrador de Pipeline -> Filas -> Workers especializados -> Storage -> Callback/WebSocket -> Frontend`

---

## 3) Fluxo End-to-End de Geração de Vídeo

### Etapa A: Entrada
- Usuário escolhe:
  1. Inserir **tema**; ou
  2. Inserir **roteiro pronto**.
- Define formato: 16:9 ou 9:16; duração alvo (3 a 15 min); estilo visual; música opcional.

### Etapa B: Roteiro (quando entrada = tema)
- `script-service` chama LLM com prompt template de YouTube BR.
- Saída estruturada:
  - título chamativo;
  - hook de 10s;
  - blocos narrativos por cena;
  - CTA final;
  - duração estimada por bloco.
- Usuário aprova ou regenera blocos específicos.

### Etapa C: Narração TTS
- `voice-service` converte roteiro em chunks semânticos.
- Parâmetros por chunk:
  - velocidade;
  - ênfase;
  - pausas naturais;
  - emoção motivadora.
- Pós-processamento:
  - loudness normalization;
  - remoção de clipping;
  - ajuste de respiração e pausas.

### Etapa D: Planejamento de Cenas
- `media-service` cria shotlist automática por bloco de roteiro.
- Estratégia de mídia:
  1. Busca em banco/licenças (stock);
  2. Geração IA para lacunas;
  3. Motion leve (zoom/pan) para retenção.
- **Regra global**: não gerar/queimar legendas no vídeo.

### Etapa E: Montagem e Sincronização
- Timeline automática alinha duração de cenas ao áudio.
- Inserção opcional de trilha com ducking automático (música abaixo da voz).
- Transições suaves predefinidas por estilo.

### Etapa F: Editor Inteligente
- Ajustes rápidos:
  - trocar cena;
  - ajustar corte;
  - alterar trilha;
  - regenerar trecho (somente bloco selecionado).
- Re-render parcial por segmento para economizar custo/tempo.

### Etapa G: Render e Export
- Render final em MP4:
  - 1080p padrão;
  - 4K opcional.
- Aspect ratio:
  - 16:9 (YouTube);
  - 9:16 (Shorts).
- Link assinado para download + armazenamento da versão no histórico.

---

## 4) Modelo de Dados (PostgreSQL)

### 4.1 Entidades principais

- `users`
- `workspaces`
- `memberships`
- `plans`
- `subscriptions`
- `credit_wallets`
- `credit_transactions`
- `projects`
- `project_versions`
- `scripts`
- `scenes`
- `voice_profiles`
- `voice_tracks`
- `assets`
- `timelines`
- `timeline_items`
- `render_jobs`
- `exports`
- `audit_logs`

### 4.2 Esquema resumido (DDL conceitual)

```sql
create table users (
  id uuid primary key,
  name text not null,
  email citext unique not null,
  password_hash text,
  locale text default 'pt-BR',
  created_at timestamptz default now()
);

create table plans (
  id uuid primary key,
  code text unique not null, -- free | pro | unlimited
  monthly_credits int not null,
  max_resolution text not null, -- 1080p | 4k
  price_cents int not null
);

create table subscriptions (
  id uuid primary key,
  user_id uuid references users(id),
  plan_id uuid references plans(id),
  status text not null, -- active | past_due | canceled
  renew_at timestamptz,
  created_at timestamptz default now()
);

create table credit_wallets (
  user_id uuid primary key references users(id),
  balance int not null default 0,
  updated_at timestamptz default now()
);

create table credit_transactions (
  id uuid primary key,
  user_id uuid references users(id),
  type text not null, -- grant | spend | refund
  amount int not null,
  reference_type text,
  reference_id uuid,
  created_at timestamptz default now()
);

create table projects (
  id uuid primary key,
  user_id uuid references users(id),
  title text,
  input_type text not null, -- topic | script
  status text not null, -- draft | processing | ready | failed
  aspect_ratio text not null, -- 16:9 | 9:16
  target_duration_sec int,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table scripts (
  id uuid primary key,
  project_id uuid references projects(id),
  title text,
  hook text,
  cta text,
  full_text text not null,
  estimated_duration_sec int,
  source text not null, -- ai | user
  created_at timestamptz default now()
);

create table scenes (
  id uuid primary key,
  project_id uuid references projects(id),
  script_block_index int not null,
  prompt text,
  media_type text not null, -- stock_video | ai_video | ai_image
  asset_id uuid,
  start_sec numeric,
  end_sec numeric,
  transition text,
  created_at timestamptz default now()
);

create table voice_tracks (
  id uuid primary key,
  project_id uuid references projects(id),
  provider text not null,
  voice_code text not null,
  speed numeric default 1.0,
  emotion text default 'motivational',
  audio_asset_id uuid,
  duration_sec numeric,
  created_at timestamptz default now()
);

create table render_jobs (
  id uuid primary key,
  project_id uuid references projects(id),
  status text not null, -- queued | running | done | failed
  progress int default 0,
  resolution text not null,
  fps int default 30,
  error_message text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table exports (
  id uuid primary key,
  project_id uuid references projects(id),
  render_job_id uuid references render_jobs(id),
  file_asset_id uuid,
  format text default 'mp4',
  width int,
  height int,
  duration_sec numeric,
  created_at timestamptz default now()
);
```

### 4.3 Índices e particionamento
- Índices por `user_id`, `project_id`, `status`, `created_at`.
- Particionamento temporal para `credit_transactions`, `audit_logs`, `render_jobs` (alto volume).
- Estratégia de arquivamento de projetos antigos.

---

## 5) API Design (REST + eventos)

### 5.1 Autenticação
- `POST /v1/auth/signup`
- `POST /v1/auth/login`
- `POST /v1/auth/refresh`
- `POST /v1/auth/logout`

### 5.2 Projetos e pipeline
- `POST /v1/projects`
  - cria projeto com `topic` ou `script`.
- `GET /v1/projects`
- `GET /v1/projects/{id}`
- `POST /v1/projects/{id}/script:generate`
- `POST /v1/projects/{id}/voice:generate`
- `POST /v1/projects/{id}/scenes:generate`
- `POST /v1/projects/{id}/timeline:build`
- `POST /v1/projects/{id}/render`
- `GET /v1/projects/{id}/status`
- `POST /v1/projects/{id}/regenerate-segment`

### 5.3 Assets e edição
- `POST /v1/assets/upload`
- `GET /v1/projects/{id}/assets`
- `PATCH /v1/projects/{id}/timeline/items/{itemId}`
- `DELETE /v1/projects/{id}/timeline/items/{itemId}`

### 5.4 Billing e créditos
- `GET /v1/billing/plans`
- `POST /v1/billing/subscribe`
- `GET /v1/billing/wallet`
- `GET /v1/billing/transactions`

### 5.5 Eventos em tempo real
- WebSocket/SSE: `project.status.changed`, `render.progress`, `render.completed`, `render.failed`.

### 5.6 Contratos de erro
- Código padronizado: `VALIDATION_ERROR`, `INSUFFICIENT_CREDITS`, `RATE_LIMITED`, `PIPELINE_FAILED`.
- Idempotency-Key obrigatória em endpoints de geração/render.

---

## 6) Orquestração de Jobs e Escalabilidade

### 6.1 Pipeline como máquina de estados
Estados:
`DRAFT -> SCRIPT_READY -> VOICE_READY -> SCENES_READY -> TIMELINE_READY -> RENDERING -> EXPORTED`

### 6.2 Estratégia de filas
- Filas separadas por custo/latência:
  - `q-script` (CPU leve)
  - `q-voice` (rede + CPU)
  - `q-media` (GPU eventual)
  - `q-render` (CPU/GPU pesado)
- Prioridade por plano (Pro e Ilimitado com prioridade maior).

### 6.3 Escala horizontal
- Autoscaling por métrica de fila (lag, tempo médio por job, erro).
- Workers stateless; estado persistido no banco.
- Render workers com pool dedicado e pre-warmed containers.

### 6.4 Resiliência
- Retry com backoff exponencial.
- Dead-letter queue para falhas irreversíveis.
- Checkpoints por etapa para retomar sem refazer tudo.

---

## 7) UX/UI (Dark Mode, foco em creators)

### 7.1 Jornada principal (4 passos)
1. **Inserir tema/roteiro**
2. **Escolher estilo** (voz, formato, duração, ritmo, trilha)
3. **Gerar vídeo** (acompanhar progresso em tempo real)
4. **Baixar/exportar**

### 7.2 Telas
- **Auth**: login/cadastro social e e-mail.
- **Dashboard**: cards de projetos, filtros por status, consumo de créditos.
- **Novo Projeto (wizard)**: experiência guiada com preview textual/áudio.
- **Editor Inteligente**: timeline simplificada e controles de regeneração por trecho.
- **Billing**: plano atual, upgrade, histórico de consumo.
- **Configurações**: preferência de voz padrão, branding, integrações futuras.

### 7.3 Design System
- Paleta dark com contraste AA.
- Tipografia legível para sessões longas.
- Componentes-chave: Stepper, ProjectCard, JobProgress, TimelineLite, VoiceTuner.
- Microinterações para feedback de geração (skeletons, progress bars, toasts).

---

## 8) Regras de Negócio

1. Vídeos gerados **não podem conter legendas embutidas** por padrão.
2. Cada etapa consome créditos (script, voz, mídia, render).
3. Regeneração parcial consome proporcionalmente ao trecho.
4. Free: limite mensal e watermark opcional de marca da plataforma (não subtítulo).
5. Pro/Ilimitado: filas prioritárias, mais estilos e 4K (conforme plano).

---

## 9) Segurança, Compliance e Governança

- JWT + refresh token rotativo.
- RBAC por workspace.
- Criptografia TLS e AES-256 para assets em storage.
- Logs de auditoria para ações críticas (billing, exclusão, export).
- Política de moderação de conteúdo para prompts e mídia.
- LGPD: consentimento, base legal, exclusão e portabilidade de dados.

---

## 10) Stack Tecnológica Recomendada

### Backend
- **Node.js (Fastify + TypeScript)** ou **Python (FastAPI)**
- Orquestração: Temporal ou workflow interno baseado em filas.
- FFmpeg para composição/render.

### IA e mídia
- LLM para roteiros e reescrita orientada à retenção.
- TTS premium com vozes neurais BR (feminina, emocional).
- Geração de imagem/vídeo IA + provedores de stock licenciados.

### Infra
- Kubernetes + autoscaling.
- Postgres gerenciado + Redis gerenciado.
- S3 compatível + CDN global.
- CI/CD com deploy blue/green.

---

## 11) Roadmap de Implementação

### Fase 1 (MVP - 8 a 12 semanas)
- Auth + Dashboard + criação por tema/roteiro.
- Geração de roteiro + TTS + montagem básica sem legendas.
- Export MP4 1080p (16:9) + créditos simples.

### Fase 2
- Editor inteligente com regeneração parcial.
- Shorts 9:16, trilha inteligente e mais estilos.
- Planos Pro/Ilimitado + prioridade de fila.

### Fase 3
- 4K opcional, colaboração em workspace.
- Integração com YouTube API (upload automático).
- Otimizações avançadas de retenção por analytics.

---

## 12) KPIs de Produto e Operação

- Tempo médio de geração fim-a-fim.
- Taxa de sucesso de render.
- Custo por minuto gerado.
- Retenção de usuários (D7/D30).
- Conversão Free -> Pro.
- NPS de qualidade de voz e vídeo.

---

## 13) Exemplo de Contrato de Criação de Projeto

```json
{
  "inputType": "topic",
  "topic": "Como criar disciplina para estudar todos os dias",
  "language": "pt-BR",
  "voice": {
    "gender": "female",
    "style": "natural_motivational",
    "speed": 1.02,
    "emotion": "expressive"
  },
  "video": {
    "aspectRatio": "16:9",
    "targetDurationSec": 420,
    "resolution": "1080p",
    "captions": false,
    "backgroundMusic": {
      "enabled": true,
      "level": "auto-duck"
    }
  }
}
```

> Observação: o campo `captions: false` é mandatário para garantir vídeos sem legendas embutidas.
