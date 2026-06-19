---
task: "Criar Variantes de Hook (A/B/C)"
order: 1
input: |
  - briefing: Brief estratégico de Beatriz (persona, dor, transformação, tipo de carrossel)
  - angulo: Ângulo selecionado pelo usuário (gatilho emocional + descrição + hook de exemplo)
output: |
  - hooks: 3 variantes de hook com estruturas distintas para o mesmo ângulo
---

# Criar Variantes de Hook (A/B/C)

Produzir 3 variantes genuinamente distintas de hook para o ângulo selecionado. Cada hook usa uma estrutura de copy diferente — não são variações de palavras, são abordagens narrativas diferentes.

## Process

1. **Reler o ângulo selecionado**: gatilho emocional, descrição narrativa, hook de exemplo dado por Beatriz. O hook de exemplo é ponto de partida, não obrigação.

2. **Criar Hook A — Número/Erro**: estrutura `[Número chocante/específico] + [Consequência] + [Timeframe ou contexto]`
   - Deve conter um número real ou plausível para o nicho
   - Deve ativar a emoção associada ao gatilho do ângulo
   - Não revela a solução

3. **Criar Hook B — Provocação/Contraste**: estrutura `[Crença comum] + [Desconstrução radical]` ou `[Estado A] | [Estado B]`
   - Deve desafiar uma crença que a persona tem
   - Cria dissonância cognitiva que força leitura
   - Funciona com ou sem número

4. **Criar Hook C — Pergunta/Revelação**: estrutura `[Pergunta retórica que dói] + [Promessa implícita]`
   - A pergunta deve fazer o leitor pensar "sim, isso acontece comigo"
   - A promessa implícita cria expectativa de solução

5. **Verificar cada hook**:
   - Máximo 15 palavras
   - Não entrega a solução
   - Ativa o gatilho emocional do ângulo
   - Fala diretamente com a persona identificada por Beatriz

## Output Format

```yaml
angulo_usado: "Nome do ângulo selecionado"
gatilho: "gatilho emocional do ângulo"

hook_a:
  estrutura: "numero_erro"
  texto: "Texto do hook A (máx 15 palavras)"
  explicacao: "Por que esta estrutura funciona para este ângulo"

hook_b:
  estrutura: "provocacao_contraste"
  texto: "Texto do hook B (máx 15 palavras)"
  explicacao: "Por que esta estrutura funciona para este ângulo"

hook_c:
  estrutura: "pergunta_revelacao"
  texto: "Texto do hook C (máx 15 palavras)"
  explicacao: "Por que esta estrutura funciona para este ângulo"

recomendado: "A | B | C"
motivo: "Baseado em: [padrão dos perfis analisados ou análise do ângulo]"
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```yaml
angulo_usado: "O Mito do Criativo Perfeito"
gatilho: "contrario"

hook_a:
  estrutura: "numero_erro"
  texto: "R$23k em criativos. ROAS ainda abaixo de 1:1. O problema não era o criativo."
  explicacao: "Número específico de perda + revelação contrária ativa o gatilho 'estou cometendo o mesmo erro?'"

hook_b:
  estrutura: "provocacao_contraste"
  texto: "Criativo perfeito. Oferta errada. = R$0 em vendas."
  explicacao: "Equação visual que desconstrui crença comum. Formato com pontos finais cria ritmo e impacto."

hook_c:
  estrutura: "pergunta_revelacao"
  texto: "Já trocou criativo 10x e o ROAS não mudou? O problema está 2 camadas antes."
  explicacao: "Pergunta que ressoa com gestor que 'já tentou tudo'. Promessa implícita de revelar o que está antes."

recomendado: "C"
motivo: "Para persona intermediária que 'já tentou de tudo', pergunta de identificação funciona melhor. Padrão @hugopetrakis: pergunta retórica gera alto comentário porque leitor confirma ou nega."
```

## Quality Criteria

- [ ] 3 hooks com estruturas genuinamente distintas (não variações de palavras)
- [ ] Cada hook tem máximo 15 palavras
- [ ] Nenhum hook revela a solução (cria curiosidade, não responde)
- [ ] Pelo menos 1 hook contém número específico
- [ ] Cada hook ativa o gatilho emocional do ângulo selecionado
- [ ] Hook recomendado tem justificativa baseada em benchmark ou lógica de copy

## Veto Conditions

Reject and redo if ANY are true:
1. Qualquer hook tem mais de 20 palavras
2. Algum hook entrega a solução antes de criar curiosidade ("5 passos para X" no hook)
