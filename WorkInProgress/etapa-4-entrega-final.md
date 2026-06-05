# Etapa 4 — Entrega Final

## 📖 Visão Geral

Após a definição do norte estratégico, da estrutura editorial e da consolidação do guideline corporativo, esta etapa apresenta os artefatos finais produzidos para utilização prática pela organização.

O objetivo é fornecer modelos reutilizáveis que permitam a criação de newsletters internas consistentes, reduzindo ruídos de comunicação e acelerando a adoção de novos produtos e funcionalidades.

A entrega final é composta por três elementos:

1. Modelo completo para E-mail e Intranet
2. Modelo resumido para Slack e Teams
3. Prompt gerador reutilizável para IA

------

# 📰 Modelo Completo — E-mail / Intranet

## 📰 Newsletter Interna — Novidades de Produto (SEMANA/DATA)

### 👋 Abertura

Nesta semana reunimos as principais novidades de produto, melhorias e lançamentos que impactam diretamente o dia a dia das equipes.

Confira o que mudou, por que isso importa e quais ações recomendamos para aproveitar os novos recursos disponíveis.

------

## 🚀 Novidades da Semana

### ⭐ Portal de Onboarding 2.0

**O que é:**
Nova área centralizada com trilhas de aprendizado por função e checklists automatizados.

**Por que isso importa:**
Reduz dúvidas recorrentes e acelera a produtividade dos novos colaboradores.

**Pra quem é:**
Novos colaboradores e gestores responsáveis pelo onboarding.

**Como acessar/usar:**
Intranet → Pessoas → Onboarding → Portal 2.0

**Status:**
Rollout (30% das áreas)

**Links úteis:**

- https://intranet/portal-onboarding
- https://docs/onboarding2

📣 **CTA:**
Teste a trilha da sua área e envie feedback no canal #onboarding-feedback.

------

### ⭐ Catálogo de Produtos Internos

**O que é:**
Página única com todos os produtos internos, responsáveis e guias rápidos.

**Por que isso importa:**
Facilita a descoberta de ferramentas e reduz retrabalho.

**Pra quem é:**
Todos os colaboradores.

**Como acessar/usar:**
Intranet → Produtos → Catálogo.

**Status:**
Lançado.

**Links úteis:**

- https://intranet/catalogo-produtos

📣 **CTA:**
Favorite a página e sugira produtos ainda não cadastrados.

------

### ⭐ Integração SSO no Painel de Vendas

**O que é:**
Login único utilizando SSO (Single Sign-On).

**Por que isso importa:**
Reduz a necessidade de múltiplas senhas e melhora a experiência de acesso.

**Pra quem é:**
Equipe Comercial e Customer Success.

**Como acessar/usar:**
Acesse normalmente o painel; a autenticação ocorrerá automaticamente.

**Status:**
Beta.

**Links úteis:**

⚠️ Informação pendente

📣 **CTA:**
Participantes do beta devem registrar bugs no canal #painel-vendas.

------

## 🧠 Resumo Executivo

- Portal de Onboarding 2.0 iniciou rollout para acelerar integração de novos colaboradores.
- Catálogo de Produtos Internos centraliza acesso a ferramentas corporativas.
- SSO no Painel de Vendas simplifica autenticação e aumenta segurança.

------

## ❓ FAQ Rápido

### Já está disponível para todos?

Depende da novidade. Consulte o campo Status em cada item.

### Onde tirar dúvidas?

Utilize o canal informado no CTA de cada novidade.

### Como solicitar acesso?

Consulte o responsável ou a documentação associada ao produto.

------

## 📬 Encerramento

Caso identifique informações desatualizadas ou tenha sugestões para próximas edições, utilize os canais indicados em cada novidade.

Até a próxima edição.

------

# 💬 Modelo Resumido — Slack / Teams

```text
🚀 Novidades de Produto da Semana

⭐ Portal de Onboarding 2.0
• Nova área centralizada para onboarding
• Status: Rollout
• CTA: Teste e envie feedback
🔗 https://intranet/portal-onboarding

⭐ Catálogo de Produtos Internos
• Página única com produtos e responsáveis
• Status: Lançado
• CTA: Favorite e sugira melhorias
🔗 https://intranet/catalogo-produtos

⭐ SSO no Painel de Vendas
• Login único via SSO
• Status: Beta
• CTA: Reporte bugs no canal oficial

🧠 Resumo
• Novo portal de onboarding
• Catálogo centralizado
• Login único para vendas

❓ Dúvidas:
Consulte os canais indicados em cada novidade.
```

------

# 🧠 Prompt Gerador de Newsletter

## Objetivo

Gerar newsletters internas padronizadas utilizando Inteligência Artificial, mantendo o alinhamento com o guideline corporativo.

------

### Prompt

```text
Você é um(a) especialista em Comunicação Interna de produtos digitais.

Sua tarefa é criar uma newsletter interna para divulgação de novos produtos, funcionalidades, melhorias e atualizações.

REGRAS

- Escreva em Português do Brasil.
- Utilize tom claro, humano e objetivo.
- Evite marketing exagerado.
- Explique siglas na primeira ocorrência.
- Utilize títulos curtos.
- Priorize listas e bullets.
- Não invente informações.
- Caso falte algum dado, escreva:
  ⚠️ Informação pendente
- Toda novidade deve conter:
  - O que é
  - Por que isso importa
  - Pra quem é
  - Como acessar
  - Status
  - Links úteis
  - CTA

FORMATO DE SAÍDA

# 📰 Newsletter Interna — Novidades de Produto (SEMANA/DATA)

## 👋 Abertura

## 🚀 Novidades da Semana

### ⭐ Nome da Funcionalidade

- O que é:
- Por que isso importa:
- Pra quem é:
- Como acessar:
- Status:
- Links úteis:
- CTA:

(Repetir para cada novidade)

## 🧠 Resumo Executivo

(3 bullets)

## ❓ FAQ Rápido

(Até 5 perguntas)

## 📬 Encerramento

DADOS DE ENTRADA

SEMANA/DATA:
[TEXTO]

TEMA GERAL:
[TEXTO]

NOVIDADE 1
Nome:
O que é:
Por que importa:
Pra quem é:
Como usar:
Status:
Links:
CTA:

NOVIDADE 2
Nome:
O que é:
Por que importa:
Pra quem é:
Como usar:
Status:
Links:
CTA:

NOVIDADE 3
Nome:
O que é:
Por que importa:
Pra quem é:
Como usar:
Status:
Links:
CTA:
```

------

# 📂 Artefatos Produzidos

Ao final do desafio foram produzidos os seguintes entregáveis:

## Documentação

- etapa-1-norte-do-guideline.md
- etapa-2-estrutura-editorial.md
- etapa-3-guideline-completo.md
- etapa-4-entrega-final.md

## Templates

- newsletter-email.md
- newsletter-slack.md

## Prompt Final

- prompt-final-newsletter.md

------

# 🎯 Resultado Obtido

A solução desenvolvida permite transformar um processo informal e sujeito a ruídos em uma comunicação estruturada, repetível e escalável.

Com o guideline e o prompt gerador, qualquer colaborador consegue produzir newsletters consistentes que respondem claramente:

- O que mudou?
- Por que isso importa?
- Para quem importa?
- Como acessar?
- O que deve ser feito agora?

Dessa forma, a organização reduz dúvidas, melhora o alinhamento entre equipes e aumenta a adoção dos produtos divulgados.