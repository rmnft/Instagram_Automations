# PRD — Instagram Auto-Commenter

## Sistema de Comentários Automáticos com Anti-Detecção

**n8n + Apify + Instagrapi**

| Campo | Valor |
|-------|-------|
| Projeto | AILA – AutoComment |
| Versão | 1.0 |
| Data | 17/03/2026 |
| Autor | Rafael Meres (AILA) |
| Stack | n8n + Apify API + Instagrapi (Python) |
| Risco | ⚠️ Médio-Alto (API não-oficial) |
| Status | Pronto para Implementação |

---

## 1. Visão Geral

Sistema automático que monitora contas específicas do Instagram, detecta novos posts via Apify, e comenta automaticamente usando Instagrapi (Python). Construído com estratégias avançadas de anti-detecção para minimizar riscos de bloqueio. Completamente separado do sistema de postagem automática.

### 1.1 Arquitetura em 3 Camadas

```
CAMADA 1: DETECÇÃO (100% Segura)
  Schedule Trigger (20 min) → Apify API (scrape posts) → Sheets (filtro)

CAMADA 2: ANTI-DETECÇÃO (Engine Python)
  Limite diário → Delay gaussiano → Template randomizado → Humanização

CAMADA 3: EXECUÇÃO + LOG
  Instagrapi (comentar) → Sheets (log) → Error handling → Notificação
```

### 1.2 Pré-requisitos

- n8n self-hosted com acesso a terminal/Python
- Python 3.9+ com Instagrapi instalado no servidor
- Conta Apify (Free = $5/mês, suficiente pra ~1.800 scrapes)
- Conta Instagram SECUNDÁRIA dedicada (NUNCA a principal)
- (Recomendado) Proxy residencial brasileiro ($5-15/mês)

> ⚠️ **AVISO CRÍTICO**: Este sistema usa a API privada do Instagram (Instagrapi), o que viola os Termos de Serviço. A conta pode sofrer action blocks (24-48h) ou banimento. USE EXCLUSIVAMENTE uma conta secundária. NUNCA coloque sua conta principal.

---

## 2. Sistema Anti-Detecção (7 Estratégias)

Cada estratégia simula comportamento humano e reduz drasticamente o risco de detecção.

### 2.1 Warm-up Progressivo (Limites Diários)

Contas novas que comentam muito são bloqueadas imediatamente. O sistema escala gradualmente:

| Semana | Coment/Dia | Intervalo Mín | Descrição |
|--------|-----------|---------------|-----------|
| Semana 1 | 3-5 | 10-20 min | Aquecimento. Use a conta manualmente também. |
| Semana 2 | 5-8 | 8-15 min | Aumento gradual. Misture com atividade orgânica. |
| Semana 3 | 8-12 | 5-12 min | Ritmo intermediário. Monitore action blocks. |
| Semana 4+ | 12-20 | 4-10 min | Velocidade de cruzeiro. Máximo seguro. |

> 💡 **Regra de Ouro**: NUNCA ultrapasse 20 comentários/dia. Se receber action block, pause 48h e reduza o limite pela metade.

### 2.2 Delays com Distribuição Gaussiana

Intervalos fixos são facilmente detectados. O sistema usa distribuição normal (bell curve):

```python
def human_delay(min_sec=45, max_sec=180):
    mean = (min_sec + max_sec) / 2
    std_dev = (max_sec - min_sec) / 6
    delay = random.gauss(mean, std_dev)
    delay = max(min_sec, min(max_sec, delay))
    delay += random.uniform(-3, 3)  # micro-variação
    time.sleep(max(10, delay))
```

| Ação | Min (s) | Max (s) | Média |
|------|---------|---------|-------|
| Entre comentários | 45 | 180 | ~112s |
| Após login | 10 | 30 | ~20s |
| Pré-comentário | 5 | 15 | ~10s |
| Após rate limit | 3600 | 7200 | ~1.5h |

### 2.3 Templates de Comentário (3 Camadas)

O motor NUNCA envia o mesmo texto duas vezes. Sistema de 3 camadas:

#### Camada 1: 20+ Templates Base (na planilha Google Sheets)

| Categoria | Exemplo |
|-----------|---------|
| Elogio | `{emoji} Que conteúdo incrível!` |
| Engajamento | `Nossa, {exclamacao}! Preciso compartilhar` |
| Pergunta | `Amei! {pergunta}` |
| Reação curta | `{emoji}{emoji} {reacao}` |
| Opinião | `Concordo {intensidade}! {complemento}` |
| Surpresa | `{exclamacao}! Não esperava isso {emoji}` |

