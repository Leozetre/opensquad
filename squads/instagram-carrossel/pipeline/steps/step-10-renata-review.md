---
execution: inline
agent: squads/instagram-carrossel/agents/renata-revisao
inputFile: squads/instagram-carrossel/output/slides.html
outputFile: squads/instagram-carrossel/output/revisao.md
---

# Step 10: Renata Revisão — Avaliar e Gerar Feedback

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/carrossel.md` — texto completo do carrossel
- `squads/instagram-carrossel/output/slides.html` — slides HTML/CSS de Débora
- `squads/instagram-carrossel/pipeline/data/quality-criteria.md` — scorecard e critérios
- `squads/instagram-carrossel/pipeline/data/anti-patterns.md` — condições de veto e erros
- `squads/instagram-carrossel/_investigations/consolidated-analysis.md` — benchmarks dos 7 perfis

## Instructions

### Process

1. **Executar task avaliar-conteudo.md**: verificar condições de veto, depois calcular score para os 7 critérios (Hook de Impacto, Especificidade, Estrutura Narrativa, Voz da Marca, CTA Funcional, Design Legível, Coerência Visual). Apresentar scorecard completo.

2. **Executar task gerar-feedback.md**: com base no scorecard, emitir veredicto (APROVADO / APROVADO COM RESSALVAS / REJEITADO) com justificativa e feedback específico.

3. **Em caso de REJEITADO**: listar 3-5 ações corretivas em ordem de prioridade, com slide/elemento identificado, antes/depois claro, e score estimado pós-correção.

## Output Format

```markdown
## Revisão — [Nome do Carrossel]

### Veto Check
[tabela de condições de veto]

**Resultado:** SEM VETO / VETO ATIVO em [...]

---

### Scorecard
| Critério | Peso | Score | Justificativa |
|----------|------|-------|---------------|
| Hook de Impacto | 20 | X/20 | ... |
| Especificidade | 15 | X/15 | ... |
| Estrutura Narrativa | 15 | X/15 | ... |
| Voz da Marca | 15 | X/15 | ... |
| CTA Funcional | 15 | X/15 | ... |
| Design Legível | 10 | X/10 | ... |
| Coerência Visual | 10 | X/10 | ... |
| **TOTAL** | **100** | **XX/100** | |

---

## VEREDICTO: [✅ APROVADO | ⚠️ APROVADO COM RESSALVAS | ❌ REJEITADO]

[justificativa]

[se APROVADO: pontos fortes + sugestões opcionais]
[se REJEITADO: ações corretivas numeradas + score estimado pós-correção]
```

## Output Example

```markdown
## Revisão — A Hierarquia de Qualificação

### Veto Check
| Condição | Status |
|----------|--------|
| Hook genérico | ✅ Sem veto |
| Prova sem métrica | ✅ Sem veto |
| CTA genérica | ✅ Sem veto |
| Tom de guru | ✅ Sem veto |
| +5 slides com >35 palavras | ✅ Sem veto |
| Sem referência BR | ✅ Sem veto |

**Resultado:** SEM VETO

---

### Scorecard
| Critério | Peso | Score | Justificativa |
|----------|------|-------|---------------|
| Hook de Impacto | 20 | 19/20 | Pergunta de identificação perfeita. Promete framework específico ("4 camadas"). |
| Especificidade | 15 | 15/15 | CPL R$68→R$27 + leads 6→42. Métricas duplas. |
| Estrutura Narrativa | 15 | 14/15 | Fluxo excelente. Slide 3 poderia reforçar urgência. |
| Voz da Marca | 15 | 14/15 | Tom direto-técnico consistente. Anti-guru presente. |
| CTA Funcional | 15 | 15/15 | "Comente CPL" + diagnóstico. Dupla perfeita. |
| Design Legível | 10 | 9/10 | Fontes corretas. Hierarquia clara. |
| Coerência Visual | 10 | 10/10 | Paleta consistente, rodapé em todos os slides. |
| **TOTAL** | **100** | **96/100** | |

---

## VEREDICTO: ✅ APROVADO

Score 96/100, sem condições de veto. O carrossel segue os padrões de alta performance dos benchmarks analisados — especialmente a dupla de métricas na prova (CPL + volume de leads) que está presente nos posts de maior engajamento de @mineirodasvendas e @hormozi.

### Pontos Mais Fortes
1. **Prova dupla (Slide 8)**: CPL + volume de leads em um slide — melhor do que 1 única métrica
2. **Hook com framework prometido**: "4 camadas antes do clique" cria expectativa clara e alta probabilidade de save
3. **CTA "Comente CPL"**: palavra-chave específica do nicho, baixíssima fricção

### Para a Próxima Versão (opcionais)
1. Slide 3: adicionar "Nesta ordem importa" para reforçar que é sequência, não lista aleatória
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Scorecard incompleto (algum critério sem pontuação e justificativa)
2. Veredicto sem justificativa baseada nos dados do scorecard

## Quality Criteria

- [ ] Todas as 6 condições de veto verificadas
- [ ] 7 critérios com pontuação e justificativa
- [ ] Score total calculado corretamente
- [ ] Veredicto claro e justificado
- [ ] Em rejeição: ações corretivas com slide específico identificado
