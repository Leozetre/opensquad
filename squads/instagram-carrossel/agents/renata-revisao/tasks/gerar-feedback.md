---
task: "Gerar Feedback e Veredicto Final"
order: 2
input: |
  - avaliacao: Scorecard com pontuações (output de avaliar-conteudo.md)
output: |
  - revisao: Veredicto final com ações corretivas específicas (se rejeitado) ou aprovação motivada (se aprovado)
---

# Gerar Feedback e Veredicto Final

Com base no scorecard, emitir o veredicto oficial e gerar feedback específico e acionável.

## Process

1. **Ler o scorecard completo**: verificar score total, condições de veto, pontos mais fortes e áreas de melhoria.

2. **Emitir veredicto**:
   - Se VETO ATIVO em qualquer condição → REJEITADO (score irrelevante)
   - Se score ≥ 80 e nenhum veto → APROVADO
   - Se score 65-79 e nenhum veto → APROVADO COM RESSALVAS
   - Se score < 65 e nenhum veto → REJEITADO

3. **Para APROVADO**: escrever texto de aprovação reconhecendo os pontos fortes. Incluir 1-2 sugestões de melhoria para a próxima versão (não obrigatórias).

4. **Para APROVADO COM RESSALVAS**: listar as ressalvas específicas com slide/elemento identificado. Indicar o que é obrigatório corrigir antes de publicar vs o que é opcional.

5. **Para REJEITADO**: gerar lista de 3-5 ações corretivas na ordem de prioridade:
   - Formato: `[Prioridade] Slide X / [elemento]: [o que está errado] → [o que deve ser] — [por quê importa]`
   - Prioridade 1 = condição de veto ou critério abaixo de 60%
   - Prioridade 2 = critério entre 60-74%
   - Prioridade 3 = otimizações para chegar a 80+

6. **Incluir score estimado pós-correção**: se as ações listadas forem implementadas, qual seria o score esperado.

## Output Format

```markdown
## Revisão Final — [Nome do Carrossel]
**Score:** [XX]/100
**Veredicto:** ✅ APROVADO | ⚠️ APROVADO COM RESSALVAS | ❌ REJEITADO

---

### Justificativa do Veredicto
[2-3 frases explicando a decisão, baseadas nos dados do scorecard]

---

[SE APROVADO:]
### O Que Ficou Excelente
1. [Elemento específico]: [por que funciona bem]
2. [Elemento específico]: [por que funciona bem]

### Para a Próxima Versão (opcionais)
1. [Sugestão]: [benefício esperado]

---

[SE APROVADO COM RESSALVAS:]
### Obrigatório antes de publicar
1. [Slide X / elemento]: [o que corrigir] → [como corrigir]

### Opcional (melhoria de qualidade)
1. [Slide X / elemento]: [sugestão]

---

[SE REJEITADO:]
### Ações Corretivas (em ordem de prioridade)
1. 🔴 [VETO / Critério crítico]: Slide X → [ação específica]
2. 🟡 [Critério médio]: Slide Y → [ação específica]
3. 🟢 [Otimização]: Slide Z → [ação específica]

### Score Estimado Pós-Correção
Se as ações acima forem implementadas: [XX-XX]/100
→ Veredicto esperado: [APROVADO / APROVADO COM RESSALVAS]

### Próximos Passos
Carlos Carrossel → implementar ações 1-[N]
[Se design precisar de ajuste]: Débora Design → ajustar Slide X
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```markdown
## Revisão Final — O Mito do Criativo Perfeito
**Score:** 92/100
**Veredicto:** ✅ APROVADO

---

### Justificativa do Veredicto
Score 92/100, sem condições de veto ativas. O carrossel segue a estrutura de alta performance dos benchmarks analisados: hook com contraste forte, prova com métrica específica (CPL R$68→R$31) e CTA dupla funcional. Alinhado com posicionamento "sem guru, operação real" do Ecossistema Minimal.

---

### O Que Ficou Excelente
1. **Prova com métrica específica (Slide 8)**: "CPL R$68 → R$31 em 3 semanas" é exatamente o nível de especificidade que @mineirodasvendas e @hormozi usam nos posts de maior engajamento.
2. **Estrutura de desmistificação**: a hierarquia "50% oferta / 30% funil / 20% criativo" é visualmente clara e memorável — alta probabilidade de save.
3. **CTA suave "Comente OFERTA"**: baixa fricção, palavra-chave específica, padrão comprovado por @maferpizzoni.

### Para a Próxima Versão (opcionais)
1. **CTA forte (Slide 10)**: mencionar nicho específico ("imobiliárias, odonto, e-commerce") para aumentar CTR do link na bio.
2. **Slide 7 (aplicação)**: a timeline "Sem. 1-2 / Sem. 3-4 / Sem. 5+" poderia ter uma seta visual ou ícone para facilitar a escaneabilidade.
```

## Quality Criteria

- [ ] Veredicto claro: APROVADO, APROVADO COM RESSALVAS ou REJEITADO
- [ ] Justificativa baseada nos dados do scorecard (não opinião)
- [ ] Em rejeição: ações corretivas com slide/elemento específico identificado
- [ ] Em rejeição: score estimado pós-correção incluído
- [ ] Em aprovação: pontos fortes identificados (calibra a equipe)

## Veto Conditions

Reject and redo if ANY are true:
1. Veredicto não é um dos 3 valores válidos (APROVADO / APROVADO COM RESSALVAS / REJEITADO)
2. Em rejeição: ações corretivas genéricas sem slide/elemento específico ("melhorar o copy")
