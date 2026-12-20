[Português](README.md) | [English](README.en.md)

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:2563EB,50:4F46E5,100:7C3AED&text=TalentoFlow&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Recrutamento%20inteligente%20com%20automa%C3%A7%C3%A3o%20e%20IA%2C%20de%20ponta%20a%20ponta&descSize=20&descAlignY=60" width="100%" alt="TalentoFlow, recrutamento inteligente com automação e IA, de ponta a ponta" />

<p align="center">
  <img src="https://img.shields.io/badge/Automa%C3%A7%C3%A3o-com%20IA-7C3AED?style=for-the-badge" alt="Automação com IA" />
  <img src="https://img.shields.io/badge/Fluxo-n8n-2563EB?style=for-the-badge" alt="Fluxo em n8n" />
  <img src="https://img.shields.io/badge/Parecer-JSON%20validado-4F46E5?style=for-the-badge" alt="Parecer em JSON validado" />
  <img src="https://img.shields.io/badge/Demonstra%C3%A7%C3%A3o-dados%20fict%C3%ADcios-0EA5E9?style=for-the-badge" alt="Demonstração com dados fictícios" />
</p>

**Por Nathália Carvalho, engenheira de software e desenvolvedora fullstack, automação e IA.**

👉 **Acesse e teste o sistema no ar:** https://nathycarvalhodev.github.io/talentoflow/

> Todos os dados da demonstração são fictícios. Nenhuma pessoa, empresa ou vaga real aparece no sistema.

![Tela do TalentoFlow com vagas, entrega de currículo, parecer e dashboard](print.png)

*Tela da demonstração do TalentoFlow, com dados fictícios: vagas abertas, entrega de currículo, parecer da triagem e dashboard de quem recruta.*

---

## Sumário

