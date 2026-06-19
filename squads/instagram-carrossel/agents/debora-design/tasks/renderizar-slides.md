---
task: "Renderizar e Finalizar Slides"
order: 2
input: |
  - slides_html: Código HTML/CSS de todos os slides (output de criar-slides.md)
output: |
  - slides_finalizados: Slides verificados, corrigidos se necessário, com instruções de exportação
---

# Renderizar e Finalizar Slides

Revisar todos os slides HTML para garantir consistência visual e preparar instruções claras de exportação para publicação no Instagram.

## Process

1. **Verificar consistência entre slides**: percorrer todos os slides e confirmar:
   - Mesma família de fontes (-apple-system, BlinkMacSystemFont, 'Inter')
   - Mesma paleta de cores (sem cores não autorizadas fora de #0A0A0A, #FFFFFF, #22C55E, #8B5CF6, #CCCCCC, #999999, #444444)
   - Padding consistente (variações de ±20px são aceitáveis)
   - Rodapé "Ecossistema Minimal" em todos exceto slide 1

2. **Verificar slide de hook (slide 1)**:
   - Texto é o único elemento (sem ícones, sem imagem, sem decoração)
   - Fonte do texto principal ≥ 64px
   - Contraste máximo (branco sobre preto ou preto sobre branco)

3. **Verificar slides de framework (passos)**:
   - Número do passo em verde e ≥ 80px
   - Texto descritivo em cinza claro (#CCCCCC) para hierarquia
   - Seta ↳ presente para indicar expansão

4. **Verificar slide de prova**:
   - Box com borda verde presente
   - Métricas em fonte grande e verde
   - Labels em cinza (#999999) para hierarquia

5. **Verificar slides de CTA**:
   - Slide N-1 (CTA suave): instrução de comentar/salvar em destaque
   - Slide N (CTA forte): botão ou box visual com próxima ação
   - Ambos têm rodapé "Ecossistema Minimal"

6. **Aplicar correções** se encontrado qualquer inconsistência nos passos 1-5.

7. **Gerar instruções de exportação**: como converter HTML em PNG/JPEG para publicação.

## Output Format

```markdown
## Status de Renderização: [nome do carrossel]

### Verificação por Slide
| Slide | Tipo | Status | Observação |
|-------|------|--------|-----------|
| 1 | HOOK | ✅ OK | / |
| 2 | PROBLEMA | ✅ OK | / |
| 3 | PROMESSA | ⚠️ Ajuste | [descrição] |
| ... | ... | ... | ... |

### Correções Aplicadas
- Slide 3: [antes] → [depois]
- [ou "Nenhuma correção necessária"]

### Código Final dos Slides
[código HTML/CSS corrigido de todos os slides]

---

### Como Exportar para PNG (1080×1350px)

**Opção 1 — Navegador (Chrome/Edge):**
1. Abrir cada slide HTML no Chrome
2. Pressionar F12 → DevTools
3. Ctrl+Shift+M → Responsive Mode
4. Digitar 1080×1350 nas dimensões
5. Botão direito na página → "Capturar screenshot"

**Opção 2 — Extensão:**
Instalar "Full Page Screenshot" no Chrome → captura automática 1080×1350

**Opção 3 — Figma (importar HTML):**
1. Usar plugin "HTML to Figma" ou "Anima"
2. Importar cada slide como frame
3. Exportar como PNG @1x
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```markdown
## Status de Renderização: O Mito do Criativo Perfeito

### Verificação por Slide
| Slide | Tipo | Status | Observação |
|-------|------|--------|-----------|
| 1 | HOOK | ✅ OK | Texto principal 72px, contraste máximo |
| 2 | PROBLEMA | ✅ OK | Fonte 30px, padding 80px |
| 3 | VERDADE | ⚠️ Ajuste | Texto muito curto, espaço vazio no fundo |
| 4 | CAMADA 1 | ✅ OK | Número verde 120px, hierarquia clara |
| 5 | CAMADA 2 | ✅ OK | |
| 6 | CAMADA 3 | ✅ OK | |
| 7 | APLICAÇÃO | ✅ OK | |
| 8 | PROVA | ✅ OK | Box verde presente, métricas em destaque |
| 9 | CTA SUAVE | ✅ OK | |
| 10 | CTA FORTE | ⚠️ Ajuste | Botão estava com padding insuficiente |

### Correções Aplicadas
- Slide 3: adicionado padding vertical extra para centralizar conteúdo
- Slide 10: botão CTA com padding 24px → 40px, mais visível

### Código Final dos Slides
[código HTML/CSS completo de todos os 10 slides]

---

### Como Exportar para PNG
[instruções de exportação conforme template acima]
```

## Quality Criteria

- [ ] Tabela de verificação preenchida para cada slide
- [ ] Correções aplicadas documentadas
- [ ] Código final presente e completo
- [ ] Instruções de exportação incluídas
- [ ] Nenhum slide com status ⚠️ sem correção aplicada

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer slide sem verificação na tabela
2. Status ⚠️ presente sem correção correspondente na seção "Correções Aplicadas"
