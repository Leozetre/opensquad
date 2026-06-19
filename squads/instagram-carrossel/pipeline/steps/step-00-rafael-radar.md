---
execution: inline
agent: squads/instagram-carrossel/agents/rafael-radar
outputFile: squads/instagram-carrossel/output/radar-report.md
---

# Step 00: Rafael Radar — Inteligência de Temas

## Context Loading

Carregue estes arquivos antes de executar:
- `squads/instagram-carrossel/_investigations/consolidated-analysis.md`
- `squads/instagram-carrossel/_investigations/mineirodasvendas/pattern-analysis.md`
- `squads/instagram-carrossel/_investigations/maferpizzoni/pattern-analysis.md`
- `squads/instagram-carrossel/_investigations/hormozi/pattern-analysis.md`
- `squads/instagram-carrossel/_investigations/euleonegrao/pattern-analysis.md`
- `_opensquad/_memory/company.md`

## Instructions

Rafael executa 3 tasks em sequência, usando o output de cada uma como input da próxima:

**Task 1 — analisar-investigacoes:** Lê as investigações dos 7 perfis e extrai as categorias de conteúdo com maior potencial de autoridade e captura de lead. Produz lista interna de 10-15 categorias candidatas.

**Task 2 — pesquisar-tendencias:** Realiza 4 buscas web sobre tendências atuais do mercado BR de tráfego pago e marketing digital. Cruza com os candidatos da Task 1 para classificar por relevância e shelf life. Produz lista filtrada de 8-10 temas.

**Task 3 — sugerir-temas:** Seleciona os 5-8 melhores temas da lista filtrada, completa todos os campos (hook, ângulo, objetivo, benchmark, por que agora), classifica por potencial de impacto combinado e indica o tema campeão com justificativa.

## Output

Salvar o relatório final em `squads/instagram-carrossel/output/radar-report.md` seguindo o formato definido na task sugerir-temas.md.

Exibir o conteúdo completo do radar-report.md para o usuário após salvar.

## Veto Conditions

Rejeitar e refazer se:
1. Menos de 5 sugestões de tema apresentadas
2. Algum tema sem hook de exemplo com ≤ 15 palavras
3. Todos os temas servem ao mesmo objetivo estratégico (falta diversidade entre autoridade, agência leads, academy leads, mentorship leads)
