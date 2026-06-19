---
task: "Criar Carrossel Completo"
order: 2
input: |
  - briefing: Brief estratégico de Beatriz
  - angulo: Ângulo selecionado
  - hook: Hook selecionado pelo usuário (A, B ou C)
  - tom: Tom selecionado pelo usuário (de tone-of-voice.md)
output: |
  - carrossel: 8-10 slides completos + caption + hashtags
---

# Criar Carrossel Completo

Com o hook confirmado e o tom escolhido, escrever o carrossel completo: todos os slides, caption e hashtags. Cada slide tem uma única ideia, cada palavra serve ao propósito do slide.

## Process

1. **Confirmar tom antes de escrever**: ler tone-of-voice.md para o tom selecionado. Incorporar as características de linguagem, vocabulário e estrutura antes de escrever o slide 1.

2. **Construir a estrutura de 8-10 slides** baseada no tipo de carrossel do briefing:

   **Para tipo FRAMEWORK:**
   - Slide 1: Hook selecionado (sem alteração)
   - Slide 2: Problema expandido (por que isso acontece com [persona])
   - Slide 3: Promessa (o que este carrossel vai entregar, N passos)
   - Slides 4-7: Passos do framework (1 passo por slide)
   - Slide 8: Prova real (case com métricas)
   - Slide 9: CTA suave (salvar + comentar palavra)
   - Slide 10: CTA forte (diagnóstico / parceria / link bio)

   **Para tipo CASE STUDY:**
   - Slide 1: Hook (resultado chocante sem explicar como)
   - Slide 2: Contexto (quem era o cliente, situação inicial)
   - Slide 3: O problema (o que estava acontecendo e as consequências)
   - Slides 4-6: Intervenção (o que mudamos, em que ordem, por quê)
   - Slide 7: Resultados (número por número)
   - Slide 8: Aprendizado transferível (o que você pode replicar)
   - Slide 9: CTA suave
   - Slide 10: CTA forte

   **Para tipo DESMISTIFICAÇÃO:**
   - Slide 1: Hook (o mito ou provocação)
   - Slide 2: Por que todos acreditam no mito
   - Slide 3: A verdade (derruba o mito com dado)
   - Slides 4-6: Aprofundamento (componentes da verdade)
   - Slide 7: Aplicação prática
   - Slide 8: Prova
   - Slide 9: CTA suave
   - Slide 10: CTA forte

3. **Escrever cada slide** respeitando:
   - Máximo 30 palavras por slide (hook: máximo 15)
   - 1 ideia por slide — sem listas com 4+ bullets
   - Tom aplicado consistentemente
   - Vocabulário do nicho (ROAS, CPL, Meta Ads, etc.)
   - Contexto BR (R$ em vez de $, mercado local)

4. **Escrever a caption** (150-400 caracteres):
   - Linha 1: Reforça o hook mas com palavras diferentes
   - Linha 2-3: Expande o problema ou a jornada
   - Linha 4: CTA para comentar ou salvar
   - Hashtags: 5-10, mix de nicho + audience + brand

5. **Revisar self-check antes de entregar**:
   - Contar palavras de cada slide (nenhum deve ter mais de 35)
   - Verificar se slide de prova tem número específico
   - Verificar se CTA do slide 10 é específica (não genérica)
   - Verificar se o tom é consistente do slide 1 ao 10

## Output Format

```markdown
## Carrossel: [Nome/Tema]
**Ângulo:** [nome do ângulo]
**Tom:** [tom selecionado]
**Tipo:** [framework | case_study | desmistificacao | comparacao | lista]

---

**Slide 1 — HOOK**
[texto do slide, máx 15 palavras]

**Slide 2 — [TIPO]**
[texto do slide, máx 30 palavras]

[... repetir para cada slide ...]

**Slide [N] — CTA SUAVE**
[texto]

**Slide [N+1] — CTA FORTE**
[texto]

---

**CAPTION:**
[texto da caption, 150-400 chars]

**HASHTAGS:**
#tag1 #tag2 #tag3 #tag4 #tag5

---
**Self-check:**
- Slides: [N] slides
- Slide mais longo: Slide [X] com [N] palavras
- Prova com métrica: ✅ / ❌
- CTA específica: ✅ / ❌
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```markdown
## Carrossel: O Mito do Criativo Perfeito
**Ângulo:** Contrário — desconstrução de crença
**Tom:** Direto-Técnico
**Tipo:** desmistificacao

