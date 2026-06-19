---
task: "Sugerir Ângulos de Abordagem"
order: 2
input: |
  - briefing: Briefing estratégico gerado na task anterior
  - consolidated_analysis: Análise consolidada dos 7 perfis investigados
output: |
  - angulos: 5 perspectivas emocionais distintas para o mesmo tema, cada uma com nome + descrição + hook de exemplo
---

# Sugerir Ângulos de Abordagem

Com o briefing em mãos, gerar 5 ângulos genuinamente distintos que abordam o mesmo tema de perspectivas emocionais diferentes. Cada ângulo se tornará um carrossel completamente diferente.

## Process

1. **Reler o briefing completo**: persona, dor, transformação e tipo de carrossel. Os ângulos devem servir à persona identificada, não ao tema abstrato.

2. **Gerar 5 ângulos usando os 5 gatilhos emocionais primários**:
   - 🔴 **Medo/Urgência**: "Se você não resolver isso, as consequências serão X"
   - 🟢 **Oportunidade**: "Esta é a janela antes que todos descubram"
   - 📚 **Educacional**: "Testei / Aplicamos / Analisamos — veja o resultado"
   - ↔️ **Contrário**: "O que todo mundo faz errado / O mito que está te custando X"
   - ⭐ **Inspiracional-Prático**: "De onde saímos para onde chegamos" (com dados)

3. **Validar distinção**: cada ângulo deve ter gatilho emocional diferente + estrutura narrativa diferente. Se dois ângulos são "basicamente a mesma coisa com palavras diferentes", reformular um deles.

4. **Criar hook de exemplo para cada ângulo**: o hook deve ter máximo 15 palavras, conter número ou contraste ou provocação, e NÃO revelar a solução. O hook deve fazer o leitor pensar "preciso ver o resto".

5. **Priorizar com base nos perfis investigados**: verificar qual combinação de gatilho + tipo de carrossel teve melhor performance nos 7 perfis analisados. Indicar o ângulo recomendado com explicação.

## Output Format

```yaml
angulos:
  - id: 1
    gatilho: "medo_urgencia | oportunidade | educacional | contrario | inspiracional_pratico"
    nome: "Nome curto e memorável do ângulo"
    descricao: "1-2 frases explicando a perspectiva e estrutura narrativa"
    hook_exemplo: "Frase de impacto para o slide 1 (máx 15 palavras)"
    recomendado: true | false
    motivo_recomendacao: "Por que este ângulo tem maior potencial (se recomendado)"

  - id: 2
    # ... repetir para cada ângulo

angulo_recomendado: 1
justificativa: "Baseado em: [padrão dos perfis investigados / benchmark de performance]"
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```yaml
angulos:
  - id: 1
    gatilho: "contrario"
    nome: "O Mito do Criativo Perfeito"
    descricao: "Desconstruir a crença de que trocar criativo resolve CPL alto. A maioria está testando a coisa errada. Estrutura: Mito declarado → Por que acreditam → Hierarquia real → Prova → Ação."
    hook_exemplo: "Você está testando o criativo errado. O problema está 2 camadas antes."
    recomendado: true
    motivo_recomendacao: "Padrão de desmistificação tem alta taxa de shares. @hugopetrakis e @hormozi usam dicotomia e geram alto engajamento. Ressoa com gestor intermediário que já 'testou de tudo'."

  - id: 2
    gatilho: "medo_urgencia"
    nome: "O Custo de Não Estruturar o Funil"
    descricao: "Mostrar quanto dinheiro o gestor está perdendo por não ter funil de qualificação. Estrutura: Número chocante de perda → Por que acontece → Estrutura que corrige → Quanto economiza."
    hook_exemplo: "R$40k em verba. 3 contratos cancelados. Tudo por falta disso."
    recomendado: false
    motivo_recomendacao: ""

  - id: 3
    gatilho: "educacional"
    nome: "A Hierarquia de Testes em Cold Traffic"
    descricao: "Ensinar a ordem correta de testes (oferta → mensagem → público → criativo → escala). Framework sistematizado e replicável. Estrutura: Pergunta → Ordem errada vs certa → 5 níveis → Prova."
    hook_exemplo: "5 camadas. Nesta ordem. Testar de outra forma é queimar verba."
    recomendado: false
    motivo_recomendacao: ""

  - id: 4
    gatilho: "oportunidade"
    nome: "O Nicho que Ainda Não Tem Concorrência em Tráfego"
    descricao: "Mostrar o gap de mercado em MCMV (ou outro nicho) que poucos gestores exploraram. Estrutura: Gap identificado → Por que existe → Como aproveitar → Resultados possíveis."
    hook_exemplo: "Nicho com 40M de potenciais compradores e menos de 500 gestores especializados."
    recomendado: false
    motivo_recomendacao: ""

  - id: 5
    gatilho: "inspiracional_pratico"
    nome: "Do ROAS 0.8 ao ROAS 4.2 — A Jornada Completa"
    descricao: "Case real de cliente: situação inicial, o que tentaram, o que descobriram, a mudança e o resultado 90 dias depois. Estrutura narrativa com dados em cada etapa."
    hook_exemplo: "6 meses pagando para aprender. 90 dias depois, o cliente pediu para dobrar a verba."
    recomendado: false
    motivo_recomendacao: ""

angulo_recomendado: 1
justificativa: "Desmistificação + contrário ressoa com persona intermediária que 'já tentou tudo'. @hugopetrakis gerou 13.8k likes com dicotomia filosófica. Padrão 'Mito X vs Realidade Y' tem alta taxa de share no nicho de tráfego pago BR."
```

## Quality Criteria

- [ ] 5 ângulos com gatilhos emocionais genuinamente diferentes
- [ ] Nenhum ângulo é variação de outro (perspectiva narrativa diferente)
- [ ] Cada hook tem máximo 15 palavras
- [ ] Pelo menos 1 hook contém número específico
- [ ] Ângulo recomendado tem justificativa baseada em benchmark (não opinião)
- [ ] Todos os ângulos servem à persona identificada no briefing

## Veto Conditions

Reject and redo if ANY are true:
1. Dois ou mais ângulos têm o mesmo gatilho emocional (redundância)
2. Algum hook tem mais de 20 palavras
