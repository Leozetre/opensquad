---
task: "Preparar Publicação"
order: 1
input: |
  - carrossel_md: Caption e conteúdo aprovados (squads/instagram-carrossel/output/{run_id}/carrossel.md)
  - images_dir: Pasta com os slides exportados como JPEG (squads/instagram-carrossel/output/{run_id}/images/)
output: |
  - preview: Preview estruturado para aprovação + resultado do dry-run
---

# Preparar Publicação

Verificar todos os requisitos técnicos, extrair a caption, executar o dry-run e apresentar o preview completo para aprovação do usuário.

## Process

1. **Verificar credenciais no `.env`**: confirmar que o arquivo `.env` existe na raiz do projeto e contém `INSTAGRAM_ACCESS_TOKEN` e `INSTAGRAM_USER_ID` com valores não-vazios.
   - Se faltar: **parar aqui** e apresentar o guia de configuração (ver seção abaixo).
   - Se ok: continuar.

2. **Verificar imagens na pasta**: listar arquivos em `squads/instagram-carrossel/output/{run_id}/images/`.
   - Se a pasta não existe ou está vazia: instruir o usuário a exportar os slides HTML como JPEG (ver instrução de exportação abaixo) e **pausar** aguardando confirmação.
   - Se existem arquivos PNG: avisar que Instagram requer JPEG e instruir conversão.
   - Se existem arquivos JPEG: listar ordenados por nome, confirmar contagem (deve ser 2-10).

3. **Extrair a caption**: ler `carrossel.md`, localizar a seção `**CAPTION:**` e extrair o texto. Contar os caracteres (máximo 2200). Se ultrapassar, apresentar o problema ao usuário com opções antes de continuar.

4. **Executar dry-run** via Bash:
   ```bash
   node --env-file=.env skills/instagram-publisher/scripts/publish.js \
     --images "squads/instagram-carrossel/output/{run_id}/images/slide-01.jpg,squads/instagram-carrossel/output/{run_id}/images/slide-02.jpg,..." \
     --caption "caption aqui" \
     --dry-run
   ```
   Aguardar o resultado. Reportar cada etapa (upload catbox.moe, criação de containers, status FINISHED).

5. **Apresentar o preview completo** baseado no resultado do dry-run:
   ```
   PREVIEW DE PUBLICAÇÃO
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Plataforma:  Instagram (carrossel)
   Conta:       @minimalmarkt
   Imagens:     N slides
     1. slide-01.jpg
     2. slide-02.jpg
     ...
   Caption:     XXX / 2200 caracteres
   Hashtags:    #tag1 #tag2 ...

   VALIDAÇÃO
     Formato JPEG:     ✅
     Contagem (2-10):  ✅
     Caption:          ✅
     Credenciais:      ✅
     Rate limit:       X/25 posts usados

   DRY-RUN
     Upload imagens:   ✅ (N/N enviadas ao catbox.moe)
     Containers:       ✅ (N/N FINISHED)
     Carrossel:        ✅ (container pronto)
     Publicação:       — (dry-run, não publicado)

   Status: Pronto para publicar. Aguardando confirmação.
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

---

### Instrução de Exportação de HTML para JPEG

Se as imagens não existirem ainda, instruir o usuário:

```
Para exportar os slides HTML como JPEG:

Opção 1 — Chrome (mais rápido):
1. Abra cada slide HTML no Chrome
2. F12 → Toggle Device Toolbar (Ctrl+Shift+M)
3. Defina 1080 x 1350px nas dimensões
4. Botão direito na página → "Capture screenshot"
5. O Chrome salva como PNG — renomeie para .jpg
   (ou converta usando: mogrify -format jpg *.png)

Opção 2 — Extensão "GoFullPage" ou "Full Page Screenshot"
  Captura automática na dimensão correta.

Salve os arquivos como:
  squads/instagram-carrossel/output/{run_id}/images/slide-01.jpg
  squads/instagram-carrossel/output/{run_id}/images/slide-02.jpg
  ... (numerados em ordem)

Quando os arquivos estiverem prontos, me avise para continuar.
```

---

### Guia de Configuração do `.env`

Se `.env` não estiver configurado:

```
Para publicar no Instagram, você precisa configurar 2 variáveis no arquivo .env:

1. Crie (ou abra) o arquivo .env na raiz do projeto
2. Adicione:
   INSTAGRAM_ACCESS_TOKEN=seu_token_aqui
   INSTAGRAM_USER_ID=seu_user_id_aqui

Para obter esses valores:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INSTAGRAM_ACCESS_TOKEN (token de 60 dias):
  1. Acesse developers.facebook.com → seu app → Graph API Explorer
  2. Selecione o app no dropdown
  3. Clique "Gerar token de acesso"
  4. Ative: instagram_content_publish + instagram_basic + pages_read_engagement
  5. Clique "Gerar token" e autorize
  6. Converta para token longo (60 dias) com GET:
     https://graph.facebook.com/oauth/access_token
       ?grant_type=fb_exchange_token
       &client_id={APP_ID}
       &client_secret={APP_SECRET}
       &fb_exchange_token={TOKEN_CURTO}
  7. Copie o access_token da resposta

INSTAGRAM_USER_ID:
  1. No Graph API Explorer com o token acima, faça GET em /me/accounts
  2. Localize sua Página do Facebook na resposta e anote o id
  3. Faça GET em /{page-id}?fields=instagram_business_account
  4. Copie o id dentro de instagram_business_account

Quando o .env estiver configurado, me avise para continuar.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Output Format

```markdown
## Preparação de Publicação — [Nome do Carrossel]

### Status das Verificações
- Credenciais (.env): ✅ / ❌ [instrução]
- Imagens JPEG: ✅ [N arquivos] / ❌ [instrução]
- Caption: ✅ [N/2200 chars] / ❌ [instrução]

### Resultado do Dry-Run
[output do script ou erro]

### Preview de Publicação
[preview estruturado conforme template]

**Aguardando confirmação para publicar.**
```

## Quality Criteria

- [ ] Credenciais verificadas antes de executar qualquer script
- [ ] Imagens JPEG confirmadas em ordem correta
- [ ] Caption extraída e contagem de chars verificada
- [ ] Dry-run executado com sucesso (ou erro reportado com causa)
- [ ] Preview completo apresentado com todos os campos

## Veto Conditions

Reject and redo if ANY are true:
1. Dry-run executado sem verificar credenciais no .env primeiro
2. Preview apresentado sem resultado do dry-run (não é válido mostrar preview de um dry-run que não rodou)
