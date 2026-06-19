---
execution: inline
agent: squads/instagram-carrossel/agents/carlos-carrossel
inputFile: squads/instagram-carrossel/output/hook-selecionado.md
outputFile: squads/instagram-carrossel/output/carrossel.md
format: instagram-feed
---

# Step 06: Carlos Carrossel — Criar Carrossel Completo

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/briefing.md` — brief estratégico de Beatriz
- `squads/instagram-carrossel/output/angulo-selecionado.md` — ângulo confirmado
- `squads/instagram-carrossel/output/hook-selecionado.md` — hook escolhido pelo usuário
- `squads/instagram-carrossel/pipeline/data/tone-of-voice.md` — tons disponíveis
- `squads/instagram-carrossel/pipeline/data/output-examples.md` — exemplos de qualidade
- `squads/instagram-carrossel/pipeline/data/anti-patterns.md` — erros a evitar
- `_opensquad/_memory/company.md` — contexto Ecossistema Minimal para CTAs

## Instructions

### Process

1. **Selecionar tom**: ler tone-of-voice.md. Baseado no ângulo e tipo de carrossel, recomendar 1 tom e apresentar os 6 disponíveis. Aguardar confirmação antes de escrever.

2. **Executar task criar-carrossel.md**: produzir o carrossel completo (8-10 slides) com:
   - Slide 1: hook confirmado pelo usuário, sem alteração
   - Slides intermediários: estrutura adequada ao tipo de carrossel (framework / case / desmistificação)
   - Slide de prova: case real com pelo menos 1 métrica (R$, ROAS, CPL, leads, dias)
   - Slides de CTA: dupla — baixa fricção + alta intenção

3. **Escrever caption** (150-400 caracteres) + hashtags (5-10).

4. **Self-check antes de entregar**:
   - Contar slides (8-10)
   - Verificar slide mais longo (≤ 35 palavras)
   - Confirmar prova tem métrica
   - Confirmar CTA não é genérica

## Output Format

```markdown
## Carrossel: [Tema/Nome]
**Ângulo:** [nome]
**Tom:** [tom selecionado]
**Tipo:** [tipo de carrossel]

---

**Slide 1 — HOOK**
[texto exato do hook selecionado]

**Slide 2 — [TIPO]**
[texto]

[... todos os slides ...]

**Slide [N-1] — CTA SUAVE**
[texto]

**Slide [N] — CTA FORTE**
[texto]

---

**CAPTION:**
[texto]

**HASHTAGS:**
#tag1 #tag2 #tag3 #tag4 #tag5

---
**Self-check:**
- Total de slides: [N] ✅
- Slide mais longo: Slide [X] com [N] palavras ✅/⚠️
- Prova com métrica: ✅/❌
- CTA específica: ✅/❌
```

## Output Example

```markdown
## Carrossel: A Hierarquia de Qualificação
**Ângulo:** Educacional — 4 camadas que determinam CPL
**Tom:** Direto-Técnico
**Tipo:** framework

---

**Slide 1 — HOOK**
Por que seu CPL fica alto mesmo com a segmentação certa?
4 camadas antes do clique.

**Slide 2 — PROBLEMA**
A maioria dos gestores testa:
segmentação, criativo, verba.
Na ordem errada.
O CPL alto tem causa antes disso.

**Slide 3 — PROMESSA**
4 camadas que determinam
o CPL de qualquer campanha imobiliária.
Nesta ordem.

**Slide 4 — CAMADA 1**
1. OFERTA
↳ O imóvel está bem posicionado?
Preço vs concorrentes locais?
Sem isso: cada lead é mais caro.

**Slide 5 — CAMADA 2**
2. FUNIL DE PRÉ-QUALIFICAÇÃO
↳ 3 perguntas antes do contato:
budget, prazo, bairro.
Filtra 70% dos curiosos.

**Slide 6 — CAMADA 3**
3. CRIATIVO COM CONTEXTO LOCAL
↳ "Apartamento no [bairro específico]"
converte 3x mais que oferta genérica.
Especificidade = menos custo por lead.

**Slide 7 — CAMADA 4**
4. VELOCIDADE DE FOLLOW-UP
↳ CPL "bom" com follow-up lento
= lead comprado dos concorrentes.
15 minutos é o limite.

**Slide 8 — PROVA**
Aplicamos essas 4 camadas:
Cliente MCMV, São Paulo
CPL: R$68 → R$27 em 60 dias
Investimento mantido: R$2.400/mês
Leads: 6/mês → 42/mês

**Slide 9 — CTA SUAVE**
Salve esse carrossel.
Use na próxima auditoria de campanha.

Comente "CPL" para receber
o checklist de qualificação completo.

**Slide 10 — CTA FORTE**
Gerenciamos tráfego para corretores
e imobiliárias em todo o Brasil.
Diagnóstico gratuito → link na bio
3 vagas abertas este mês.

---

**CAPTION:**
CPL alto não é problema de segmentação. É de estrutura.

4 camadas que determinam o custo por lead em qualquer campanha imobiliária — no carrossel 👆

Comente "CPL" para o checklist.

**HASHTAGS:**
#gestaodetrafego #metaads #trafegopagoparacorretores #mcmv #marketingimobiliario

---
**Self-check:**
- Total de slides: 10 ✅
- Slide mais longo: Slide 8 com 28 palavras ✅
- Prova com métrica: ✅ (CPL R$68→R$27, leads 6→42)
- CTA específica: ✅ ("Comente CPL" + diagnóstico)
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Slide de prova sem métrica específica (R$, %, ROAS, leads, CPL, dias)
2. CTA final slide genérica ("siga para mais" / "curte o post")

## Quality Criteria

- [ ] Tom selecionado antes de escrever
- [ ] 8-10 slides
- [ ] Hook é o selecionado pelo usuário, sem alteração
- [ ] Prova tem métrica específica
- [ ] CTA dupla: baixa fricção (N-1) + alta intenção (N)
- [ ] Self-check preenchido e aprovado
