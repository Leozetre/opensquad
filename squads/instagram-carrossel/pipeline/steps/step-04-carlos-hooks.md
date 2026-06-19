---
execution: inline
agent: squads/instagram-carrossel/agents/carlos-carrossel
inputFile: squads/instagram-carrossel/output/angulo-selecionado.md
outputFile: squads/instagram-carrossel/output/hooks.md
---

# Step 04: Carlos Carrossel — Criar Hooks A/B/C

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/briefing.md` — brief estratégico de Beatriz
- `squads/instagram-carrossel/output/angulo-selecionado.md` — ângulo escolhido pelo usuário
- `squads/instagram-carrossel/pipeline/data/tone-of-voice.md` — tons disponíveis
- `squads/instagram-carrossel/_investigations/consolidated-analysis.md` — padrões de hooks dos perfis analisados

## Instructions

### Process

1. **Ler o ângulo selecionado**: identificar o gatilho emocional e a perspectiva narrativa escolhida pelo usuário.

2. **Executar task criar-hooks.md**: produzir 3 variantes de hook com estruturas genuinamente distintas:
   - Hook A: Número/Erro — contém número específico e consequência
   - Hook B: Provocação/Contraste — desafia crença ou cria contraste visual
   - Hook C: Pergunta/Revelação — pergunta retórica que cria identificação + promessa implícita

3. **Apresentar os 3 hooks** de forma clara com estrutura e justificativa de cada um.

4. **Recomendar 1 hook** com base nos benchmarks dos perfis investigados.

## Output Format

```markdown
## Hooks para: [Nome do Ângulo]
**Ângulo:** [descrição resumida]
**Gatilho emocional:** [tipo]

---

### Hook A — Número/Erro
> "[texto do hook A]"

**Estrutura:** Número chocante + consequência
**Por que funciona:** [justificativa]

---

### Hook B — Provocação/Contraste
> "[texto do hook B]"

**Estrutura:** Crença comum vs desconstrução / Estado A | Estado B
**Por que funciona:** [justificativa]

---

### Hook C — Pergunta/Revelação
> "[texto do hook C]"

**Estrutura:** Pergunta retórica de identificação + promessa implícita
**Por que funciona:** [justificativa]

---

**Recomendação:** Hook [A/B/C] — [motivo baseado em benchmark ou lógica de copy]
```

## Output Example

```markdown
## Hooks para: A Hierarquia de Qualificação
**Ângulo:** Educacional — ensinar 4 camadas que determinam CPL em imobiliário
**Gatilho emocional:** Educacional/curiosidade técnica

---

### Hook A — Número/Erro
> "CPL R$68. 4 meses. Mesmo gestor, mesma verba. Até entender isso."

**Estrutura:** Número específico + timeframe + reversão
**Por que funciona:** Número real (R$68) ativa curiosidade "isso acontece comigo?". "Até entender isso" promete revelação sem entregar.

---

### Hook B — Provocação/Contraste
> "Você está medindo o CPL errado. Tem 2 métricas antes disso."

**Estrutura:** Afirmação provocadora + revelação parcial
**Por que funciona:** Desafia o que o gestor intermediário acredita saber. "2 métricas antes" cria curiosidade sem revelar quais.

---

### Hook C — Pergunta/Revelação
> "Por que seu CPL fica alto mesmo com a segmentação certa? 4 camadas antes do clique."

**Estrutura:** Pergunta de identificação + promessa de framework
**Por que funciona:** Pergunta ecoa exata frustração da persona. "4 camadas" promete estrutura (alta probabilidade de save).

---

**Recomendação:** Hook C — para persona intermediária frustrada com CPL alto, a pergunta de identificação ressoa mais. Padrão @hugopetrakis: "Você sente essa pressão?" gera comentários de confirmação.
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Qualquer hook tem mais de 20 palavras
2. Algum hook entrega a solução (diz o que fazer, não cria curiosidade)

## Quality Criteria

- [ ] 3 hooks com estruturas genuinamente distintas
- [ ] Cada hook ≤ 15 palavras
- [ ] Hook A contém número específico
- [ ] Nenhum hook revela a solução
- [ ] Recomendação com justificativa baseada em benchmark
