# Domain Framework — Produção de Carrossel Instagram
Squad: instagram-carrossel | Versão: 1.0

---

## Framework Operacional: Da Pauta ao Carrossel Publicável

### Fase 1 — Briefing Estratégico (Beatriz Briefing)

**Input:** Tema/objetivo fornecido pelo usuário
**Output:** Brief estratégico + 5 ângulos de abordagem

**Passos:**
1. Identificar o nicho/persona do público-alvo do post
2. Mapear a dor específica que o carrossel vai resolver
3. Definir a transformação prometida (do estado A para o estado B)
4. Selecionar o tipo de carrossel mais adequado:
   - **Framework**: ensina estrutura replicável (melhor para saves)
   - **Case Study**: mostra resultado real (melhor para conversão)
   - **Desmistificação**: quebra crença limitante (melhor para shares)
   - **Comparação**: Antes vs Depois / Errado vs Certo (melhor para engajamento)
   - **Lista numerada**: X passos/dicas/erros (melhor para completude)
5. Gerar 5 ângulos distintos para o mesmo tema

### Fase 2 — Criação de Hook (Carlos Carrossel)

**Input:** Ângulo selecionado pelo usuário
**Output:** 3 variantes de hook (A/B/C)

**Anatomia do Hook Perfeito:**
- **Variante A — Número/Erro**: "[Número chocante] + [Consequência] em [Timeframe]"
  - Ex: "R$23k desperdiçados em 4 meses. Até estruturar assim."
- **Variante B — Provocação**: "[Crença comum] é [Desconstrução radical]"
  - Ex: "Mais verba não resolve. Estrutura de campanha resolve."
- **Variante C — Contraste**: "[Estado atual doloroso] vs [Estado desejado específico]"
  - Ex: "ROAS 0.8:1 | ROAS 4.2:1 — A diferença é 1 mudança"

**Critérios do Hook:**
- Máximo 15 palavras
- Contém número OU contraste OU provocação
- Não revela a solução (cria curiosidade)
- Fala diretamente com o problema do nicho

### Fase 3 — Carrossel Completo (Carlos Carrossel)

**Input:** Hook escolhido + ângulo + brief estratégico
**Output:** 8-10 slides completos + caption + hashtags

**Estrutura Padrão (10 slides):**

| Slide | Tipo | Conteúdo | Palavras |
|-------|------|----------|---------|
| 1 | HOOK | Frase de impacto + número | 8-15 |
| 2 | PROBLEMA | Por que isso acontece com [nicho] | 15-25 |
| 3 | PROMESSA | O que este carrossel vai ensinar | 10-20 |
| 4 | PASSO 1 | Primeiro componente do framework | 15-25 |
| 5 | PASSO 2 | Segundo componente | 15-25 |
| 6 | PASSO 3 | Terceiro componente | 15-25 |
| 7 | PASSO 4 | Quarto componente (opcional) | 15-25 |
| 8 | PROVA | Case real com métricas | 20-30 |
| 9 | CTA SUAVE | "Salve" + "Comente [PALAVRA]" | 15-20 |
| 10 | CTA FORTE | Próximo passo de alta intenção | 20-30 |

**Caption (complementar ao carrossel):**
- Linha 1: Reforça o hook (não copia)
- Linha 2-3: Expande com contexto
- Linha 4: CTA para comentar/salvar
- Hashtags: 5-10, mix de niche + audience + brand

### Fase 4 — Design Visual (Débora Design)

**Input:** Conteúdo textual de cada slide
**Output:** 10 slides HTML/CSS prontos para screenshot

**Sistema de Design Minimal:**
```
Background: #0A0A0A (dark) ou #FFFFFF (light)
Cor de destaque 1: #22C55E (verde Minimal)
Cor de destaque 2: #8B5CF6 (roxo/violeta)
Fonte título: Inter Bold, 56-72px
Fonte corpo: Inter Regular, 28-36px
Fonte destaque: Inter Black, 64-80px (para números)
Padding: 80px todos os lados
Dimensão: 1080×1350px
```

**Regras de Design por Tipo de Slide:**
- **HOOK**: Fundo escuro, texto branco grande, sem imagem
- **FRAMEWORK (passos)**: Número grande em verde, texto em branco
- **PROVA**: Box colorido com número de destaque
- **CTA**: Botão visual ou seta, texto menor mas destacado

### Fase 5 — Revisão e Scoring (Renata Revisão)

**Input:** Carrossel completo (texto + slides)
**Output:** Score 0-100 + APROVADO/REJEITADO + feedback específico

**7 Critérios de Avaliação:**

| # | Critério | Peso | O que verificar |
|---|---------|------|-----------------|
| 1 | Hook de Impacto | 20% | Contém número? Para o scroll? |
| 2 | Especificidade | 15% | Tem métricas reais? Sem vagueza? |
| 3 | Estrutura Narrativa | 15% | Segue hook→problema→framework→prova→CTA? |
| 4 | Voz da Marca | 15% | Tom direto, anti-guru, sem jargão de guru? |
| 5 | CTA Funcional | 15% | CTA específica, indica próximo passo? |
| 6 | Design Legível | 10% | Texto legível no mobile? Contraste adequado? |
| 7 | Coerência Visual | 10% | Identidade Minimal presente? Consistência? |

**Thresholds:**
- **APROVADO**: Score ≥ 75 (sem critério abaixo de 60%)
- **APROVADO COM RESSALVAS**: Score 65-74 (pode publicar com ajuste menor)
- **REJEITADO**: Score < 65 ou qualquer critério abaixo de 40%

---

## Tipos de Carrossel por Objetivo

### 1. Framework Educacional
**Objetivo**: Salves + posicionamento de autoridade
**Estrutura**: Problema → Framework (3-5 passos) → Aplicação
**Exemplo**: "A estrutura que gerou ROAS 4:1 para 12 clientes"

### 2. Case Study
**Objetivo**: Conversão + prova social
**Estrutura**: Contexto → Problema → Solução → Resultado com números
**Exemplo**: "Como um corretor foi de 3 leads/mês para 47 leads/mês"

### 3. Desmistificação
**Objetivo**: Compartilhamentos + discussão
**Estrutura**: Mito declarado → Por que acreditam → Verdade → Prova
**Exemplo**: "O mito dos 'criativos perfeitos' em tráfego pago"

### 4. Comparação (Antes vs Depois)
**Objetivo**: Engajamento + identificação
**Estrutura**: Lado A (errado/ineficaz) → Lado B (certo/eficaz) → Como migrar
**Exemplo**: "Campanha que queima vs campanha que escala — veja a diferença"

### 5. Lista Numerada
**Objetivo**: Completude + follow-back
**Estrutura**: Promessa de N itens → Itens (1 por slide) → CTA
**Exemplo**: "7 métricas que todo gestor de tráfego deve monitorar"
