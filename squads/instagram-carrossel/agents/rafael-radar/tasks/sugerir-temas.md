# Task: Sugerir Temas Finais

## Objetivo
Gerar a lista final classificada de 5-8 sugestões de tema para o próximo carrossel, com todos os elementos necessários para o Léo fazer uma escolha rápida e informada.

## Process

1. **Selecione os 5-8 melhores temas** da lista filtrada da task anterior, priorizando:
   - Temas com origem "ambos" (investigação + trending)
   - Temas com shelf life evergreen ou médio
   - Temas que cobrem pelo menos 2 objetivos (autoridade + um tipo de lead)
   - Temas com gap de mercado identificado (poucos criadores BR cobrindo bem)

2. **Para cada tema selecionado, defina:**
   - **Nome do tema**: específico, com problema e ângulo implícitos (não genérico)
   - **Perfil de destino**: @euleonegrao (pessoal Léo) ou @minimalmarkt (agência)
   - **Objetivo principal**: autoridade | agência leads | academy leads | mentorship leads
   - **Ângulo recomendado**: framework | case_study | desmistificação | comparação | lista
   - **Hook de exemplo**: máximo 15 palavras, obrigatório ter número ou elemento de impacto
   - **Benchmark**: qual perfil investigado valida esse tipo de tema (e por quê)
   - **Por que agora**: 1 frase com o argumento de urgência ou oportunidade
   - **Brecha**: o que a concorrência não está fazendo que o Léo pode explorar nesse tema

3. **Classifique do maior para o menor potencial de impacto combinado** (autoridade + captura).

4. **Marque o tema #1 como ★ Recomendado** com um pitch persuasivo de 2-3 frases: não apenas "por que é bom", mas por que é a melhor jogada agora, qual brecha de posicionamento ele explora, e o que o Léo perde se não postar sobre isso logo.

## Output Format

```
# Radar de Temas — [data atual]

> Rafael Radar identificou [N] temas de alto potencial para o próximo carrossel.
> Análise baseada em: 7 perfis investigados + tendências do mercado BR [ano atual].

---

## Sugestões Classificadas

### ★ 1. [Nome Específico do Tema] — RECOMENDADO
- **Perfil:** @euleonegrao / @minimalmarkt
- **Objetivo:** [autoridade | agência leads | academy leads | mentorship leads]
- **Ângulo:** [tipo]
- **Hook:** "[hook ≤ 15 palavras com número ou impacto]"
- **Benchmark:** @[perfil] — [por que valida]
- **Por que agora:** [1 frase com urgência ou oportunidade]
- **Brecha:** [o que a concorrência deixou aberto que o Léo pode explorar agora]

### 2. [Nome Específico do Tema]
- **Perfil:** @euleonegrao / @minimalmarkt
- **Objetivo:** [tipo]
- **Ângulo:** [tipo]
- **Hook:** "[hook ≤ 15 palavras]"
- **Benchmark:** @[perfil] — [por que valida]
- **Por que agora:** [1 frase]
- **Brecha:** [o que a concorrência deixou aberto]

[repetir para todos os temas]

---

## Pitch do Rafael
[2-3 frases com o argumento persuasivo real: por que o tema #1 é a melhor jogada agora, qual brecha de posicionamento ele explora, e o que o Léo perde se não postar sobre isso logo. Falar como quem conhece o mercado e quer o sucesso do Léo — não como relatório.]
```

## Quality Criteria

- [ ] 5-8 temas apresentados, do maior para o menor potencial
- [ ] Tema #1 marcado como ★ Recomendado com pitch persuasivo (não só justificativa técnica)
- [ ] Cada tema: nome específico, perfil de destino, objetivo, ângulo, hook ≤ 15 palavras, benchmark, por que agora, brecha
- [ ] Pelo menos 1 tema por objetivo estratégico (autoridade, agência, academy, mentorship)
- [ ] Nenhum hook genérico sem número ou elemento de impacto concreto
- [ ] Perfil de destino (@euleonegrao vs @minimalmarkt) definido para cada tema

## Veto Conditions

Rejeitar e refazer se:
1. Algum tema não tem hook de exemplo ≤ 15 palavras
2. Todos os temas servem ao mesmo objetivo (ex: só autoridade, sem academy/agência leads)
3. Nenhum tema com brecha de mercado identificada (falta a malandragem)
4. Pitch do tema #1 for genérico ou técnico demais — tem que convencer, não só informar
