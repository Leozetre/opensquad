---
execution: inline
agent: squads/instagram-carrossel/agents/debora-design
inputFile: squads/instagram-carrossel/output/carrossel.md
outputFile: squads/instagram-carrossel/output/slides.html
---

# Step 08: Débora Design — Criar e Finalizar Slides HTML/CSS

## Context Loading

Load these files before executing:
- `squads/instagram-carrossel/output/carrossel.md` — texto completo do carrossel aprovado
- `squads/instagram-carrossel/pipeline/data/anti-patterns.md` — anti-padrões de design a evitar

## Instructions

### Process

1. **Ler o carrossel aprovado**: identificar número de slides, tipo de cada um (HOOK, PROBLEMA, PASSO N, PROVA, CTA SUAVE, CTA FORTE) e o texto de cada um.

2. **Executar task criar-slides.md**: gerar o HTML/CSS self-contained para cada slide com:
   - Identidade visual Minimal (#0A0A0A / #22C55E / #8B5CF6 / #FFFFFF)
   - 1080×1350px por slide
   - Padding mínimo 80px
   - Fontes: Inter / -apple-system / BlinkMacSystemFont
   - Hierarquia visual por tipo de slide (hook: texto grande; framework: número verde; prova: box verde; CTA: destaque visual)

3. **Executar task renderizar-slides.md**: verificar consistência entre slides, aplicar correções, gerar tabela de status e instruções de exportação.

4. **Entregar os slides** com:
   - Tabela de verificação por slide
   - Código HTML/CSS completo de todos os slides (em blocos separados por comentário)
   - Instruções de como capturar cada slide como imagem

## Output Format

```markdown
## Slides — [Tema do Carrossel]

### Status de Verificação
| Slide | Tipo | Status | Obs |
|-------|------|--------|-----|
| 1 | HOOK | ✅ | |
| ... | ... | ... | ... |

### Correções Aplicadas
[lista ou "Nenhuma"]

---

### Código dos Slides

<!-- SLIDE 1 — HOOK -->
<!DOCTYPE html>
...

<!-- SLIDE 2 — [TIPO] -->
...

[todos os slides]

---

### Como Exportar
[instruções de exportação]
```

## Output Example

```markdown
## Slides — A Hierarquia de Qualificação

### Status de Verificação
| Slide | Tipo | Status | Obs |
|-------|------|--------|-----|
| 1 | HOOK | ✅ | Fonte 72px, fundo preto, zero elementos extras |
| 2 | PROBLEMA | ✅ | |
| 3 | PROMESSA | ✅ | |
| 4 | CAMADA 1 | ✅ | Número verde 120px |
| 5 | CAMADA 2 | ✅ | |
| 6 | CAMADA 3 | ✅ | |
| 7 | CAMADA 4 | ✅ | |
| 8 | PROVA | ✅ | Box verde, métricas em destaque |
| 9 | CTA SUAVE | ✅ | |
| 10 | CTA FORTE | ✅ | Botão verde presente |

### Correções Aplicadas
Nenhuma

---

### Código dos Slides

<!-- SLIDE 1 — HOOK -->
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8">
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  width: 1080px; height: 1350px;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: #0A0A0A; color: #FFFFFF;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  padding: 80px; text-align: center;
}
.line1 { font-size: 64px; font-weight: 900; line-height: 1.1; margin-bottom: 32px; }
.line2 { font-size: 52px; font-weight: 700; color: #22C55E; line-height: 1.2; }
</style>
</head>
<body>
  <div class="line1">Por que seu CPL fica alto<br>mesmo com a segmentação certa?</div>
  <div class="line2">4 camadas antes do clique.</div>
</body>
</html>

[... slides 2-10 ...]

---

### Como Exportar para PNG
1. Salvar cada bloco HTML como arquivo .html separado (slide-01.html, slide-02.html...)
2. Abrir no Chrome → DevTools (F12) → Toggle Device Toolbar (Ctrl+Shift+M)
3. Definir largura 1080px, altura 1350px
4. Clique direito na página → "Capture screenshot"
5. Repetir para cada slide
```

## Veto Conditions

Reject and redo if ANY of these are true:
1. Algum slide usa dependência externa (@import url(), CDN, src="http...")
2. Qualquer texto de corpo abaixo de 24px

## Quality Criteria

- [ ] Todos os slides em 1080×1350px
- [ ] Código self-contained (sem dependências externas)
- [ ] Paleta Minimal respeitada
- [ ] Tabela de verificação preenchida
- [ ] Instruções de exportação incluídas
