ï»¿# timesmkt3 / IMKT3

**timesmkt3** ê¢â¬â sistema de automaêÂ§êÂ£o de conteêÂºdo para marketing digital usando agentes de IA coordenados por um bot Telegram. A interface read-only (UI **IMKT3**) inspeciona campanhas e config sem tocar no pipeline.

O sistema pesquisa, cria narrativa, gera imagens, produz vêÂ­deos, adapta copy para cada plataforma e publica ê¢â¬â tudo automatizado com aprovaêÂ§êÂµes humanas em cada etapa.

## Projetos irmêÂ£os

| Repo | FunêÂ§êÂ£o | UI |
|---|---|---|
| **timesmkt3** (este) | Bot Telegram + orchestrator + 5-stage pipeline + workers + UI IMKT3 (read-only) | `:5178` |
| [**mkvideos**](https://github.com/linnoff88-dev/mkvideos) (`~/projetos/mkvideos`) | Factory standalone de vêÂ­deos autorais (CriaProf, GERTRAN, DarkStory, Storytree, etc) | `:5278` |
| ARCKHÉimg (daemon FastAPI) | GeraêÂ§êÂ£o de imagem multi-modelo (FLUX/Qwen/ERNIE) | `:8000` |
| Chatterbox (daemon TTS) | TTS local (rachel/bella) | `:7860` |
| ARCKHÉvox (proxy Freesound) | Library de mêÂºsica/SFX | `:8010` |

Os vêÂ­deos autorais (criaprof, gertran, darkstory, storytree) **vivem agora em mkvideos**, nêÂ£o mais aqui. Este repo se concentra em **bot + orchestrator + workers + campanhas**.

> **VisêÂ£o geral do sistema (pêÂºblico)** ê¢â â [`doc/sistema.md`](doc/sistema.md)
> Arquitetura têÂ©cnica completa ê¢â â [`CLAUDE.md`](CLAUDE.md)
> Fluxo detalhado ê¢â â [`doc/fluxo-pipeline-v4.md`](doc/fluxo-pipeline-v4.md)
> **InstalaêÂ§êÂ£o em Docker (VPS ou local)** ê¢â â [`doc/setup-docker.md`](doc/setup-docker.md)

---

## Quick Start (Docker)

Caminho recomendado pra VPS ou clone fresh. Containeriza bot + worker + ui + redis numa stack sêÂ³.

```bash
# 1. Instale docker no host (uma vez)
curl -fsSL https://get.docker.com | sh

# 2. Clone o repo
git clone -b feature/docker-setup git@github.com:linnoff88-dev/timesmkt3.git
cd timesmkt3

# 3. Setup interativo ê¢â¬â cria .env, builda image, valida
./setup full

# 4. Crie um projeto (copia o demo ARCKHÉ como base)
./setup new minha-marca
nano prj/minha-marca/knowledge/brand_identity.md   # edita pra sua marca
nano prj/minha-marca/knowledge/product_campaign.md

# 5. Sobe
./setup start
./setup logs
```

UI fica em `http://<host>:5177`. Bot conecta no Telegram. Todos os comandos: `./setup help`.

**Comandos do `./setup`:**

| Comando | FunêÂ§êÂ£o |
|---|---|
| `doctor` | Valida ambiente (read-only ê¢â¬â nêÂ£o muda nada) |
| `full` | Build + .env wizard + doctor |
| `start` / `stop` / `restart` | Controla a stack docker compose |
| `logs [svc]` | Tail dos logs (svc: bot, worker, ui, redis) |
| `new <slug>` | Cria novo projeto em `prj/<slug>/` a partir do demo ARCKHÉ |
| `smoke` | Roda 1 campanha demo end-to-end ê¢â¬â gasta crêÂ©ditos de API |

**Demo ARCKHÉ bundled** ê¢â¬â `prj/ARCKHÉ/knowledge/` vem no repo como template (3 MDs reais do ARCKHÉ AI). `./setup new <slug>` copia esses 3 MDs pra seu novo projeto, aêÂ­ vocêÂª edita. Sem demo, agentes nêÂ£o sobem.

### `.env` mêÂ­nimo

Quando `./setup full` pausar pra vocêÂª editar `.env`, preencha pelo menos isto:

```ini
# ê¢ââ¬ê¢ââ¬ OBRIGATêâRIAS ê¢ââ¬ê¢ââ¬
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TELEGRAM_BOT_TOKEN=1234567890:AAH-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
TELEGRAM_ALLOWED_CHAT_IDS=123456789

# ê¢ââ¬ê¢ââ¬ TTS ê¢â¬â pelo menos UMA das duas ê¢ââ¬ê¢ââ¬
ELEVENLABS_API_KEY=sk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# FISH_AUDIO_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ê¢ââ¬ê¢ââ¬ Image gen (opcional, fallback gratuito) ê¢ââ¬ê¢ââ¬
IMAGE_PROVIDER=brand           # ou: kie, pollinations, pexels
# KIE_API_KEY=...              # se IMAGE_PROVIDER=kie
# PEXELS_API_KEY=...           # stock photos grêÂ¡tis
```

| VariêÂ¡vel | Onde pega |
|---|---|
| `ANTHROPIC_API_KEY` | https://console.anthropic.com/settings/keys |
| `TAVILY_API_KEY` | https://tavily.com (free tier: 1k buscas/mêÂªs) |
| `TELEGRAM_BOT_TOKEN` | @BotFather no Telegram ê¢â â `/newbot` |
| `TELEGRAM_ALLOWED_CHAT_IDS` | Mande `/start` pro @userinfobot, pega o ID numêÂ©rico |
| `ELEVENLABS_API_KEY` | https://elevenlabs.io/app/settings/api-keys |
| `FISH_AUDIO_API_KEY` | https://fish.audio/go-api/api-keys |
| `KIE_API_KEY` (opcional) | https://kie.ai ê¢â â API Keys |

**Notas:**
- `TELEGRAM_ALLOWED_CHAT_IDS` aceita lista: `123,456,789`. Outros chats sêÂ£o silenciosamente ignorados.
- Se quiser **OpenRouter** em vez de Anthropic direto, adicione `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` e use a chave do OpenRouter em `ANTHROPIC_API_KEY` (ver `doc/setup-docker.md` pros caveats).
- Stages 4/5 (publicaêÂ§êÂ£o Instagram/YouTube/etc) estêÂ£o **desabilitados por default** ê¢â¬â nêÂ£o precisa preencher essas chaves agora.

`./setup doctor` valida o que estêÂ¡ preenchido e pinga as APIs pra confirmar que as chaves funcionam.

**Detalhes** (volumes, troubleshooting, recursos mêÂ­nimos, OpenRouter opt-in, convivêÂªncia com PM2 local): [`doc/setup-docker.md`](doc/setup-docker.md).

---

## Pipeline ê¢â¬â 5 Estagios

```
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ  STAGE 1 ê¢â¬â Brief & Narrativa                           ê¢ââ
ê¢ââ  Research Agent (Tavily)                                ê¢ââ
ê¢ââ  Creative Director ê¢â â creative_brief.json                ê¢ââ
ê¢ââ  Copywriter ê¢â â narrative.json                            ê¢ââ
ê¢ââ  [APROVACAO]                                            ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¤
ê¢ââ  STAGE 2 ê¢â¬â Imagens                                      ê¢ââ
ê¢ââ  Se fonte=api: gera imagens (KIE/Pollinations)          ê¢ââ
ê¢ââ  Ad Creative Designer (Claude + Playwright)             ê¢ââ
ê¢ââ  ê¢â â ads/*.png (carousel + stories)                       ê¢ââ
ê¢ââ  [APROVACAO]                                            ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¤
ê¢ââ  STAGE 3 ê¢â¬â Video                                        ê¢ââ
ê¢ââ  Quick: slideshow 10-20s (sempre roda)                  ê¢ââ
ê¢ââ  Pro: 30-70s cARCKHÉtografico (sob demanda)              ê¢ââ
ê¢ââ    Narracao ê¢â â Photography Dir ê¢â â Scene Plan ê¢â â Render     ê¢ââ
ê¢ââ  [APROVACAO]                                            ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¤
ê¢ââ  STAGE 4 ê¢â¬â Plataformas                                  ê¢ââ
ê¢ââ  Instagram/YouTube/TikTok/Facebook/Threads/LinkedIn     ê¢ââ
ê¢ââ  [APROVACAO]                                            ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¤
ê¢ââ  STAGE 5 ê¢â¬â Distribuicao                                 ê¢ââ
ê¢ââ  Upload Supabase ê¢â â Publish MD ê¢â â Posting                 ê¢ââ
ê¢ââ  [APROVACAO FINAL]                                      ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

---

## Agentes

| # | Agente | Funcao | Stage |
|---|---|---|---|
| 1 | Research Agent | Pesquisa tendencias, concorrentes, audiencia via Tavily | 1 |
| 2 | Diretor Criativo | Define angulo estrategico + direcao visual | 1 |
| 3 | Copywriter | Cria narrativa central da campanha | 1 |
| 4 | Ad Creative Designer | Cria imagens estaticas (HTML -> PNG via Playwright) | 2 |
| 5 | Video Quick | Slideshow rapido com imagens do Designer (10-20s) | 3 |
| 6 | Video Pro | Producao profissional: rascunho -> aprovacao -> final (30-60s) | 3 |
| 7 | Instagram Agent | Carousel + stories + reels + captions | 4 |
| 8 | YouTube Agent | Titulo SEO + descricao + tags + shorts | 4 |
| 9 | TikTok Agent | Video curto 9:16 + caption + hook 2s | 4 |
| 10 | Facebook Agent | Feed + stories + reels + video 16:9 | 4 |
| 11 | Threads Agent | Posts conversacionais (max 500 chars) | 4 |
| 12 | LinkedIn Agent | Post profissional + carousel PDF | 4 |
| 13 | Distribution Agent | Guardar + agendar + publicar | 5 |

---

## Como Funciona

| Componente | Papel |
|---|---|
| **Bot Telegram** (`telegram/bot.js`) | Controlador ê¢â¬â recebe instrucoes, gerencia aprovacoes, avanca etapas |
| **Orchestrator** (`pipeline/orchestrator.js`) | Enfileira jobs no BullMQ por etapa |
| **Worker** (`pipeline/worker.js`) | Executa agentes via Claude CLI |
| **Agentes** | Especialistas ê¢â¬â cada um le seu SKILL.md + knowledge files |
| **Agente Revisor** | Aprovador automatico (modo "agente") |

Cada agente roda como subprocess Claude (`claude -p <prompt> --dangerously-skip-permissions`). O bot spawna o worker, escuta sinais no stdout e avanca o pipeline.

---

## Modos de Aprovacao

Cada etapa pode ter um modo independente:

| Modo | Comportamento |
|---|---|
| `humano` | Pausa e espera resposta no Telegram **(padrao)** |
| `agente` | Agente Revisor avalia e decide automaticamente |
| `auto` | Avanca sem interacao |

```
Pipeline rapido      -> todas "auto", notificacoes: false
Pipeline monitorado  -> todas "agente", notificacoes: true
Distribuicao segura  -> stages 1-4 "auto", stage 5 "humano"
```

Configurar via `/modos <etapa> <modo>` no Telegram ou no payload.

---

## Fontes de Imagem

| Valor | Alias | Comportamento |
|---|---|---|
| `api` | ê¢â¬â | Provider de IA do .env (IMAGE_PROVIDER) ou do payload |
| `free` | `gratis` | Banco de imagens gratis (FREE_IMAGE_PROVIDER: pexels, unsplash, pixabay) |
| `brand` | `marca` | Imagens de assets/ e imgs/ do projeto |
| `folder` | `pasta` | Pasta especifica via image_folder no payload |

Classificacao automatica:
- **banner** ê¢â¬â imagem com texto/logo (nunca recorta, so letterbox)
- **clip** ê¢â¬â arquivo de video (usa direto como fonte)
- **raw** ê¢â¬â foto limpa (aplica Ken Burns: zoom, pan, drift)

---

## Video Quick vs Pro

| | Quick (default) | Pro (sob demanda) |
|---|---|---|
| Relacao | Independentes ê¢â¬â podem rodar juntos na mesma campanha | Independentes ê¢â¬â podem rodar juntos na mesma campanha |
| Trigger | Sempre roda (skip_video para pular) | `video_mode: 'pro'` no payload |
| Duracao | 10-20s | 30-60s |
| Imagens | Usa PNGs do Designer (ads/) | Usa imgs/ (raw API) e assets/ (marca) ê¢â¬â nunca ads/ |
| Narracao | Opcional | Obrigatoria |
| Musica | Opcional | Sim |
| Fluxo | Direto | Rascunho -> aprovacao -> final |
| Texto | Topo ou centro (nunca em baixo) | Topo ou centro (nunca em baixo) |

---

## Toggle Simples / Premium

Dois agentes suportam modo simples (rapido) e premium (qualidade maxima):

| Agente | Simples (default) | Premium |
|---|---|---|
| Photography Director | Sonnet + arquivos injetados (~1-2min) | Opus + le 8 arquivos (~5-8min) |
| Scene Plan | Sonnet + photo plan injetado (~1-2min) | Opus + prompt extenso completo (~5-8min) |

Comandos no briefing:
- `foto simples` / `foto premium` ê¢â¬â controla o Photography Director
- `videoplan simples` / `videoplan premium` ê¢â¬â controla o Scene Plan

---

## Plataformas

Agentes de plataforma (Stage 4) adaptam a narrativa para cada rede. So rodam as plataformas em `platform_targets`.

| Plataforma | Imagem | Video | Texto |
|---|---|---|---|
| Instagram | carousel 1:1 + stories 9:16 | reels 9:16 | caption + hashtags |
| YouTube | thumbnail 16:9 | video 16:9 + shorts 9:16 | titulo + descricao + tags |
| TikTok | ê¢â¬â | video 9:16 | caption curto |
| Facebook | feed 1:1/16:9 + stories 9:16 | video 16:9 + reels 9:16 | post longo |
| Threads | opcional | ê¢â¬â | post 500 chars |
| LinkedIn | 1200x627 | ê¢â¬â | post profissional |

Cada agente pode pedir retrabalho (`rework_needed`, `video_format_request`) se o formato visual nao atende.

---

## Distribuicao (Stage 5)

O Distribution Agent tem 3 responsabilidades:

1. **Guardar** ê¢â¬â upload midia para Supabase, gera `media_urls.json`
2. **Agendar** ê¢â¬â monta calendario unificado, gera Publish MD
3. **Publicar** ê¢â¬â detecta APIs no .env, publica ou marca como manual

A publicacao so executa quando o usuario referencia o Publish MD pelo nome.

| Plataforma | API | Status |
|---|---|---|
| Instagram | Graph API | Implementado |
| YouTube | Data API (OAuth) | Implementado |
| Threads | graph.threads.net | Implementado |
| Facebook | Graph API | Placeholder |
| TikTok | Content Posting API | Placeholder |
| LinkedIn | Marketing API | Placeholder |

---

## Providers de Midia

O sistema escolhe automaticamente baseado nas API keys configuradas.

### Imagens

| Provider | Custo | Tipo |
|---|---|---|
| **Kie.ai Z-Image** | ~$0.004/img | Geracao por IA (padrao) |
| **Pollinations.ai** | Gratis | Geracao por IA (FLUX Schnell) |
| DALL-E 3 | ~$0.04/img | Geracao por IA |
| Stability AI | ~$0.003/img | Geracao por IA |
| **Pexels** | Gratis | Fotos stock |
| Unsplash | Gratis | Fotos stock |
| Pixabay | Gratis | Fotos + audio + musica |

### Narracao (TTS)

| Provider | Custo | Qualidade |
|---|---|---|
| **ElevenLabs** | $0.30/1k chars | Excelente |
| **Fish Audio (Bella)** | plano starter | Narracao storytelling |
| MiniMax | ~$0.01/1k chars | Alta |
| **Piper (local)** | Gratis | Boa |

O fluxo de fallback tenta vozes de TTS na ordem `ElevenLabs ê¢â â Fish Audio (Bella) ê¢â â MiniMax ê¢â â Piper`. Quando o ElevenLabs nêÂ£o estêÂ¡ disponêÂ­vel ele jêÂ¡ aciona a Fish, que usa a voz Bella por padrêÂ£o ê¢â¬â bastam `FISH_AUDIO_API_KEY` e o texto em pt-BR para ter uma narraêÂ§êÂ£o narrativa limpa.

MiniMax:
- `MINIMAX_API_KEY` e `MINIMAX_GROUP_ID`
- obter em: `https://platform.minimax.io/user-center/basic-information`

#### Vozes ElevenLabs (default: rachel)

| Voz | Estilo | Uso recomendado |
|---|---|---|
| `rachel` | Calorosa, emocional (F) | Campanhas emocionais, storytelling **(padrao)** |
| `bella` | Amigavel, clara (F) | Produto, tutorial |
| `domi` | Forte, confiante (F) | Empoderamento, lancamentos |
| `antoni` | Profissional (M) | Corporativo, B2B |
| `josh` | Profundo, quente (M) | Luxo, premium |
| `arnold` | Energetico, ousado (M) | Promocoes, urgencia |

### Selecao automatica

```
Imagem -> Kie.ai -> Pollinations -> DALL-E -> Pexels (fallback gratis)
Voz    -> ElevenLabs -> Fish Audio (Bella) -> MiniMax -> Piper (fallback local)
Musica -> Pixabay (gratis) ou Suno/ElevenLabs (pago)
```

Verificar: `npm run media:status`

---

## Efeitos de Video

### Camera

| Efeito | Uso automatico |
|---|---|
| `push-in` | Hooks, impacto |
| `pull-out` | Revelacoes |
| `ken-burns-in` / `out` | Produto, flashbacks |
| `pan-left` / `right` / `up` / `down` | Narrativa |
| `drift` | Emocional |
| `parallax-zoom` | Dinamico |
| `breathe` | CTAs |

### Texto

| Animacao | Uso automatico |
|---|---|
| `blur-in` | Hooks |
| `slide-up` / `down` | Produto |
| `per-word` | Conexao |
| `punch-in` | Reveals |
| `typewriter` | Flashbacks |
| `bounce-in` | CTAs |

---

## Regras de Texto sobre Imagens

1. **Analisar a imagem antes** de posicionar texto
2. **Nunca cobrir rostos** ê¢â¬â texto so em areas livres
3. **Texto deve caber no frame** ê¢â¬â padding 40px, overflow hidden
4. **Gradientes localizados** ê¢â¬â so na zona do texto, opacidade 0.4-0.7

| Imagem com... | Onde colocar texto |
|---|---|
| Pessoas no centro | Rodape ou topo |
| Pessoas na esquerda | Direita |
| Produto no centro | Topo ou rodape |
| Texto ja na imagem | Nao duplicar |

---

## Supabase

Usado **apenas como Storage** para hospedar midia das campanhas. Sem tabelas no banco.

```
Upload (ads/*.png + video/*.mp4) -> Supabase Storage -> media_urls.json -> APIs de publicacao
```

Configuracao:
1. Criar bucket `campaign-uploads` marcado como publico
2. No `.env`: `SUPABASE_URL` e `SUPABASE_SERVICE_ROLE_KEY`

---

## Estrutura do Projeto

```
timesmkt3/
ê¢âÅê¢ââ¬ê¢ââ¬ prj/                             # Projetos (um por cliente/marca)
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ <projeto>/
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ assets/                  # Fotos e mêÂ­dia da marca
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ imgs/                    # Imagens de campanha
ê¢ââ       ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ banners/             # Banners (nunca recortados)
ê¢ââ       ê¢âÅê¢ââ¬ê¢ââ¬ knowledge/               # brand_identity.md, product_campaign.md, platform_guidelines.md
ê¢ââ       ê¢ââê¢ââ¬ê¢ââ¬ outputs/
ê¢ââ           ê¢ââê¢ââ¬ê¢ââ¬ <campanha>/          # ê¢â Â Campanhas (visêÂ­veis na UI IMKT3 :5178)
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ creative/        # creative_brief.json/.md
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ copy/            # narrative.json/.md
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ ads/             # layout.json, HTMLs, PNGs
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ video/           # scene plans, MP4s
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ platforms/       # instagram.json, youtube.json, etc.
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ audio/           # narraêÂ§êÂµes geradas
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ imgs/            # imagens geradas via API
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ logs/            # log por agente
ê¢ââ               ê¢âÅê¢ââ¬ê¢ââ¬ media_urls.json  # URLs pêÂºblicas do Supabase
ê¢ââ               ê¢ââê¢ââ¬ê¢ââ¬ Publish *.md     # guia de publicaêÂ§êÂ£o
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ pipeline/                        # Orchestrator + workers do bot
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ orchestrator.js              # Enfileira jobs no BullMQ (5 stages)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ worker.js                    # Executa agentes via Claude CLI
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ worker-{ad-creative,video-pro,video-gatilhos,video-report}.js
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ render-video-ffmpeg.js       # Renderiza vêÂ­deo com ffmpeg
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ render-video.js              # Renderiza vêÂ­deo com Remotion
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ generate-image-{kie,pollinations,ARCKHÉimg,piramyd}.js
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ render-slide-png.js          # HTML ê¢â â PNG via Playwright
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ supabase-upload.js           # Upload para Supabase Storage
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ publish_now.js               # PublicaêÂ§êÂ£o genêÂ©rica em todas as plataformas
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ queues.js / redis.js         # ConfiguraêÂ§êÂ£o BullMQ + Redis
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ payloads/                    # JSONs de campanha de exemplo
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ telegram/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ bot.js                       # Comandos, fluxo, aprovaêÂ§êÂµes
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ session.js                   # SessêÂ£o por chat
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ formatter.js, media.js, config.js
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ ui/                              # UI IMKT3 read-only (porta 5178)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ server.js                    # /api/campaigns + /api/config
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ public/{index.html, app.js, styles.css}
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ skills/                          # Specs dos agentes (SKILL.md cada)
ê¢âÅê¢ââ¬ê¢ââ¬ media/                           # MêÂ³dulo multi-provider (TTS/SFX/mêÂºsica helpers + voice-refs)
ê¢âÅê¢ââ¬ê¢ââ¬ remotion-ad/                     # Projeto Remotion
ê¢âÅê¢ââ¬ê¢ââ¬ doc/                             # DocumentaêÂ§êÂ£o
ê¢âÅê¢ââ¬ê¢ââ¬ .env.example                     # Template de variêÂ¡veis
ê¢ââê¢ââ¬ê¢ââ¬ CLAUDE.md                        # DocumentaêÂ§êÂ£o têÂ©cnica da arquitetura
```

**Nota:** `prj/ARCKHÉ/videos/` (vêÂ­deos autorais) **nêÂ£o fica mais aqui** ê¢â¬â migrou pra `~/projetos/mkvideos/output/videos/`.

---

## Comandos do Bot

| Comando | Funcao |
|---|---|
| `/campanha <nome>` | Inicia pipeline completo |
| `/projetos` | Lista projetos |
| `/projeto <nome>` | Seleciona projeto ativo |
| `/status` | Status do pipeline com fases detalhadas |
| `/outputs` | Lista campanhas geradas |
| `/relatorio <campanha>` | Resumo + inventario de arquivos |
| `/enviar <campanha> [tipo]` | Recebe arquivos (imagens, videos, audio, copy, tudo) |
| `/modos [etapa] [humano\|agente\|auto]` | Configura modos de aprovacao |
| `/rerun <campanha> [stage]` | Reprocessa stages (mostra config antes de rodar) |
| `/loterun <c1,c2,...> <etapas>` | Rerun em sêÂ©rie para vêÂ¡rias campanhas |
| `/continue <campanha>` | Continua campanha de onde parou |
| `/cancel` | Cancela pipeline ativo |
| `/aprovar` | Re-verifica aprovacoes pendentes |
| `/lote` | Ajuda de lotes |
| `/lotequick <ativos\|todos\|campanhas ...> [qtd] fonte <tipo> [modo <enxuto\|normal>]` | Batch quick |
| `/lotecontinue <batch_id>` | Retoma lote apêÂ³s erro |
| `/import <campanhas> <origem>` | Copia assets para `imports/` |

### Painel de Briefing

Ao iniciar campanha, o bot mostra tabela de config:

```
Config       Atual         Opcoes
ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬
  Fonte imgs brand          brand / api / free / screenshot
  Provider   KIE            kie / pollinations
  Modelo     Z-Image        z-image / flux / flux-2 / seedream
  Quick      sim            sim / sem quick
  Pro        nao            pro
  Narrador   rachel         rachel / bella / domi / antoni / josh / arnold
  Duracao    60s            30 / 60
  Estilo     ARCKHÉ_hightech ARCKHÉ_hightech / 01_hero_film
  Dir.Foto   simples        simples / premium
  Scene plan simples        simples / premium
  Fundo quick escuro        escuro / blur
  Idioma     pt-BR          pt-BR / en
  Aprovacao  humano         humano / auto
  Notif      on             on / off
```

Digite o comando para alterar (ex: `pro`, `narrador bella`, `modelo flux`). `sim` para rodar, `nao` para cancelar.

### /rerun ê¢â¬â Reprocessar Etapas

```bash
/rerun c0038 3 pro              # refazer video pro
/rerun c0038 2 api              # refazer imagens com API
/rerun c0038 imagens api        # mesmo caso, usando alias
/rerun c0038 3 pro cleanplan    # limpar planos e refazer
/rerun c0038 3 pro cleanall     # limpar tudo (plan+img+audio)
```

### /lotequick ê¢â¬â Batch Quick

Comando:

```text
/lotequick <ativos|todos|campanhas ...> [qtd] fonte <tipo> [modo <enxuto|normal>]
```

Exemplos:

```text
/lotequick ativos 10 fonte solido #0D0D0D modo enxuto
/lotequick todos 5 fonte brand modo normal
/lotequick campanhas c2,c44,c45 fonte solido #0D0D0D modo enxuto
/lotequick c2,c44,c45 fonte brand modo normal
```

Regras:

- `ativos` usa apenas campanhas nêÂ£o arquivadas
- `todos` inclui arquivadas
- `campanhas ...` e lista explêÂ­cita respeitam os IDs informados, mesmo se estiverem arquivados
- `fonte solido #0D0D0D` gera slides tipogrêÂ¡ficos via `ad_creative_designer`; depois o `video_quick` usa esses PNGs
- `modo enxuto` usa quick otimizado para lote
- `modo normal` usa o quick completo
- O lote grava manifesto e estado em `prj/<projeto>/imports/<batch>/`
- Os vêÂ­deos finais continuam na campanha original e tambêÂ©m sêÂ£o copiados para `imports/<batch>/videos/`

Flags: `cleanplan`, `cleanimg`, `cleanaudio`, `cleanall`

### /loterun ê¢â¬â Rerun em SêÂ©rie (mêÂºltiplas campanhas)

Aplica a mesma operaêÂ§êÂ£o do `/rerun` em vêÂ¡rias campanhas, uma por vez. êÅ¡til para gerar vêÂ¡rios vêÂ­deos Pro, re-renderizar imagens em lote, ou refazer plataformas para muitas campanhas.

Comando:

```text
/loterun <c1,c2,...> <etapas> [flags]
```

Aceita lista (`c1,c2,c3`) ou range (`c1-c5`). Etapas e flags seguem exatamente a sintaxe do `/rerun`.

Exemplos:

```text
/loterun c10,c11,c12 video pro template data_story
/loterun c20-c25 imagens api
/loterun c1,c2,c3 video pro template gatilhos cleanall
/loterun c40,c41,c42 plataformas
```

Comportamento:

- ConfirmaêÂ§êÂ£o `sim`/`nêÂ£o` antes de iniciar (mostra a lista de campanhas + config da primeira)
- Roda **em sêÂ©rie** (uma por vez, aguarda a anterior terminar)
- NotificaêÂ§êÂµes de progresso: `ê¢âÂ¶ N/total` / `ê¢Åâ¦ N/total` / `ê¢ÂÅ N/total`
- Se uma falhar, **segue para a prêÂ³xima** por padrêÂ£o
- Resumo no final: `Lote rerun concluêÂ­do ê¢â¬â X/Y OK. Falhas: ...`

Tambem e possivel ajustar a fonte antes de confirmar com `sim`:

```text
/rerun c0038 imagens
fonte api
sim
```

Outros exemplos:

```text
fonte pasta prj/ARCKHÉ/imgs/site
fonte screenshot https://ARCKHÉ.com.br https://app.ARCKHÉ AI
fonte brand
```

---

## UI IMKT3 (browser, read-only)

Painel web isolado para inspecionar **campanhas** e **config** sem tocar no pipeline. **NêÂ£o roda nada, nêÂ£o edita nada** ê¢â¬â sêÂ³ lêÂª arquivos.

```bash
npm run ui                                  # http://0.0.0.0:5178 (LAN ok)
PORT=5180 npm run ui                        # porta custom
TIMESMKT_UI_HOST=127.0.0.1 npm run ui       # restringir sêÂ³ ao localhost
```

**Acesso:** `http://127.0.0.1:5178`

**Endpoints (todos GET):**
- `GET /` ê¢â¬â interface
- `GET /api/campaigns` ê¢â¬â todas as campanhas em `prj/*/outputs/*` com payload, contagens, previews
- `GET /api/config` ê¢â¬â versêÂ£o, deps, scripts, skills, knowledge files, head do `CLAUDE.md`
- `GET /api/videos` ê¢â¬â placeholder (vêÂ­deos autorais vivem em [mkvideos](http://127.0.0.1:5278), nêÂ£o aqui)
- `GET /file?path=<rel>` ê¢â¬â serve arquivo dentro de `ROOT/` (whitelist de extensêÂµes)

### 3 abas no sidebar

| Aba | FunêÂ§êÂ£o | Default |
|---|---|---|
| **Campanhas** | Grid de cards das campanhas (uma por `prj/<projeto>/outputs/<campanha>_<date>/`). Cada card mostra brief, 4 thumbs preview, contadores ads/imgs/vêÂ­deos, parêÂ¢metros agrupados (imagem êÂ· vêÂ­deo êÂ· distribuiêÂ§êÂ£o êÂ· aprovaêÂ§êÂ£o êÂ· skip). BotêÂµes abrem modais com todos os ads, imgs, vêÂ­deos (player inline), `payload.json`, `Publish*.md`, e `interactive_report.html`. | ê¢Åâ¦ ativa |
| **Config** | VersêÂ£o do projeto, dependêÂªncias, scripts npm, lista de skills com 1êÂª linha do SKILL.md, knowledge md por projeto, head do `CLAUDE.md`. | |
| **Help** | DocumentaêÂ§êÂ£o inline da UI: o que cada aba faz, paths usados, link pra mkvideos `:5278`, lista de comandos `npm run *`. | |

**Filtros (topo):** busca livre (nome / data / projeto) + dropdown de projeto.

**Garantias de isolamento:**
- Zero deps externas (sêÂ³ `http`, `fs`, `path` do Node)
- Zero `spawn` / `exec` / `child_process`
- Zero `fs.write*` (server retorna 405 em qualquer POST/PUT/DELETE)
- `safeResolve` bloqueia path traversal
- Whitelist de extensêÂµes em `/file` (img/vêÂ­deo/json/md/log/etc)

Arquivos: `ui/server.js`, `ui/public/{index.html, app.js, styles.css}`. Apagar `ui/` + remover o script `ui` do `package.json` zera 100% do recurso.

---

## Templates Standalone (Factory CLI) ê¢â¬â agora em mkvideos

Os vêÂ­deos autorais (CriaProf, GERTRAN, DarkStory, Storytree, CriaProf-CTA, Comic-A) **migraram pra `~/projetos/mkvideos/`** em 2026-05-06. NêÂ£o vivem mais aqui.

Para gerar vêÂ­deo autoral:
```bash
cd ~/projetos/mkvideos
node gen-criaprof.js <slug>
node gen-gertran-nostalgia.js <slug>
node gen-storytree-happy.js
# etc.
```

Ver vêÂ­deos gerados: `http://127.0.0.1:5278` (UI mkvideos).

> **Para vêÂ­deos via bot Telegram** (campanhas), continue usando `/campanha` neste repo ê¢â¬â o pipeline 5-stages roda `worker-video-quick.js` / `worker-video-pro.js` automaticamente.

---

## Comecando do Zero

### 1. Instalar

```bash
npm install
cd remotion-ad && npm install && cd ..
npx playwright install chromium
```

### 2. Redis

```bash
docker run -d --name redis -p 6379:6379 redis:alpine
```

### 3. Configurar .env

```bash
cp .env.example .env
```

Minimo:
```
TAVILY_API_KEY=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
```

Recomendados:
```
IMAGE_PROVIDER=kie         # ou pollinations (gratis)
KIE_API_KEY=               # se IMAGE_PROVIDER=kie
PEXELS_API_KEY=            # fotos stock gratis
ELEVENLABS_API_KEY=        # narracao de video
FISH_AUDIO_API_KEY=        # fallback Bella para storytelling em PT-BR
```

Publicacao:
```
INSTAGRAM_ACCOUNT_ID=
INSTAGRAM_ACCESS_TOKEN=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
YOUTUBE_REFRESH_TOKEN=
THREADS_USER_ID=
THREADS_ACCESS_TOKEN=
```

### 4. Rodar o bot (PM2)

```bash
# Iniciar via ecosystem
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup

# Reiniciar (apos alterar bot.js ou worker.js)
pm2 restart ecosystem.config.cjs

# Ver status / logs
pm2 list
pm2 logs timesmkt3-bot --lines 30
pm2 logs timesmkt3-worker --lines 30

# Limpar tudo
pm2 delete all
```

Atalho para ambiente local completo:

```bash
./startlocal.sh
```

O script:
- valida `.env`
- instala dependencias se faltarem
- garante o container `redis`
- inicia ou reinicia `timesmkt3-bot` e `timesmkt3-worker` no PM2 sem duplicar processos

Depois no Telegram: `/campanha minha_campanha`

Deploy de VPS mais direto em [deploy/DEPLOY.md](./deploy/DEPLOY.md).

### 5. Teste Guiado No Telegram

Teste simples do fluxo com fallback de pesquisa:

```text
/campanha teste_local --platforms instagram --images 2 --videos 0 --img-source brand --skip-research
```

Quando o bot enviar a confirmaêÂ§êÂ£o, responder:

```text
sim
```

Validar:
- stage 1 avanêÂ§a mesmo com `skip_research`
- o sistema gera `research_results.json` e `creative_brief.json` simulados
- a campanha segue para imagens sem travar no monitor

Teste mais forte para validar mêÂºltiplos skips:

```text
/campanha teste_skips --platforms instagram,threads --images 2 --videos 1 --skip-research --skip-image
```

Validar:
- stage 1 nêÂ£o trava
- stage 2 gera fallback de `skip_image`
- `video_quick` nêÂ£o roda sem `ads` reais
- plataformas continuam com os artefatos simulados

Para acompanhar localmente:

```bash
npx pm2 logs timesmkt3-bot --lines 100
npx pm2 logs timesmkt3-worker --lines 100
```

Teste do lote quick:

```text
/lotequick campanhas c2,c44,c45 fonte solido #0D0D0D modo enxuto
```

Validar:
- o bot mostra `Modo: enxuto`
- campanhas explêÂ­citas sêÂ£o respeitadas
- no `solid`, o `Ad Creative Designer` roda antes do `Video Quick`
- o manifesto do lote êÂ© salvo em `imports/` com `command_text`, `quick_mode`, `source_spec` e `selected_campaigns`

### 5.1 Timeout de aprovacao e retomada

Quando uma etapa exige aprovacao e a resposta nao chega dentro do prazo:

- a tentativa atual da etapa expira
- o job antigo nao e reativado por aprovacao tardia
- o fluxo nao fica preso esperando indefinidamente

Se a aprovacao chegar depois do timeout, o bot informa que ela expirou e que o fluxo ja seguiu adiante.

Para retomar depois:

```text
/continue c0042
```

Ou para refazer uma etapa especifica:

```text
/rerun c0042 video quick
```

### 6. Rodar pipeline manualmente

```bash
# Enfileirar com payload
node pipeline/orchestrator.js --file pipeline/payloads/coldbrew_demo.json
```

### 7. Publicar manualmente

```bash
# Dry run (sem publicar de verdade)
node pipeline/publish_now.js prj/ARCKHÉ/outputs/pascoa_2026-04-20 --dry-run

# Publicar
node pipeline/publish_now.js prj/ARCKHÉ/outputs/pascoa_2026-04-20
```

### 7. Ver providers ativos

```bash
npm run media:status
```

---

## Problemas Comuns

| Problema | Solucao |
|---|---|
| `npm install` falha | Instalar Node.js v18+ |
| Playwright nao renderiza | `npx playwright install chromium` |
| Redis nao conecta | `docker run -d --name redis -p 6379:6379 redis:alpine` |
| Remotion falha | `cd remotion-ad && npm install` |
| ElevenLabs 401 | Verificar key e permissoes em elevenlabs.io |
| Video sai igual ao template | Passar scene_plan.json como argumento no render-video.js |
| Texto sobre rosto | Seguir regras de posicionamento (analisar imagem antes) |
| Instagram token expirado | Renovar a cada 60 dias |
| Aprovacao expirou | Retomar com `/continue CAMPANHA` ou `/rerun CAMPANHA ETAPA` |

---

## Roadmap v5

- ~~Fila multi-campanha por chat no Telegram~~ ê¢â¬â entregue parcialmente via `/loterun` (sêÂ©rie) e `/lotequick` (batch quick). Falta: fila realmente paralela entre chats.
- Status por campanha: `/status` listando mais de uma campanha ativa ou enfileirada no mesmo chat.
- AprovaêÂ§êÂµes por campanha: respostas de aprovacao, `/continue`, `/rerun` e `/cancel` sempre vinculadas explicitamente a uma campanha, sem confundir contextos.
- Publicacao em fila de producao para clips `yt-pub-lives`: permitir enfileirar clips para processamento e publicacao ordenada nesse destino.
- Suporte a OpenRouter no v5: permitir usar OpenRouter no lugar do Claude para os agentes do pipeline (sem mexer no v4), habilitando `/model` com aliases `qwen36`, `qwen35` e `qwen25` e apontando para o `OPENROUTER_BASE_URL`/`OPENROUTER_API_KEY` configurados no `.env`.
- Garantia de êÂ¡udio em Stage 3: renderizadores quick/pro vêÂ£o falhar explicitamente quando a narraêÂ§êÂ£o exigida estiver ausente para que o bot reporte o erro em vez de entregar vêÂ­deos silenciosos.

---

## Documentacao

| Documento | Conteudo |
|---|---|
| **[doc/sistema.md](doc/sistema.md)** | **VisêÂ£o geral pêÂºblica ê¢â¬â comece por aqui** |
| [CLAUDE.md](CLAUDE.md) | Arquitetura tecnica completa + versionamento + operaêÂ§êÂ£o |
| [doc/resumo-projeto.md](doc/resumo-projeto.md) | Resumo do projeto |
| [doc/pipeline-aprovacoes.md](doc/pipeline-aprovacoes.md) | Pipeline e fluxo de aprovacoes |
| [doc/agentes-criacao.md](doc/agentes-criacao.md) | Agentes de criacao (stages 1-3) |
| [doc/agentes-distribuicao.md](doc/agentes-distribuicao.md) | Agentes de plataforma e distribuicao (stages 4-5) |
| [doc/video-pro-pipeline-completo.md](doc/video-pro-pipeline-completo.md) | Video Pro ê¢â¬â pipeline completo |
| [doc/import-worker-campanhas.md](doc/import-worker-campanhas.md) | Comando `/import` ê¢â¬â lotes de assets |
| [doc/modulos.md](doc/modulos.md) | Mapa de todos os mêÂ³dulos (`pipeline/` e `skills/`) |
| [skills/video-art-direction/SKILL.md](skills/video-art-direction/SKILL.md) | Video Art Direction ê¢â¬â 12 presets de estilo visual |

---

Projeto  - ARCKHÉe