#### Camada 2: Variáveis Intercambiáveis

```python
VARS = {
    "emoji": ["🔥","🙌","❤️","💯","😍","😱","✨","👏","🚀","💥","🏆","⚡","💫","🤩"],
    "exclamacao": ["caramba","nossa","mano","velho","cara","uau","eita","pô","putz"],
    "reacao": ["Sensacional","Arrasou","Incrível","Top demais","Que show",
               "Perfeito","Maravilhoso","Genial","Espetacular","Tá demais"],
    "pergunta": ["Como faz?","Onde foi?","Conta mais!","Tem mais?","Sério?"],
    "intensidade": ["demais","muito","total","completamente","100%"],
    "complemento": ["Conteúdo top.","Sempre entregando.","Continue assim!"],
}
```

#### Camada 3: Humanização Pós-Processamento

- 30% chance: remover pontuação final
- 15% chance: tudo minúsculo
- 10% chance: adicionar "kkkk" (estilo BR)
- 8% chance: emoji extra aleatório no final
- 25% chance: espaço duplo antes de emoji

> 🎯 **Resultado**: 20 templates × 14 emojis × 9 exclamações × 10 reações × humanização = **100.000+ combinações únicas**.

### 2.4 Persistência de Sessão

O sistema NUNCA faz login repetido. Reutiliza session file da Instagrapi, salvando cookies e tokens. Login múltiplo é um dos maiores red flags para o Instagram.

### 2.5 Janela de Atividade

Opera apenas entre 8h e 23h (horário de Brasília). 70% dos comentários concentrados nos horários de pico (12-13h e 18-21h). Posts fora da janela são enfileirados.

```python
ACTIVITY_WINDOW = {
    "start_hour": 8,
    "end_hour": 23,
    "timezone": "America/Sao_Paulo",
    "peak_hours": [12, 13, 18, 19, 20, 21],
    "peak_probability": 0.7
}
```

### 2.6 Detecção de Action Blocks

O script captura erros específicos da Instagrapi e reage automaticamente:

| Erro | Ação | Pausa | Novo Limite |
|------|------|-------|-------------|
| PleaseWaitFewMinutes | Pausar workflow | 1-2 horas | Reduz 50% por 3 dias |
| FeedbackRequired | Pausar + notificar | 24-48 horas | Reduz 50% por 7 dias |
| ChallengeRequired | PARAR + alerta urgente | Indefinido | Resolver manual |
| LoginRequired | Re-login automático | 30 segundos | Mantém limite |

### 2.7 Proxy Residencial (Recomendado)

O IP do servidor VPS é facilmente identificado como datacenter. Um proxy residencial brasileiro faz o tráfego parecer vir de uma conexão doméstica real. Provedores sugeridos: Bright Data, IPRoyal, Smartproxy. Custo: $5-15/mês.

```python
cl.set_proxy("http://user:pass@br-residential.example.com:8080")
```

---

## 3. Configurações Manuais (Passo a Passo)

Tempo estimado: 45-60 minutos.

### Passo 1 — Criar Conta Apify + Obter Token

