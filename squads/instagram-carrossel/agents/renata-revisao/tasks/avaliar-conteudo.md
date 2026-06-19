---
task: "Avaliar Conteúdo"
order: 1
input: |
  - carrossel: Texto completo do carrossel (squads/instagram-carrossel/output/{run_id}/carrossel.md)
  - slides_html: Slides HTML/CSS de Débora (squads/instagram-carrossel/output/{run_id}/slides.html)
  - quality_criteria: Critérios de qualidade do squad (squads/instagram-carrossel/pipeline/data/quality-criteria.md)
  - anti_patterns: Lista de anti-padrões (squads/instagram-carrossel/pipeline/data/anti-patterns.md)
output: |
  - avaliacao: Scorecard com pontuações por critério + resultado de veto + veredicto
---

# Avaliar Conteúdo

Avaliar o carrossel completo (texto + design) usando o scorecard de 7 critérios e verificar condições de veto automático. Produzir scorecard detalhado com pontuação por critério.

## Process

1. **Verificar condições de veto primeiro** (antes de calcular score):
   Responder SIM ou NÃO para cada condição:
   - Hook genérico sem número, contraste ou provocação?
   - Slide de prova sem métrica específica (R$, %, ROAS, leads, dias)?
   - CTA final genérica ("siga", "curte", "acompanhe")?
   - Tom de guru motivacional ("transforme sua vida", "você pode", "acredite")?
   - Mais de 5 slides com mais de 35 palavras?
   - Nenhuma referência ao contexto brasileiro?
   Se qualquer resposta for SIM → marcar VETO ATIVO e emitir REJEITADO imediatamente.

2. **Avaliar Critério 1 — Hook de Impacto (0-20 pontos)**:
   - Contém número específico? (+7)
   - Cria curiosidade sem revelar a solução? (+7)
   - Máximo 15 palavras? (+3)
   - Fala diretamente com a persona do briefing? (+3)

3. **Avaliar Critério 2 — Especificidade (0-15 pontos)**:
   - Slide de prova tem pelo menos 1 métrica? (+5)
   - Métricas são específicas (R$, %, ROAS, leads, CPL, CPA, dias)? (+5)
   - Contexto BR presente (R$, mercado local, vocabulário do nicho)? (+5)

4. **Avaliar Critério 3 — Estrutura Narrativa (0-15 pontos)**:
   - Sequência lógica: hook → contexto/problema → conteúdo → prova → CTA? (+8)
   - Cada slide tem 1 ideia apenas? (+4)
   - Transição suave entre slides (um leva ao próximo)? (+3)

5. **Avaliar Critério 4 — Voz da Marca (0-15 pontos)**:
   - Tom direto e anti-guru? (+5)
   - Vocabulário de tráfego pago adequado (ROAS, CPL, Meta Ads, etc.)? (+5)
   - Consistência de tom do slide 1 ao 10? (+5)

6. **Avaliar Critério 5 — CTA Funcional (0-15 pontos)**:
   - CTA de baixa fricção (slide N-1): salvar ou comentar palavra-chave? (+8)
   - CTA de alta intenção (slide N): diagnóstico / parceria / link bio específico? (+7)

7. **Avaliar Critério 6 — Design Legível (0-10 pontos)**:
   - Fonte ≥ 28px para corpo? (+4)
   - Contraste adequado (texto vs fundo)? (+3)
   - Nenhum slide com mais de 35 palavras? (+3)