---

**Slide 1 — HOOK**
Já trocou criativo 10x e o ROAS não mudou?
O problema está 2 camadas antes.

**Slide 2 — O MITO**
Todo gestor otimiza o criativo.
É o mais visível. Mais fácil de testar.
Mas raramente é onde está o gargalo real.

**Slide 3 — A VERDADE**
O que determina o ROAS:
1. Oferta (50%)
2. Funil/Landing (30%)
3. Criativo (20%)
Você está otimizando os 20% últimos.

**Slide 4 — CAMADA 1: OFERTA**
Oferta (50%)
A promessa vale o preço cobrado?
Se não → nenhum criativo salva.
Valide isso primeiro.

**Slide 5 — CAMADA 2: FUNIL**
Funil/Landing (30%)
Pessoa clicou. O que acontece depois?
Página lenta, formulário longo, sem urgência
= lead perdido independente do criativo.

**Slide 6 — CAMADA 3: CRIATIVO**
Criativo (20%)
Só aqui você otimiza formatos, copies, ângulos.
Mas agora tem base.
Cada teste tem fundamento.

**Slide 7 — APLICAÇÃO**
Como testar na ordem certa:
Sem. 1-2: valide a oferta
Sem. 3-4: valide a landing
Sem. 5+: otimize criativos
Sem. 7+: escale o que funciona

**Slide 8 — PROVA**
Paramos de trocar criativo.
Revisamos a oferta de um cliente imobiliário.
CPL: R$68 → R$31 em 3 semanas.
Sem mexer em nenhum criativo.

**Slide 9 — CTA SUAVE**
Salve esse post.
Da próxima vez que o resultado travar,
comece pela oferta.

Comente "OFERTA" para o framework completo.

**Slide 10 — CTA FORTE**
Gerenciamos tráfego para imobiliárias,
clínicas e e-commerce em todo o Brasil.
Diagnóstico gratuito → link na bio
3 vagas abertas este mês.

---

**CAPTION:**
Passou meses trocando criativo e o ROAS não saiu do lugar?

O problema raramente está no criativo.

A hierarquia completa no carrossel 👆

Comente "OFERTA" para o framework de validação.

**HASHTAGS:**
#gestaodetrafego #metaads #trafegopagoavancado #roas #marketingdigital

---
**Self-check:**
- Slides: 10 slides ✅
- Slide mais longo: Slide 3 com 29 palavras ✅
- Prova com métrica: ✅ (CPL R$68 → R$31)
- CTA específica: ✅ ("Comente OFERTA" + diagnóstico)
```

## Quality Criteria

- [ ] 8-10 slides (não menos, não mais de 12)
- [ ] Hook é o selecionado pelo usuário, sem alteração
- [ ] Sequência lógica: hook → contexto/problema → framework/revelação → prova → CTA
- [ ] Slide de prova tem pelo menos 1 métrica específica
- [ ] CTA slide N-1: baixa fricção (salvar / comentar palavra)
- [ ] CTA slide N: alta intenção com próximo passo específico
- [ ] Caption: 150-400 caracteres + CTA + 5-10 hashtags
- [ ] Tom consistente do slide 1 ao 10
- [ ] Self-check preenchido e aprovado

## Veto Conditions

Reject and redo if ANY are true:
1. Slide de prova não tem número específico (R$, %, ROAS, leads, dias)
2. CTA final genérica ("siga para mais", "curta o post")