1. Acesse [apify.com](https://apify.com) e crie uma conta (plano Free = $5/mês de créditos)
2. Vá em **Settings → Integrations** e copie seu **API Token**
3. O Actor que usaremos: `apify/instagram-post-scraper` (já incluso)

### Passo 2 — Instalar Python + Instagrapi

No terminal do servidor n8n:

```bash
# Instalar instagrapi
pip install instagrapi

# Criar diretórios
mkdir -p /home/n8n/scripts/instagram
mkdir -p /home/n8n/sessions
chmod 700 /home/n8n/sessions
```

### Passo 3 — Criar Script commenter.py

Salve o script completo da **Seção 5** em `/home/n8n/scripts/instagram/commenter.py`:

```bash
chmod +x /home/n8n/scripts/instagram/commenter.py
```

### Passo 4 — Criar Planilha Google Sheets (3 Abas)

#### Aba 1: `contas_alvo`

| Coluna | Nome | Descrição |
|--------|------|-----------|
| A | username | @ da conta (sem @). Ex: gossipdodia |
| B | ativo | TRUE ou FALSE |
| C | categoria | Categoria do template preferível |
| D | ultimo_post_id | Preenchido pelo n8n (controle) |

#### Aba 2: `log_comentarios`

| Coluna | Nome | Descrição |
|--------|------|-----------|
| A | data_hora | Timestamp do comentário |
| B | conta_alvo | Username da conta alvo |
| C | post_id | ID do post comentado |
| D | post_url | URL do post |
| E | comentario | Texto exato enviado |
| F | status | sucesso / erro / action_block |
| G | erro_msg | Detalhe do erro (se houver) |

#### Aba 3: `templates`

| Coluna | Nome | Descrição |
|--------|------|-----------|
| A | categoria | elogio / engajamento / pergunta / reacao / etc |
| B | template | Texto com variáveis. Ex: `{emoji} Que top!` |
| C | ativo | TRUE / FALSE |

### Passo 5 — Configurar Credentials no n8n

- **Google OAuth2**: Reutilize a mesma do workflow de postagem
- **Apify API (Header Auth)**: Header = `Authorization`, Value = `Bearer SEU_APIFY_TOKEN`
- **Instagram**: Salve `IG_USERNAME` e `IG_PASSWORD` como **Variables do n8n** (Settings → Variables)

> 🔒 **NUNCA** coloque a senha do Instagram em plain text no workflow. Use variáveis de ambiente do n8n. O workflow é exportável e a senha ficaria exposta.

### Passo 6 — Criar Conta Instagram Secundária

1. Crie uma nova conta Instagram (use email e telefone diferentes)
2. Complete o perfil (foto, bio, alguns posts)
3. **Use manualmente por 7 dias** antes de ativar a automação
4. Siga contas, curta posts, comente manualmente — construa "trust score"

### Passo 7 — Montar Workflow no n8n

Monte os 14 nodes conforme **Seção 4**.

### Passo 8 — Teste Manual

Execute o workflow uma vez manualmente. Verifique se o comentário apareceu no Instagram. Se funcionar, ative o workflow.

---

## 4. Workflow n8n — 14 Nodes

### Node 1: Schedule Trigger

- **Tipo**: Schedule Trigger
- **Intervalo**: A cada 20 minutos
- **Janela**: 8h às 23h (controlada pelo Node 2)

### Node 2: IF — Janela de Atividade

- **Tipo**: IF
- **Condição**: `{{ $now.hour >= 8 && $now.hour < 23 }}`
- Se FALSE: para aqui. Se TRUE: continua.

### Node 3: Google Sheets — Ler Contas Alvo

- **Tipo**: Google Sheets (Read Rows)
- **Aba**: `contas_alvo`
- **Filtro**: `ativo = TRUE`
- Retorna a lista de usernames a monitorar.

### Node 4: Split In Batches

- **Tipo**: Split In Batches
- **Batch Size**: 1 (processa uma conta por vez)

### Node 5: HTTP Request — Apify Scrape

- **Tipo**: HTTP Request
- **Método**: POST
- **URL**: `https://api.apify.com/v2/acts/apify~instagram-post-scraper/run-sync-get-dataset-items?token=APIFY_TOKEN`

**Body (JSON):**

```json
{
  "username": ["{{ $json.username }}"],
  "resultsLimit": 3
}
```

Retorna os 3 posts mais recentes da conta. `resultsLimit: 3` mantém o custo mínimo.

### Node 6: Code — Filtrar Posts Novos

- **Tipo**: Code (JavaScript)

Compara os posts retornados com o `ultimo_post_id` da planilha. Só passa adiante posts não comentados:

```javascript
const lastId = $input.first().json.ultimo_post_id || '';
const posts = $input.all().map(i => i.json);
const newPosts = posts.filter(p => p.id !== lastId);

if (newPosts.length === 0) return [];
return [{ json: newPosts[0] }];
```

### Node 7: Google Sheets — Verificar Duplicata

- **Tipo**: Google Sheets (Search Rows)
- **Aba**: `log_comentarios`
- **Busca**: `post_id = {{ $json.id }}`

### Node 8: IF — Já Comentou?

Se a busca retornou resultado: **STOP**. Se vazio: continua pro comentário.

### Node 9: Wait — Delay Aleatório

- **Tipo**: Wait
- **Tempo**: `{{ Math.floor(Math.random() * 135) + 45 }}` segundos (45s a 180s)

### Node 10: Execute Command — Instagrapi

- **Tipo**: Execute Command
- **Comando**:

```bash
python3 /home/n8n/scripts/instagram/commenter.py \
  --media-code "{{ $json.shortCode }}" \
  --target-user "{{ $json.ownerUsername }}"
```

Retorna JSON no stdout: `{ success, comment_text, error, action }`

### Node 11: IF — Sucesso?

- **TRUE**: Nodes 12 + 13 (registrar sucesso)
- **FALSE**: Node 14 (protocolo de recuperação)

### Node 12: Sheets — Log do Comentário

- **Tipo**: Google Sheets (Append Row)
- **Aba**: `log_comentarios`
- Registra: data_hora, conta_alvo, post_id, post_url, comentário enviado, status

### Node 13: Sheets — Atualizar ultimo_post_id

- **Tipo**: Google Sheets (Update Row)
- **Aba**: `contas_alvo`
- Atualiza o campo `ultimo_post_id` com o ID do post recém-processado.

### Node 14: Error Handler

Branch do Node 11 quando `success = false`:

- `rate_limit` → Wait 2h → continua
- `action_block` → Desativa workflow + notificação Telegram
- `challenge` → Desativa + alerta URGENTE (resolver manualmente)

---

## 5. Script Python Completo (commenter.py)

Salvar em `/home/n8n/scripts/instagram/commenter.py` — `chmod +x`

```python
#!/usr/bin/env python3
"""Instagram Auto-Commenter - AILA"""
import argparse, json, os, random, sys, time
from datetime import datetime
from instagrapi import Client
from instagrapi.exceptions import (
    ChallengeRequired, FeedbackRequired,
    PleaseWaitFewMinutes, LoginRequired)

SESSION = "/home/n8n/sessions/ig_session.json"
COUNTER = "/home/n8n/sessions/daily_counter.json"
DAILY_LIMIT = 15  # ajustar no warm-up

TEMPLATES = [
    "{emoji} Que conteúdo incrível!",
    "Nossa, {exclamacao}! {reacao}",
    "{emoji} {reacao}! Amei demais",
    "{reacao} {emoji}{emoji}",
    "Amei! {pergunta}",
    "{emoji} Top demais esse conteúdo",
    "{exclamacao}! {complemento}",
    "{emoji} {reacao}, {complemento}",
    "Que {exclamacao}! {emoji} {complemento}",
    "{reacao}! {pergunta}",
    "{emoji} Simplesmente {reacao}",
    "Isso tá {intensidade} bom {emoji}",
    "{exclamacao}, que post! {emoji}",
    "Adorei {intensidade}! {emoji}",
    "{emoji}{emoji} {reacao}!!!",
    "Isso sim é conteúdo {emoji}",
    "{reacao}! Sempre surpreendendo {emoji}",
    "Melhor post do dia {emoji}",
    "{exclamacao}! Não canso de ver {emoji}",
    "Que {intensidade} bom! {emoji} {complemento}",
]

VARS = {
    "emoji": ["🔥","🙌","❤️","💯","😍","😱","✨","👏","🚀","💥","🏆","⚡","💫","🤩"],
    "exclamacao": ["caramba","nossa","mano","velho","cara","uau","eita"],
    "reacao": ["Sensacional","Arrasou","Incrível","Top demais","Que show",
               "Perfeito","Maravilhoso","Genial","Espetacular","Tá demais"],
    "pergunta": ["Como faz?","Onde foi?","Conta mais!","Tem mais?","Sério?"],
    "intensidade": ["demais","muito","total","completamente","100%"],
    "complemento": ["Conteúdo top.","Sempre entregando.","Continue assim!"],
}


def get_daily_count():
    if not os.path.exists(COUNTER):
        return 0
    with open(COUNTER) as f:
        data = json.load(f)
    if data.get("date") != datetime.now().strftime("%Y-%m-%d"):
        return 0
    return data.get("count", 0)


def increment():
    today = datetime.now().strftime("%Y-%m-%d")
    c = get_daily_count() + 1
    with open(COUNTER, "w") as f:
        json.dump({"date": today, "count": c}, f)
    return c


def build_comment():
    t = random.choice(TEMPLATES)
    for k, opts in VARS.items():
        while '{' + k + '}' in t:
            t = t.replace('{' + k + '}', random.choice(opts), 1)
    return humanize(t)


def humanize(t):
    if random.random() < 0.3 and t.endswith(('!', '.')):
        t = t[:-1]
    if random.random() < 0.15:
        t = t.lower()
    if random.random() < 0.10:
        t += ' ' + 'k' * random.randint(3, 6)
    if random.random() < 0.08:
        t += ' ' + random.choice(['😂','🙏','💜','✌️'])
    return t


def get_client():
    u = os.environ.get("IG_USERNAME")
    pw = os.environ.get("IG_PASSWORD")
    if not u or not pw:
        raise ValueError("IG_USERNAME/IG_PASSWORD required")

    cl = Client()
    cl.set_locale('pt_BR')
    cl.set_timezone_offset(-3 * 3600)

    # DESCOMENTAR para usar proxy residencial:
    # cl.set_proxy("http://user:pass@proxy-br:8080")

    if os.path.exists(SESSION):
        cl.load_settings(SESSION)
        try:
            cl.login(u, pw)
            cl.get_timeline_feed()
        except Exception:
            os.remove(SESSION)
            cl.login(u, pw)
    else:
        cl.login(u, pw)

    cl.dump_settings(SESSION)
    return cl


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--media-code", required=True)
    ap.add_argument("--target-user", required=True)
    args = ap.parse_args()

    # Checar limite diário
    if get_daily_count() >= DAILY_LIMIT:
        print(json.dumps({
            "success": False,
            "error": "daily_limit",
            "message": f"Limite atingido: {get_daily_count()}/{DAILY_LIMIT}"
        }))
        return

    # Pre-delay humanizado
    time.sleep(random.uniform(5, 15))

    # Gerar comentário
    txt = build_comment()

    try:
        cl = get_client()
        mid = cl.media_pk_from_code(args.media_code)
        r = cl.media_comment(mid, txt)
        c = increment()

        print(json.dumps({
            "success": True,
            "comment_id": str(r.pk),
            "comment_text": txt,
            "target_user": args.target_user,
            "daily_count": c
        }))

    except PleaseWaitFewMinutes:
        print(json.dumps({
            "success": False,
            "error": "rate_limit",
            "action": "pause_2h",
            "comment_text": txt
        }))

    except FeedbackRequired as e:
        print(json.dumps({
            "success": False,
            "error": "action_block",
            "action": "pause_48h",
            "message": str(e)
        }))

    except ChallengeRequired:
        print(json.dumps({
            "success": False,
            "error": "challenge",
            "action": "manual_intervention"
        }))

    except LoginRequired:
        if os.path.exists(SESSION):
            os.remove(SESSION)
        print(json.dumps({
            "success": False,
            "error": "session_expired",
            "action": "relogin"
        }))

    except Exception as e:
        print(json.dumps({
            "success": False,
            "error": "unknown",
            "message": str(e)
        }))


if __name__ == "__main__":
    main()
```

---

## 6. Custos Estimados

| Item | Custo | Detalhes |
|------|-------|----------|
| Apify | ~$0-2/mês | Free tier $5. ~2k resultados/dia = coberto |
| n8n | Já possui | Self-hosted |
| Proxy BR | $5-15/mês | Recomendado. Bright Data / IPRoyal |
| Google Sheets | Gratuito | Dentro do free tier |
| **TOTAL** | **$5-17/mês** | Custo mínimo operacional |

---

## 7. Checklist Final

- [ ] Conta Apify criada + API Token copiado
- [ ] Python 3.9+ instalado no servidor n8n
- [ ] `pip install instagrapi` executado
- [ ] Conta Instagram SECUNDÁRIA criada e aquecida (7 dias manual)
- [ ] Script `commenter.py` salvo + `chmod +x`
- [ ] `IG_USERNAME` e `IG_PASSWORD` nas Variables do n8n
- [ ] Planilha com 3 abas criada (contas_alvo, log_comentarios, templates)
- [ ] Mínimo 20 templates cadastrados
- [ ] Contas alvo cadastradas com `ativo = TRUE`
- [ ] Credential Apify Header Auth no n8n
- [ ] Credential Google OAuth2 no n8n
- [ ] 14 nodes do workflow montados
- [ ] `DAILY_LIMIT = 3` (warm-up semana 1)
- [ ] Teste manual executado com sucesso
- [ ] (Opcional) Proxy residencial configurado
- [ ] (Opcional) Notificação Telegram para alertas
- [ ] Workflow ativado (toggle ON)

---

## 8. Referências

- Apify Instagram Post Scraper: https://apify.com/apify/instagram-post-scraper
- Apify API: https://docs.apify.com/api/v2
- Instagrapi Docs: https://subzeroid.github.io/instagrapi/
- Instagrapi GitHub: https://github.com/subzeroid/instagrapi
- n8n Execute Command: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executecommand/
