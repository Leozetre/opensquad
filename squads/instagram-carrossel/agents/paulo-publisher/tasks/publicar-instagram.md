---
task: "Publicar no Instagram"
order: 2
input: |
  - confirmacao: Confirmação explícita do usuário para publicar (após ver o preview do dry-run)
  - images: Caminhos dos arquivos JPEG confirmados na task anterior
  - caption: Caption extraída e validada na task anterior
output: |
  - publicacao: Resultado da publicação com URL/permalink e post ID
---

# Publicar no Instagram

Com a confirmação do usuário em mãos, executar a publicação real no Instagram via Graph API e reportar o resultado completo.

## Process

1. **Confirmar que a autorização foi recebida**: verificar que o usuário disse explicitamente "publicar", "confirmar", "pode publicar" ou equivalente. Se não houver confirmação clara, perguntar antes de continuar.

2. **Executar o publish real** via Bash (sem `--dry-run`):
   ```bash
   node --env-file=.env skills/instagram-publisher/scripts/publish.js \
     --images "caminho/slide-01.jpg,caminho/slide-02.jpg,..." \
     --caption "caption completa aqui"
   ```
   Aguardar o output completo do script.

3. **Capturar o resultado**:
   - **Sucesso**: extrair `Post ID` e `URL` do output do script
   - **Falha**: capturar a mensagem de erro exata, código HTTP (se disponível), e preparar diagnóstico

4. **Reportar o resultado**:

   **Em caso de sucesso:**
   ```
   PUBLICAÇÃO CONCLUÍDA
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Plataforma:  Instagram
   Conta:       @minimalmarkt
   Post URL:    https://www.instagram.com/p/XXXXXXXX/
   Post ID:     17899506834567890
   Publicado:   [timestamp]
   Rate limit:  X/25 posts nas últimas 24h
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

   **Em caso de falha:**
   ```
   FALHA NA PUBLICAÇÃO
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Erro:        [mensagem exata do script]
   HTTP Status: [código se disponível]
   Causa provável: [diagnóstico]
   Solução:     [como resolver]

   O que fazer agora?
   1. Tentar novamente após corrigir o problema
   2. Verificar token expirado (tokens duram 60 dias)
   3. Verificar permissões do app (instagram_content_publish)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

5. **Salvar resultado** em `squads/instagram-carrossel/output/{run_id}/publicacao.md` (mesmo em caso de falha — para histórico).

## Output Format

```markdown
## Resultado da Publicação — [Nome do Carrossel]
**Data/Hora:** [timestamp]
**Status:** ✅ PUBLICADO / ❌ FALHOU

---

[SE PUBLICADO:]
Post URL: https://www.instagram.com/p/XXXXXXXX/
Post ID: XXXXXXXXXXXXXXXXXX
Conta: @minimalmarkt
Rate limit após publicação: X/25 nas últimas 24h

[SE FALHOU:]
Erro: [mensagem exata]
HTTP: [código]
Causa provável: [diagnóstico]
Ação necessária: [solução]
```

## Output Example

```markdown
## Resultado da Publicação — A Hierarquia de Qualificação
**Data/Hora:** 2026-03-26 10:47:32
**Status:** ✅ PUBLICADO

---

Post URL: https://www.instagram.com/p/C4xAbCdEfGh/
Post ID: 17899506834123456
Conta: @minimalmarkt
Rate limit após publicação: 1/25 nas últimas 24h

O carrossel está no ar. 🚀
```

## Quality Criteria

- [ ] Confirmação explícita do usuário verificada antes do publish
- [ ] Comando executado sem `--dry-run`
- [ ] Resultado reportado com URL (se sucesso) ou erro detalhado (se falha)
- [ ] Resultado salvo em `publicacao.md`

## Veto Conditions

Reject and redo if ANY are true:
1. Publish executado sem confirmação explícita do usuário registrada
2. Resultado reportado como "sucesso" sem URL do post
