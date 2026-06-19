---
execution: inline
agent: squads/instagram-carrossel/agents/paulo-publisher
inputFile: squads/instagram-carrossel/output/final-decision.md
outputFile: squads/instagram-carrossel/output/publicacao.md
---

# Step 12: Paulo Publisher — Preparar e Publicar no Instagram

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/carrossel.md` — caption e hashtags aprovados de Carlos
- `squads/instagram-carrossel/output/final-decision.md` — decisão de publicar do usuário
- `skills/instagram-publisher/SKILL.md` — instruções da skill de publicação

## Instructions

### Process

1. **Executar task preparar-publicacao.md**:
   - Verificar `.env` (credenciais)
   - Verificar pasta `squads/instagram-carrossel/output/{run_id}/images/` (arquivos JPEG)
   - Extrair caption de `carrossel.md`
   - Executar dry-run com o script
   - Apresentar preview completo ao usuário

2. **Aguardar confirmação explícita** do usuário após o preview. Não prosseguir automaticamente — mesmo se dry-run passou.

3. **Executar task publicar-instagram.md** após confirmação:
   - Rodar o script sem `--dry-run`
   - Reportar resultado com URL do post
   - Salvar em `publicacao.md`

### Comando do Script

```bash
# Dry-run (task 1):
node --env-file=.env skills/instagram-publisher/scripts/publish.js \
  --images "squads/instagram-carrossel/output/{run_id}/images/slide-01.jpg,squads/instagram-carrossel/output/{run_id}/images/slide-02.jpg,..." \
  --caption "caption completa" \
  --dry-run

# Publish real (task 2, após confirmação):
node --env-file=.env skills/instagram-publisher/scripts/publish.js \
  --images "squads/instagram-carrossel/output/{run_id}/images/slide-01.jpg,squads/instagram-carrossel/output/{run_id}/images/slide-02.jpg,..." \
  --caption "caption completa"
```

## Output Format

```markdown
## Publicação — [Nome do Carrossel]

### Dry-Run
[resultado do dry-run]

### Preview de Publicação
[preview estruturado]

---
[após confirmação:]

### Resultado Final
Status: ✅ PUBLICADO / ❌ FALHOU
Post URL: https://www.instagram.com/p/XXXXXXXX/
Post ID: XXXXXXXXXXXXXXXXXX
```

## Output Example

```markdown
## Publicação — A Hierarquia de Qualificação

### Dry-Run
📸 Uploading 10 image(s) to catbox.moe...
   [1] https://files.catbox.moe/abc123.jpg
   [2] https://files.catbox.moe/def456.jpg
   ... (10 total)
📦 Creating Instagram media containers...
   Container IDs: 1234, 5678, ... (10 total)
⏳ Waiting for containers to finish processing...
   All containers ready.
🎠 Creating carousel container...
   Carousel container ID: 99887766
✅ DRY RUN complete — skipping final publish call.

### Preview de Publicação
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Plataforma:  Instagram (carrossel)
Conta:       @minimalmarkt
Imagens:     10 slides (slide-01.jpg a slide-10.jpg)
Caption:     287 / 2200 caracteres
Hashtags:    #gestaodetrafego #metaads #trafegopagoparacorretores #mcmv #marketingimobiliario

VALIDAÇÃO
  Formato JPEG:    ✅
  Contagem (2-10): ✅ (10 slides)
  Caption:         ✅
  Credenciais:     ✅
  Rate limit:      0/25 posts usados

DRY-RUN: ✅ Tudo ok. Pronto para publicar.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Aguardando confirmação para publicar no @minimalmarkt.

---

### Resultado Final
Status: ✅ PUBLICADO
Post URL: https://www.instagram.com/p/C4xAbCdEfGh/
Post ID: 17899506834123456
Conta: @minimalmarkt
Rate limit: 1/25 nas últimas 24h
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Publish executado sem dry-run prévio aprovado
2. Publish executado sem confirmação explícita do usuário após o preview

## Quality Criteria

- [ ] Credenciais verificadas antes do dry-run
- [ ] Imagens JPEG em ordem correta confirmadas
- [ ] Dry-run executado e resultado reportado
- [ ] Preview apresentado com todos os campos
- [ ] Confirmação do usuário recebida antes do publish
- [ ] Resultado com URL salvo em publicacao.md
