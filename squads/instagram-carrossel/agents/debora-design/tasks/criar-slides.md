---
task: "Criar Slides HTML/CSS"
order: 1
input: |
  - carrossel: Texto completo do carrossel aprovado (squads/instagram-carrossel/output/{run_id}/carrossel.md)
  - design_system: Sistema de design do Ecossistema Minimal (da descrição no agent file)
output: |
  - slides_html: Código HTML/CSS self-contained para todos os slides do carrossel
---

# Criar Slides HTML/CSS

Transformar o texto do carrossel em slides visuais HTML/CSS prontos para screenshot. Cada slide é um documento HTML self-contained que pode ser aberto no navegador e capturado em 1080×1350px.

## Process

1. **Ler o carrossel aprovado**: identificar quantos slides há, o tipo de cada um (HOOK, PROBLEMA, FRAMEWORK PASSO N, PROVA, CTA), e o texto de cada um.

2. **Definir o tema visual baseado no tipo de carrossel**:
   - Carrosséis técnicos/frameworks: fundo escuro (#0A0A0A)
   - Carrosséis pessoais/founder: fundo claro (#FFFFFF) com elementos escuros
   - Sempre usar verde (#22C55E) como cor de destaque primária
   - Roxo (#8B5CF6) como destaque secundário (sparingly)

3. **Criar o template base** (CSS global compartilhado entre todos os slides):
   ```css
   * { margin: 0; padding: 0; box-sizing: border-box; }
   body {
     width: 1080px; height: 1350px;
     font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
     background: #0A0A0A; color: #FFFFFF;
     display: flex; align-items: center; justify-content: center;
     padding: 80px;
   }
   ```

4. **Criar HTML para cada slide** seguindo as regras de design por tipo:

   **HOOK**: Texto muito grande, sem imagem, contraste máximo
   - Título principal: Inter Black, 64-80px, branco
   - Nenhum elemento visual além do texto

   **FRAMEWORK (PASSO N)**: Número grande, texto descritivo
   - Número: Inter Black, 96-120px, verde (#22C55E)
   - Rótulo do passo: Inter Bold, 48px, branco
   - Descrição: Inter Regular, 28px, #CCCCCC
   - Seta/ícone decorativo: #8B5CF6 (opcional)

   **PROVA**: Box de destaque com métricas
   - Box: border 2px solid #22C55E, border-radius 12px, padding 48px
   - Métrica principal: Inter Black, 56px, #22C55E
   - Label: Inter Regular, 24px, #999999

   **CTA**: Botão ou área de destaque
   - Texto CTA: Inter Bold, 36px, branco
   - Elemento visual: botão com background #22C55E ou box colorido
   - Sub-CTA (link bio): Inter Regular, 24px, #CCCCCC

5. **Adicionar rodapé discreto** em todos os slides (exceto slide 1):
   - "Ecossistema Minimal" em Inter Regular, 18px, #444444
   - Posição: bottom-center, 40px do fundo

6. **Verificar cada slide** antes de incluir no output:
   - Padding mínimo 80px todos os lados
   - Nenhum texto em fonte abaixo de 24px
   - Não mais de 3 elementos visuais distintos
   - Contraste texto/fundo ≥ 4.5:1

## Output Format

```html
<!-- ============================================ -->
<!-- SLIDE 1 — HOOK                              -->
<!-- ============================================ -->
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
/* CSS self-contained aqui */
</style>
</head>
<body>
<!-- HTML do slide aqui -->
</body>
</html>

<!-- ============================================ -->
<!-- SLIDE 2 — [TIPO]                            -->
<!-- ============================================ -->
<!DOCTYPE html>
...
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```html
<!-- ============================================ -->
<!-- SLIDE 1 — HOOK                              -->
<!-- ============================================ -->
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  width: 1080px; height: 1350px;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: #0A0A0A;
  color: #FFFFFF;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px;
  text-align: center;
}
.hook-main {
  font-size: 72px;
  font-weight: 900;
  line-height: 1.1;
  letter-spacing: -2px;
  margin-bottom: 40px;
}
.hook-sub {
  font-size: 48px;
  font-weight: 700;
  color: #22C55E;
  line-height: 1.2;
}
</style>
</head>
<body>
  <div class="hook-main">
    Já trocou criativo 10x<br>e o ROAS não mudou?
  </div>
  <div class="hook-sub">
    O problema está<br>2 camadas antes.
  </div>
</body>
</html>

<!-- ============================================ -->
<!-- SLIDE 4 — FRAMEWORK PASSO 1                 -->
<!-- ============================================ -->
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  width: 1080px; height: 1350px;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: #0A0A0A;
  color: #FFFFFF;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  padding: 100px 80px;
}
.step-number {
  font-size: 120px;
  font-weight: 900;
  color: #22C55E;
  line-height: 1;
  margin-bottom: 24px;
}
.step-title {
  font-size: 52px;
  font-weight: 700;
  margin-bottom: 32px;
  line-height: 1.2;
}
.step-desc {
  font-size: 30px;
  font-weight: 400;
  color: #CCCCCC;
  line-height: 1.5;
}
.arrow {
  color: #8B5CF6;
  font-size: 36px;
  margin-bottom: 8px;
}
.footer {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 18px;
  color: #444444;
  font-weight: 400;
}
</style>
</head>
<body>
  <div class="step-number">1.</div>
  <div class="step-title">OFERTA</div>
  <div class="arrow">↳</div>
  <div class="step-desc">
    A promessa vale o preço cobrado?<br>
    Se não → nenhum criativo salva.<br>
    Valide isso primeiro.
  </div>
  <div class="footer">Ecossistema Minimal</div>
</body>
</html>
```

## Quality Criteria

- [ ] Todos os slides em 1080×1350px (width + height no CSS do body)
- [ ] Código self-contained (nenhum @import url() externo)
- [ ] Fonte ≥ 28px para corpo, ≥ 48px para títulos
- [ ] Padding ≥ 80px em todos os slides
- [ ] Rodapé "Ecossistema Minimal" em todos os slides exceto slide 1
- [ ] Números de framework em Inter Black ≥ 80px com cor verde
- [ ] Slide de CTA tem elemento visual de destaque (botão ou box)
- [ ] Máximo 3 elementos visuais distintos por slide

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer slide usa `@import url()` ou referência externa no CSS
2. Qualquer texto de corpo abaixo de 24px
