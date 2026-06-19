---
task: "Otimizar Carrossel (pós-feedback)"
order: 3
input: |
  - carrossel: Carrossel original de criar-carrossel.md
  - revisao: Feedback e score de Renata Revisão (squads/instagram-carrossel/output/{run_id}/revisao.md)
  - feedback_usuario: Comentários adicionais do usuário (se houver)
output: |
  - carrossel_otimizado: Versão revisada do carrossel com todas as correções aplicadas
---

# Otimizar Carrossel (pós-feedback)

Aplicar as correções do feedback de Renata (e do usuário) de forma cirúrgica — sem alterar o que está funcionando. Cada mudança deve responder diretamente a um problema identificado.

## Process

1. **Ler o feedback de Renata completo**: identificar cada ação corretiva numerada. Mapear qual slide/elemento cada ação se refere. Criar checklist mental: "Ação 1 → Slide X → mudar Y para Z".

2. **Ler os comentários do usuário** (se houver no feedback_usuario): priorizar pedidos explícitos do usuário sobre recomendações de Renata quando houver conflito de direção criativa.

3. **Aplicar correções na ordem de impacto**:
   - Primeiro: Condições de veto (hook genérico, case sem número, CTA genérica)
   - Segundo: Critérios com pontuação mais baixa no scorecard
   - Terceiro: Otimizações de texto (excesso de palavras, tom inconsistente)

4. **Preservar o que funciona**: não alterar slides que Renata aprovou ou que o usuário não pediu para mudar. A otimização é cirúrgica — não uma reescrita completa.

5. **Verificar coerência após edições**: garantir que as mudanças não criam inconsistências entre slides. Ex: se mudou o exemplo no slide 4, verificar se o slide 8 (prova) ainda é coerente.

6. **Self-check final**: re-aplicar o checklist de veto de criar-carrossel.md para garantir que nenhuma nova condição de veto foi introduzida.

## Output Format

```markdown
## Carrossel Otimizado: [Nome/Tema]
**Versão:** 2.0
**Baseado em:** Feedback de Renata + [comentários do usuário se houver]

---

**Mudanças aplicadas:**
1. [Slide X]: [o que era] → [o que ficou] — [motivo]
2. [Slide Y]: [o que era] → [o que ficou] — [motivo]
[... listar todas as mudanças ...]

**Sem alteração:** Slides [N, M, P] (aprovados por Renata / não solicitados)

---

**Slide 1 — HOOK**
[texto final]

[... todos os slides com versão final ...]

---

**CAPTION:**
[caption final]

**HASHTAGS:**
[hashtags finais]

---
**Self-check pós-otimização:**
- Condições de veto: ✅ Nenhuma ativa
- Score estimado: [estimativa baseada nas correções]
- Ações de Renata aplicadas: [N/N]
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```markdown
## Carrossel Otimizado: O Mito do Criativo Perfeito
**Versão:** 2.0
**Baseado em:** Feedback de Renata (score 62 → estimado 82) + sem comentários adicionais

---

**Mudanças aplicadas:**
1. Slide 3: removido texto genérico "melhores resultados" → substituído por "CPL 50% menor" — motivo: veto de vagueza identificado por Renata
2. Slide 8 (prova): "cliente obteve bom retorno" → "CPL: R$68 → R$31 em 3 semanas" — motivo: ação corretiva #1 de Renata (prova sem métrica)
3. Slide 10 (CTA forte): "fale conosco" → "Diagnóstico gratuito → link na bio. 3 vagas abertas." — motivo: ação corretiva #3 de Renata (CTA vaga)

**Sem alteração:** Slides 1, 2, 4, 5, 6, 7, 9 (aprovados por Renata)

---

**Slide 1 — HOOK**
Já trocou criativo 10x e o ROAS não mudou?
O problema está 2 camadas antes.

[... slides 2-7 sem alteração ...]

**Slide 8 — PROVA**
Paramos de trocar criativo.
Revisamos a oferta de um cliente imobiliário.
CPL: R$68 → R$31 em 3 semanas.
Sem mexer em nenhum criativo.

[... slide 9 sem alteração ...]

**Slide 10 — CTA FORTE**
Gerenciamos tráfego para imobiliárias,
clínicas e e-commerce em todo o Brasil.
Diagnóstico gratuito → link na bio
3 vagas abertas este mês.

---

**CAPTION:**
[caption mantida com ajuste na linha de CTA]

**HASHTAGS:**
#gestaodetrafego #metaads #trafegopagoavancado #roas #marketingdigital

---
**Self-check pós-otimização:**
- Condições de veto: ✅ Nenhuma ativa
- Score estimado: 82-85 (baseado nas correções aplicadas)
- Ações de Renata aplicadas: 3/3
```

## Quality Criteria

- [ ] Todas as ações corretivas de Renata aplicadas (ou justificada a exceção)
- [ ] Slides não alterados preservados na íntegra
- [ ] Nenhuma condição de veto ativa após otimização
- [ ] Mudanças documentadas com antes/depois e motivo
- [ ] Self-check pós-otimização preenchido

## Veto Conditions

Reject and redo if ANY are true:
1. Ação corretiva de Renata não aplicada sem justificativa explícita
2. Condição de veto ativa após otimização (significa que a correção foi insuficiente)