1. [O problema que ele resolve](#1-o-problema-que-ele-resolve)
2. [O que o sistema faz](#2-o-que-o-sistema-faz)
3. [Resultados e impacto](#3-resultados-e-impacto)
4. [A jornada de quem se candidata](#4-a-jornada-de-quem-se-candidata)
5. [A jornada de quem recruta](#5-a-jornada-de-quem-recruta)
6. [O fluxo de automação passo a passo](#6-o-fluxo-de-automação-passo-a-passo)
7. [O parecer estruturado](#7-o-parecer-estruturado)
8. [Deduplicação: uma pessoa, um perfil](#8-deduplicação-uma-pessoa-um-perfil)
9. [Fit cultural para o RH](#9-fit-cultural-para-o-rh)
10. [Banco de talentos e reaproveitamento](#10-banco-de-talentos-e-reaproveitamento)
11. [Arquitetura](#11-arquitetura)
12. [Decisões técnicas e aprendizados](#12-decisões-técnicas-e-aprendizados)
13. [Como testar em dois minutos](#13-como-testar-em-dois-minutos)
14. [Sobre a autora](#14-sobre-a-autora)

---

## 1. O problema que ele resolve

Quem recruta para vagas com muita rotatividade conhece a cena: a mesma pessoa se candidata hoje para uma vaga, mês que vem para outra, e cada vez vira um cadastro novo. O histórico se perde, a triagem recomeça do zero e a caixa de entrada vira o banco de dados oficial.

O TalentoFlow nasceu para acabar com isso. A ideia central é simples e muda tudo: **candidato único, com múltiplas interações**. A pessoa tem um perfil-mestre, com competências, disponibilidade, portfólio e histórico completo. Cada nova candidatura entra nesse mesmo perfil, e a triagem com IA compara o perfil com a vaga e entrega um parecer pronto para a decisão humana.

## 2. O que o sistema faz

- 📋 **Abertura de vaga por formulário**, com normalização automática dos requisitos
- 📝 **Entrega de currículo pelo site**, com competências, disponibilidade e resumo de portfólio
- 🛡️ **Deduplicação em camadas**, para ninguém virar dois cadastros
- 🧠 **Triagem com agente de IA**, comparando currículo e vaga
- ✅ **Parecer estruturado em JSON validado**, com score, pontos fortes, lacunas e veredito
- 📊 **Dashboard de quem recruta**, com ranking por compatibilidade e funil do processo
- 📬 **Relatório por e-mail**, legível, sem copiar e colar nada
- 🤝 **Fit cultural no parecer**, com score por critério para o RH decidir com contexto
- 🌱 **Banco de talentos vivo**, com busca e reaproveitamento quando abre vaga nova
- 🧾 **Auditoria de cada execução** do fluxo, etapa por etapa

## 3. Resultados e impacto

O ganho do TalentoFlow não está em automatizar por automatizar. Está em tirar da frente de quem recruta o trabalho repetitivo e devolver tempo para a parte que só gente faz bem: conversar, avaliar contexto e decidir.

- 🧠 **Triagem que lê o currículo e devolve parecer estruturado.** Em vez de uma pilha de currículos para abrir um por um, cada candidatura chega com score de compatibilidade, pontos fortes, lacunas e veredito, sempre no mesmo formato. Comparar pessoas deixa de depender de memória e de planilha.
- 🤝 **Fit cultural para o RH decidir com contexto.** Técnica e cultura aparecem separadas, critério por critério, com a leitura de cada score. A entrevista já nasce sabendo o que validar, e nenhuma decisão é tomada por um número sozinho.
- 🌱 **Banco de talentos reaproveitado, não esquecido.** Pessoa boa sem vaga certa no momento fica guardada com motivo, área desejada e histórico. Quando a vaga nova abre, o fluxo busca no banco antes de começar do zero e convida quem combina de volta, sem novo cadastro.
- 🛡️ **Deduplicação que mantém um perfil por pessoa.** E-mail, telefone e similaridade de nome evitam cadastros repetidos. Quem se candidata de novo soma uma interação ao histórico, e quem recruta enxerga a trajetória inteira em um lugar só.
- 📬 **Parecer pronto para usar.** O relatório chega por e-mail e alimenta o ranking e o funil do dashboard. Nada de copiar e colar entre caixa de entrada, planilha e sistema.
- 🧾 **Cada execução auditável.** Se alguma etapa falhar, o registro mostra onde parou. Automação confiável é automação que pode ser conferida.

A IA tria, organiza e explica. A decisão final continua humana, que é onde ela deve estar.

---

## 4. A jornada de quem se candidata

1. A pessoa vê as vagas abertas, com área, modelo de trabalho e competências pedidas.
2. Escolhe a vaga e entrega o currículo em um envio só: nome, e-mail, disponibilidade, competências e resumo com portfólio.
3. A triagem roda na hora e a pessoa vê o próprio resultado: score de compatibilidade, fit cultural, pontos fortes e lacunas. No formulário, ela também conta como gosta de trabalhar, e isso alimenta a avaliação de cultura.
4. Se ela já tinha perfil, o sistema reconhece e soma a nova interação ao histórico, sem pedir cadastro de novo.
5. Se a pessoa é boa e a vaga atual não é a combinação certa, ela não recebe um não seco e some. O perfil entra no **banco de talentos** e volta a ser considerado na próxima abertura.

## 5. A jornada de quem recruta

1. Abre a vaga pelo formulário de abertura. O fluxo normaliza os dados e publica.
2. Recebe o parecer de cada candidatura por e-mail, já estruturado.
3. Acompanha o **ranking** por compatibilidade no dashboard, sem abrir currículo por currículo.
4. Move as pessoas pelo **funil**: nova candidatura, triagem com IA, parecer pronto, entrevista.
5. Abre o detalhe de qualquer perfil e vê pontos fortes, lacunas, **fit cultural por critério**, histórico e o parecer completo.
6. Guarda no banco de talentos quem combina com a empresa e ainda não tem vaga, com o motivo registrado.
7. Ao abrir vaga nova, recebe as sugestões do banco já ordenadas por técnica e fit, e convida a pessoa de volta com um clique.
8. Decide. A IA tria e organiza, a decisão final continua humana.

## 6. O fluxo de automação passo a passo

O coração do TalentoFlow é um fluxo orquestrado em **n8n**, onde cada nó tem uma responsabilidade só:

![Diagrama do fluxo do TalentoFlow: vaga aberta e currículo entram na triagem com IA, que gera o parecer estruturado e o fit cultural, e a pessoa boa sem vaga fica no banco de talentos para reaproveitamento](fluxo.png)

*Diagrama do fluxo do TalentoFlow, desenhado para explicar o caminho da candidatura. Não é um print de tela: a vaga e o currículo se encontram na triagem com IA, que devolve o parecer estruturado e o fit cultural, e quem combina com a empresa fica no banco de talentos até a vaga certa abrir.*

| Etapa | Nó | O que acontece |
|---|---|---|
| 1 | 📝 Formulário do site | Vaga ou candidatura entra pela página |
| 2 | 🔗 Webhook | Recebe o envio e confirma o recebimento |
| 3 | 🧹 Normalização em JavaScript | Limpa campos, padroniza competências, valida obrigatórios |
| 4 | 🛡️ Deduplicação | Procura a pessoa por e-mail, telefone e similaridade de nome |
| 5 | 🧠 Agente de IA | Compara currículo e vaga e monta a avaliação |
| 6 | 🤝 Fit cultural | Avalia a combinação com o jeito do time, critério por critério |
| 7 | ✅ Validação do JSON | Confere o formato do parecer e tenta de novo se vier quebrado |
| 8 | 🗄️ Banco de dados | Grava perfil, candidatura, scores, fit e histórico |
| 9 | 📬 E-mail do parecer | Envia o relatório legível para quem recruta |
| 10 | 📊 Dashboard | Ranking, fit e funil atualizados na hora |
| 11 | 🌱 Banco de talentos | Pessoa boa sem vaga fica guardada, com motivo e área desejada |
| 12 | 🔎 Busca e reaproveitamento | Vaga nova busca no banco, ordena por combinação e convida quem volta |

Entre uma etapa e outra existem validações e tratamento de erro. Se a IA responder fora do formato, o fluxo não grava lixo no banco: ele valida, tenta de novo e registra o ocorrido na auditoria.

### O canvas completo, nó por nó

![Canvas do fluxo n8n do TalentoFlow com 18 nós em 5 blocos: entrada, perfil único, inteligência, entrega e registro e banco de talentos](canvas-n8n.svg)

*Canvas do fluxo n8n desenhado para esta página, fiel aos 18 nós do workflow: 2 webhooks, nós de código em JavaScript, consultas ao banco, decisão IF, 2 agentes de IA com validação de JSON, e-mail, resposta ao webhook, auditoria e o circuito do banco de talentos. Na página do sistema, cada nó do canvas é clicável e mostra entrada, saída e tratamento de erro.*

| Nº | Nó | Tipo no n8n | Entrada | Saída |
|---|---|---|---|---|
| 1 | 🔗 **Webhook Candidatura** | Webhook | Nome, e-mail, vaga, competências, respostas de cultura e resumo do currículo. | Payload bruto da candidatura, entregue ao próximo nó. |
| 2 | 🧹 **Normalizar Candidatura** | Code · JavaScript | Payload bruto do webhook. | Candidatura limpa e padronizada, no formato que o resto do fluxo espera. |
| 3 | 🔎 **Buscar Perfil Existente** | Postgres · SQL | E-mail, telefone e nome normalizados. | Perfil encontrado, com histórico completo, ou sinal de pessoa nova. |
| 4 | 🔀 **Perfil Já Existe?** | IF | Resultado da busca de perfil. | Rota sim para atualizar, rota não para criar. |
| 5a | ♻️ **Atualizar Perfil Único** | Postgres · SQL | Perfil existente mais dados novos da candidatura. | Perfil único atualizado, pronto para a triagem. |
| 5b | ✨ **Criar Perfil Novo** | Postgres · SQL | Candidatura normalizada de pessoa nova. | Perfil criado com identificador único. |
| 6 | 💼 **Buscar Vaga** | Postgres · SQL | Identificador da vaga escolhida. | Requisitos da vaga que alimentam os agentes de IA. |
| 7 | 🧠 **Agente de IA Triagem** | AI Agent · LLM | Perfil da pessoa, resumo do currículo e requisitos da vaga. | Avaliação técnica estruturada, pronta para validação. |
| 8 | 🤝 **Agente Fit Cultural** | AI Agent · LLM | Respostas de cultura da pessoa e perfil cultural da vaga. | Score de fit cultural com leitura curta por critério, para o RH decidir com contexto. |
| 9 | ✅ **Validar Parecer JSON** | Code · JavaScript | Avaliação técnica e fit cultural dos agentes. | Parecer estruturado validado, no mesmo formato sempre. |
| 10 | 🗄️ **Gravar Candidatura e Parecer** | Postgres · SQL | Parecer validado e perfil da pessoa. | Registro completo que alimenta ranking, funil e dashboard. |
| 11 | 🧾 **Registrar Auditoria** | Postgres · SQL | Eventos de cada etapa da execução. | Trilha de auditoria consultável da candidatura inteira. |
| 12 | 📬 **Enviar Parecer por E-mail** | E-mail | Parecer estruturado gravado. | E-mail de relatório para o RH, com link para o dashboard. |
| 13 | ↩️ **Responder Webhook** | Respond to Webhook | Resultado final da triagem. | Resposta imediata na tela de quem se candidatou. |
| 14 | 🌱 **Decidir Banco de Talentos** | Code · JavaScript | Score técnico, fit cultural e contexto da vaga. | Decisão de guardar ou seguir no processo, com motivo. |
| 15 | 📣 **Webhook Vaga Aberta** | Webhook | Dados da vaga nova publicada. | Evento de vaga aberta que dispara o reaproveitamento. |
| 16 | 🔎 **Buscar no Banco de Talentos** | Code · JavaScript | Requisitos da vaga nova e perfis guardados. | Lista ordenada de pessoas combinando, com scores. |
| 17 | 💌 **Convidar Reaproveitados** | Code · JavaScript | Lista de pessoas combinando com a vaga nova. | Convite enviado e perfil movido para parecer pronto. |

#### Como cada bloco trabalha

**1. Entrada.** O webhook recebe a candidatura no instante do envio e o nó de código em JavaScript normaliza tudo antes de qualquer decisão: e-mail, telefone, competências e textos padronizados. Dado sujo não entra no resto do fluxo.

**2. Perfil único.** O fluxo procura a pessoa no banco antes de criar cadastro, em camadas: e-mail exato, telefone normalizado e similaridade de nome. O nó IF separa os caminhos de atualizar o perfil único ou criar um novo, e o nó de busca de vaga carrega os requisitos reais que os agentes vão usar.

**3. Inteligência.** Dois agentes de IA com perguntas diferentes. O agente de triagem compara currículo e vaga e monta score, pontos fortes e lacunas. O agente de fit cultural avalia colaboração, autonomia, aprendizado contínuo, comunicação clara, foco em resultado e adaptabilidade, critério por critério. O nó de validação confere o JSON dos dois antes de gravar: formato quebrado volta para nova tentativa e fica registrado, nunca vira lixo no banco.

**4. Entrega e registro.** O parecer validado é gravado ligado ao perfil único, a auditoria registra horário, etapa e resultado de cada execução, o e-mail com o relatório legível chega para quem recruta e a resposta ao webhook confirma tudo na tela de quem se candidatou.

**5. Banco de talentos.** A regra de decisão em código guarda quem tem fit cultural bom e técnica fora da vaga atual, com motivo e área desejada. Quando uma vaga nova abre, o segundo webhook acorda a busca no banco, ordena quem combina pela soma de técnica e fit e convida a pessoa de volta reaproveitando o perfil, sem novo cadastro e sem pedir o currículo de novo.

#### Tratamento de erro, sem silêncio

- Campo obrigatório faltando é recusado na entrada, com resposta clara para a tela.
- Falha de consulta ao banco para o fluxo e registra. Nunca cria duplicado por pressa.
- IA fora do formato não é gravada: validação, nova tentativa e registro na auditoria.
- E-mail que não sai entra em nova tentativa, e o dashboard continua sendo a fonte oficial.
- Banco vazio retorna lista vazia registrada, sem erro para quem abriu a vaga.

## 7. O parecer estruturado

Em vez de um texto solto difícil de comparar, cada triagem gera um parecer no mesmo formato sempre:

```json
{
  "candidato": "Marina Duarte Silva",
  "vaga": "Analista de Automação e IA",
  "score_compatibilidade": 100,
  "veredito": "Recomendar para entrevista",
  "pontos_fortes": ["n8n", "Automação", "IA e LLMs", "JavaScript", "API REST"],
  "lacunas": [],
  "fit_cultural": {
    "score": 85,
    "veredito": "Fit alto",
    "criterios": [
      { "criterio": "Colaboração", "score": 92, "leitura": "Combina com o jeito do time" },
      { "criterio": "Autonomia", "score": 92, "leitura": "Combina com o jeito do time" },
      { "criterio": "Aprendizado contínuo", "score": 92, "leitura": "Combina com o jeito do time" },
      { "criterio": "Comunicação clara", "score": 78, "leitura": "Traz esse valor, time pede menos disso" },
      { "criterio": "Foco em resultado", "score": 92, "leitura": "Combina com o jeito do time" },
      { "criterio": "Adaptabilidade", "score": 65, "leitura": "Neutro para esta vaga" }
    ]
  },
  "banco_de_talentos": {
    "no_banco": false,
    "motivo": null,
    "area_desejada": null
  },
  "disponibilidade": "Imediata",
  "interacoes_no_perfil": 2,
  "proxima_acao": "Agendar entrevista"
}
```

Com o parecer estruturado, o dashboard consegue ordenar, filtrar e comparar candidaturas sem esforço manual. É a diferença entre automação que só move dados e automação que entrega decisão.

## 8. Deduplicação: uma pessoa, um perfil

A deduplicação trabalha em camadas, da mais certa para a mais provável:

1. **E-mail exato.** Achou, é a mesma pessoa.
2. **Telefone normalizado.** Só dígitos, com código do país padronizado.
3. **Similaridade de nome.** Para o caso de e-mail novo com o mesmo nome e competências parecidas, com revisão antes de unir.

Quando a pessoa já existe, a nova candidatura não cria cadastro novo. Ela entra no perfil-mestre, o contador de interações sobe e quem recruta enxerga a trajetória inteira: vagas anteriores, scores anteriores e evolução das competências.

## 9. Fit cultural para o RH

Competência técnica diz se a pessoa sabe fazer. Fit cultural ajuda o RH a enxergar se ela combina com o jeito daquele time trabalhar. No TalentoFlow, o parecer traz os dois, separados, para ninguém confundir uma coisa com a outra.

Os critérios avaliados são seis:

| Critério | O que o parecer observa |
|---|---|
| 🤝 Colaboração | Trabalha bem junto, compartilha e ajuda o time a andar |
| 🧭 Autonomia | Toca o próprio trabalho sem precisar de empurrão constante |
| 📚 Aprendizado contínuo | Gosta de estudar, testar e evoluir na função |
| 💬 Comunicação clara | Explica, registra e avisa antes de virar problema |
| 🎯 Foco em resultado | Prioriza entrega e impacto, não só tarefa cumprida |
| 🌊 Adaptabilidade | Lida bem com mudança de prioridade e cenário novo |

Cada critério recebe um score e uma leitura curta, como "combina com o jeito do time" ou "time pede, pessoa não destacou". O score geral de fit aparece no ranking, no detalhe do perfil e dentro do parecer estruturado. Assim, duas pessoas com técnica parecida podem ser comparadas também pelo encaixe com a cultura, e a conversa da entrevista já nasce com os pontos certos para validar.

Importante: fit cultural aqui é apoio para a decisão humana, nunca uma sentença automática. Quem recruta vê o porquê de cada score e decide com contexto.

## 10. Banco de talentos e reaproveitamento

Recrutamento bom não joga fora gente boa. Quando uma pessoa combina com a empresa, mas a vaga certa ainda não existe ou já foi preenchida, o perfil entra no **banco de talentos** em vez de se perder numa caixa de entrada.

O fluxo do banco funciona assim:

1. **Entrada no banco.** Acontece de dois jeitos: o RH guarda a pessoa pelo botão no parecer, ou a triagem percebe fit cultural bom com técnica fora da vaga atual e guarda automaticamente, registrando o motivo e a área desejada.
2. **Perfil guardado por inteiro.** Competências, fit cultural, disponibilidade, histórico de interações e motivo de estar no banco ficam juntos no perfil único. Nada de planilha paralela.
3. **Busca a qualquer momento.** O RH pesquisa no banco por nome, competência ou área, e compara cada pessoa com a vaga escolhida. A lista já vem ordenada pela soma de técnica e fit.
4. **Vaga nova dispara a busca.** Ao publicar uma vaga pelo formulário de abertura, o fluxo varre o banco antes de qualquer divulgação, encontra quem combina e registra as sugestões na auditoria.
5. **Reaproveitamento sem novo cadastro.** Com um clique, a pessoa é convidada de volta para a vaga: o perfil sai do banco, entra no funil com parecer pronto, o histórico ganha uma interação e ninguém preenche formulário de novo.

Na demonstração, três pessoas fictícias já estão no banco esperando a vaga certa. Abra uma vaga nova de automação no fim da página e veja o fluxo encontrar quem já estava guardado.

## 11. Arquitetura

```text
Site (formulários de vaga e candidatura)
        |
        v
Webhook n8n
        |
        v
Normalização e validação (JavaScript)
        |
        v
Deduplicação do perfil
        |
        v
Agente de IA (compatibilidade e fit cultural)
        |
        v
Validação do parecer em JSON
        |
        +--> Banco de dados (perfis, vagas, candidaturas, auditoria)
        +--> E-mail com o relatório para quem recruta
        +--> Dashboard (ranking, fit, funil e detalhe do perfil)
        +--> Banco de talentos (busca e reaproveitamento em vaga nova)
```

- **Front-end:** React com TypeScript na versão completa, página compilada na demonstração pública
- **Automação:** n8n orquestrando webhook, normalização, agente de IA, banco e e-mail
- **IA:** agente com LLM gerando parecer estruturado, com validação de saída
- **Banco de dados:** relacional, com perfis únicos, candidaturas, scores e trilha de auditoria
- **Segurança:** credenciais fora do código, dados pessoais só no banco, demonstração pública apenas com dados fictícios

## 12. Decisões técnicas e aprendizados

- **Saída da IA sempre validada.** Modelo de linguagem às vezes responde fora do formato. O fluxo trata isso como parte do desenho, não como surpresa.
- **Perfil único desde o começo.** Corrigir duplicidade depois custa muito mais caro do que deduplicar na entrada.
- **Parecer estruturado, não texto livre.** Estrutura permite ranking, filtro e comparação. Texto livre permite só leitura.
- **Auditoria em cada execução.** Quando algo falha, a pergunta certa é onde parou. O registro responde.
- **Técnica e cultura separadas.** Score de competência e score de fit cultural aparecem lado a lado, sem misturar. O RH enxerga o porquê de cada um.
- **Banco de talentos desde o desenho.** Pessoa boa sem vaga é ativo da empresa, não descarte. O reaproveitamento entra no fluxo, não como favor manual.
- **Decisão final humana.** A automação tira o trabalho repetitivo da frente e deixa a decisão com quem recruta.

## 13. Como testar em dois minutos

1. Abra https://nathycarvalhodev.github.io/talentoflow/
2. Clique em **Preencher com exemplo** na entrega de currículo e envie. Repare que o perfil já existia e foi reaproveitado, sem duplicar.
3. Veja o parecer com score técnico, **fit cultural por critério**, pontos fortes, lacunas e o JSON gravado.
4. Desça até o dashboard e encontre a pessoa no ranking, com técnica e fit lado a lado, e no funil.
5. Visite o **banco de talentos**, busque por uma competência, como n8n, e veja quem já está guardado esperando vaga.
6. Abra uma vaga nova pelo formulário do fim da página, por exemplo Analista de Automação com n8n e JavaScript, e veja o fluxo sugerir quem já estava no banco.
7. Convide uma pessoa do banco para a vaga e repare: ela volta ao funil sem novo cadastro, com o histórico preservado.

## 14. Sobre a autora

Sou **Nathália Carvalho**, engenheira de software e desenvolvedora fullstack com foco em automação e IA. Construo sistemas completos, do banco de dados à tela, e fluxos de automação que rodam em produção. Já liderei equipe júnior de automação e IA e entreguei sistemas de gestão, educação e operação usados no dia a dia de empresas.

- 🌐 Portfólio: https://nathycarvalhodev.github.io/
- 💻 GitHub: https://github.com/nathycarvalhodev
- 💼 LinkedIn: https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,50:4F46E5,100:2563EB&section=footer" width="100%" alt="" />