8. **Avaliar Critério 7 — Coerência Visual (0-10 pontos)**:
   - Paleta Minimal presente (#0A0A0A, #22C55E, #8B5CF6)? (+5)
   - Consistência tipográfica entre todos os slides? (+3)
   - Rodapé "Ecossistema Minimal" nos slides (exceto slide 1)? (+2)

9. **Calcular score total** (soma dos 7 critérios, máximo 100).

10. **Emitir veredicto**:
    - Score ≥ 80: APROVADO
    - Score 65-79: APROVADO COM RESSALVAS
    - Score < 65: REJEITADO
    - Qualquer veto ativo: REJEITADO (independente do score)

## Output Format

```markdown
## Avaliação de Qualidade — [Nome do Carrossel]
**Data:** [data]
**Avaliadora:** Renata Revisão

---

### Verificação de Veto Automático
| Condição | Status |
|----------|--------|
| Hook genérico sem número/contraste/provocação | ✅ Sem veto / ❌ VETO ATIVO |
| Prova sem métrica específica | ✅ Sem veto / ❌ VETO ATIVO |
| CTA genérica no slide final | ✅ Sem veto / ❌ VETO ATIVO |
| Tom de guru motivacional | ✅ Sem veto / ❌ VETO ATIVO |
| Mais de 5 slides com >35 palavras | ✅ Sem veto / ❌ VETO ATIVO |
| Sem referência ao contexto BR | ✅ Sem veto / ❌ VETO ATIVO |

**Resultado de Veto:** SEM VETO / VETO ATIVO em [critérios]

---

### Scorecard
| Critério | Peso | Score | Pontos |
|----------|------|-------|--------|
| Hook de Impacto | 20 | X/20 | [justificativa] |
| Especificidade | 15 | X/15 | [justificativa] |
| Estrutura Narrativa | 15 | X/15 | [justificativa] |
| Voz da Marca | 15 | X/15 | [justificativa] |
| CTA Funcional | 15 | X/15 | [justificativa] |
| Design Legível | 10 | X/10 | [justificativa] |
| Coerência Visual | 10 | X/10 | [justificativa] |
| **TOTAL** | **100** | **XX/100** | |

---

### Ponto Mais Forte
[O que foi feito especialmente bem neste carrossel]

### Áreas de Melhoria
[O que ficou abaixo do esperado e pode ser melhorado]
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```markdown
## Avaliação de Qualidade — O Mito do Criativo Perfeito
**Data:** 2026-03-25
**Avaliadora:** Renata Revisão

---

### Verificação de Veto Automático
| Condição | Status |
|----------|--------|
| Hook genérico sem número/contraste/provocação | ✅ Sem veto |
| Prova sem métrica específica | ✅ Sem veto |
| CTA genérica no slide final | ✅ Sem veto |
| Tom de guru motivacional | ✅ Sem veto |
| Mais de 5 slides com >35 palavras | ✅ Sem veto |
| Sem referência ao contexto BR | ✅ Sem veto |

**Resultado de Veto:** SEM VETO

---

### Scorecard
| Critério | Peso | Score | Pontos |
|----------|------|-------|--------|
| Hook de Impacto | 20 | 18/20 | Hook tem contraste forte e curiosidade. Poderia ter número ainda mais específico. |
| Especificidade | 15 | 15/15 | CPL R$68→R$31 em 3 semanas. Excelente. |
| Estrutura Narrativa | 15 | 13/15 | Fluxo excelente. Slide 7 (aplicação) poderia ligar melhor com slide 8 (prova). |
| Voz da Marca | 15 | 14/15 | Tom direto, vocabulário técnico correto. Consistente. |
| CTA Funcional | 15 | 14/15 | CTA suave "Comente OFERTA" ótima. CTA forte poderia mencionar nicho específico. |
| Design Legível | 10 | 9/10 | Fontes corretas, contraste excelente. |
| Coerência Visual | 10 | 9/10 | Paleta consistente. Rodapé presente em todos os slides. |
| **TOTAL** | **100** | **92/100** | |

---

### Ponto Mais Forte
Especificidade da prova: "CPL R$68 → R$31 em 3 semanas" é exatamente o tipo de número que gera credibilidade e saves. Benchmark @mineirodasvendas e @hormozi confirmam.

### Áreas de Melhoria
CTA forte poderia mencionar o nicho: "Gestão de tráfego para imobiliárias, odonto e e-commerce" em vez de genérico.
```

## Quality Criteria

- [ ] Todas as 6 condições de veto verificadas com SIM/NÃO
- [ ] Todos os 7 critérios com pontuação e justificativa
- [ ] Score total calculado corretamente (soma dos critérios)
- [ ] Ponto mais forte identificado
- [ ] Áreas de melhoria identificadas

## Veto Conditions

Reject and redo if ANY are true:
1. Alguma condição de veto não verificada (deixada em branco)
2. Score calculado incorretamente (não bate com soma dos critérios)
