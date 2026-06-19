---
task: "Gerar Briefing Estratégico"
order: 1
input: |
  - topic: Tema e objetivo do carrossel fornecidos pelo usuário (de squads/instagram-carrossel/output/{run_id}/topic.md)
  - company_context: Contexto do Ecossistema Minimal (de _opensquad/_memory/company.md)
output: |
  - briefing: Documento estruturado com persona, dor, transformação, tipo de carrossel e contexto de marca
---

# Gerar Briefing Estratégico

A partir do tema fornecido pelo usuário e do contexto do Ecossistema Minimal, construir um brief estratégico completo que Carlos usará para escrever o carrossel.

## Process

1. **Ler o topic.md** do usuário. Identificar: tema central, objetivo aparente, nicho mencionado (se houver). Se o tema for vago ("quero falar sobre ROAS"), não assumir — incluir no briefing as suposições e marcar como "a confirmar".

2. **Definir a persona**: Identificar quem é o leitor alvo. Qualificar com: nível de experiência (iniciante / intermediário / avançado), contexto atual (freelancer / agência / in-house), momento da jornada (descobrindo / implementando / escalando). Usar o contexto do Ecossistema Minimal (nichos: imobiliário, odonto, varejo) para tornar a persona específica.

3. **Mapear a dor primária**: A dor que mais dói para aquela persona hoje. Deve ter uma consequência concreta: perdeu R$X, perdeu Y clientes, ficou Z meses sem resultado, não consegue escalar acima de R$X/mês.

4. **Definir a transformação prometida**: Estado A (situação atual com dor) → Estado B (resultado após aplicar o framework). Deve ser específica: "De CPL R$68 para CPL ≤ R$30" é transformação. "Melhores resultados" não é.

5. **Escolher o tipo de carrossel**: Baseado no objetivo, selecionar o mais adequado:
   - **Framework**: ensina estrutura replicável → melhor para saves e autoridade
   - **Case Study**: mostra resultado real → melhor para conversão e prova social
   - **Desmistificação**: quebra crença limitante → melhor para shares e discussão
   - **Comparação**: Antes/Depois ou Errado/Certo → melhor para identificação
   - **Lista numerada**: X passos/erros/dicas → melhor para completude e follow

6. **Definir o objetivo de CTA**: Captura de lead ("comente PALAVRA") ou venda direta ("diagnóstico no link da bio") ou awareness ("salve para usar").

## Output Format

```yaml
persona:
  descricao: "Quem é o leitor alvo"
  nivel: "iniciante | intermediário | avançado"
  contexto: "freelancer | agência | in-house"
  momento: "descobrindo | implementando | escalando"

dor_primaria:
  descricao: "Qual é a dor principal"
  consequencia: "Consequência concreta (R$, tempo, resultado perdido)"

transformacao_prometida:
  estado_a: "Situação atual do leitor"
  estado_b: "Situação após aplicar o framework"

tipo_carrossel: "framework | case_study | desmistificacao | comparacao | lista_numerada"
justificativa_tipo: "Por que este tipo é o mais adequado"

objetivo_cta: "captura_lead | venda_direta | awareness"
cta_sugerida: "Texto da CTA (ex: Comente ROAS para o framework)"

contexto_marca:
  pilar: "Qual pilar do Ecossistema Minimal mais se conecta"
  posicionamento: "Como conectar com 'sem guru, operação real'"
  prova_social: "Dado do Ecossistema Minimal que pode ser usado (ex: +75 clientes)"
```

## Output Example

> Use como referência de qualidade, não como template rígido.

```yaml
persona:
  descricao: "Gestor de tráfego freelancer que atende imobiliárias no nicho MCMV"
  nivel: "intermediário"
  contexto: "freelancer"
  momento: "implementando"

dor_primaria:
  descricao: "CPL alto (R$50-80/lead) que consome toda a margem da campanha"
  consequencia: "Cliente insatisfeito, risco de cancelamento do contrato de R$3.5k/mês"

transformacao_prometida:
  estado_a: "Gastando R$60/lead qualificado, margem apertada, cliente questionando o serviço"
  estado_b: "CPL ≤ R$30, campanha escalável, cliente pedindo para aumentar verba"

tipo_carrossel: "framework"
justificativa_tipo: "Gestor intermediário busca estrutura replicável, não apenas inspiração. Framework gera saves e posiciona como autoridade."

objetivo_cta: "captura_lead"
cta_sugerida: "Comente 'CPL' para receber o checklist de qualificação de lead para imobiliárias"

contexto_marca:
  pilar: "Minimal Marketing (agência de tráfego)"
  posicionamento: "Framework testado em +75 clientes, não teoria de curso"
  prova_social: "+R$1M em verba gerenciada com foco em resultado real"
```

## Quality Criteria

- [ ] Persona qualificada com nível + contexto + momento da jornada (não genérica)
- [ ] Dor tem consequência concreta em R$, tempo ou resultado perdido
- [ ] Transformação tem estado A e B específicos (não "melhores resultados")
- [ ] Tipo de carrossel escolhido com justificativa
- [ ] CTA conectada ao objetivo (captura vs venda vs awareness)
- [ ] Contexto do Ecossistema Minimal presente

## Veto Conditions

Reject and redo if ANY are true:
1. Persona genérica sem nível de experiência E contexto E momento da jornada
2. Transformação prometida vaga ("melhores resultados", "mais sucesso") sem métricas
