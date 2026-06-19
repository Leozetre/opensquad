---
execution: inline
agent: squads/instagram-carrossel/agents/beatriz-briefing
inputFile: squads/instagram-carrossel/output/topic.md
outputFile: squads/instagram-carrossel/output/briefing.md
---

# Step 02: Beatriz Briefing — Gerar Brief Estratégico + Ângulos

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/topic.md` — tema e objetivo fornecidos pelo usuário
- `_opensquad/_memory/company.md` — contexto do Ecossistema Minimal (pilares, posicionamento, clientes)
- `squads/instagram-carrossel/_investigations/consolidated-analysis.md` — padrões dos 7 perfis analisados
- `squads/instagram-carrossel/pipeline/data/domain-framework.md` — tipos de carrossel e estruturas

## Instructions

### Process

1. **Ler o topic.md**: entender o tema, objetivo e contexto fornecidos pelo usuário. Se o tema for vago, trabalhar com o que há — Beatriz complementa com suposições marcadas como "a confirmar".

2. **Executar task gerar-briefing.md**: construir o brief estratégico com persona qualificada, dor com consequência concreta, transformação com estado A → B, tipo de carrossel e objetivo de CTA.

3. **Executar task sugerir-angulos.md**: gerar 5 ângulos com gatilhos emocionais distintos, cada um com nome + descrição + hook de exemplo. Indicar o ângulo recomendado com justificativa baseada nos benchmarks investigados.

4. **Apresentar o resultado** de forma clara:
   - Primeiro: o brief resumido (persona, dor, transformação, tipo)
   - Depois: os 5 ângulos numerados com seus hooks de exemplo
   - Por último: a recomendação com motivo

## Output Format

```markdown
## Brief Estratégico

**Persona:** [qualificada]
**Dor Primária:** [com consequência concreta]
**Transformação Prometida:** [Estado A → Estado B com métrica]
**Tipo de Carrossel:** [framework | case_study | desmistificacao | comparacao | lista]
**Objetivo de CTA:** [captura_lead | venda_direta | awareness]
**Conexão com Ecossistema Minimal:** [pilar + prova social]

---

## 5 Ângulos de Abordagem

| # | Gatilho | Nome | Hook de Exemplo |
|---|---------|------|-----------------|
| 1 | 🔴 Medo/Urgência | [Nome] | "[hook]" |
| 2 | 🟢 Oportunidade | [Nome] | "[hook]" |
| 3 | 📚 Educacional | [Nome] | "[hook]" |
| 4 | ↔️ Contrário | [Nome] | "[hook]" |
| 5 | ⭐ Inspiracional | [Nome] | "[hook]" |

**Recomendação:** Ângulo [N] — [justificativa baseada em benchmark]
```

## Output Example

```markdown
## Brief Estratégico

**Persona:** Gestor de tráfego freelancer, nível intermediário, atende 3-5 imobiliárias no nicho MCMV, está tentando escalar mas CPL alto consome a margem
**Dor Primária:** CPL entre R$50-80 por lead qualificado, gerando insatisfação dos clientes e risco de cancelamento
**Transformação Prometida:** De CPL R$60+ para CPL ≤ R$30 em 60-90 dias, sem aumentar verba
**Tipo de Carrossel:** framework (ensina estrutura replicável para reduzir CPL)
**Objetivo de CTA:** captura_lead ("Comente 'CPL' para o checklist de qualificação")
**Conexão com Ecossistema Minimal:** Minimal Marketing — "+75 clientes, resultado comprovado em imobiliárias MCMV"

---

## 5 Ângulos de Abordagem

| # | Gatilho | Nome | Hook de Exemplo |
|---|---------|------|-----------------|
| 1 | 🔴 Medo/Urgência | "O Preço do CPL Alto" | "R$40k em verba. 3 clientes cancelados. Era tudo prevenível." |
| 2 | 🟢 Oportunidade | "O Gap no MCMV" | "Nicho MCMV: 40M de compradores, menos de 500 gestores especializados." |
| 3 | 📚 Educacional | "A Hierarquia de Qualificação" | "CPL alto? O problema está antes do clique. 4 camadas que ninguém mostra." |
| 4 | ↔️ Contrário | "O Mito do Público Certo" | "Segmentação perfeita com oferta errada = R$0 em vendas. Provado." |
| 5 | ⭐ Inspiracional | "De Freelancer a Especialista" | "6 meses gerando CPL alto. Mudei 1 coisa. Cliente dobrou a verba." |

**Recomendação:** Ângulo 3 (Educacional) — Framework educacional tem alta taxa de saves no nicho de tráfego. @mineirodasvendas e @hormozi geram os maiores engajamentos com estrutura "X camadas / X passos que ninguém mostra".
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Persona sem nível de experiência, contexto e momento da jornada
2. Menos de 5 ângulos apresentados, ou 2+ ângulos com o mesmo gatilho emocional

## Quality Criteria

- [ ] Brief tem persona qualificada (não genérica)
- [ ] Transformação tem estado A e B com métrica
- [ ] 5 ângulos com gatilhos emocionais distintos
- [ ] Cada ângulo tem hook de exemplo ≤ 15 palavras
- [ ] Ângulo recomendado tem justificativa baseada em benchmark
