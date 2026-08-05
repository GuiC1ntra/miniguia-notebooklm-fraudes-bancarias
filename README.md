# 🛡️ Miniguia de Estudos com NotebookLM
## Engenharia Social e Fraudes Bancárias no Brasil: do phishing ao golpe dos "Valores a Receber"

![Desafio](https://img.shields.io/badge/DIO-Desafio%20de%20Projeto-30A3DC?style=flat-square)
![Trilha](https://img.shields.io/badge/Trilha-Bradesco%3A%20Dados%2C%20Ciberseguran%C3%A7a%20e%20GenAI-E94E1B?style=flat-square)
![Ferramenta](https://img.shields.io/badge/Ferramenta-Google%20NotebookLM-4285F4?style=flat-square)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success?style=flat-square)

> Caderno temático construído no **Google NotebookLM** e transformado em um **miniguia de estudo reutilizável**.
> A proposta do desafio é usar IA como ferramenta de **aprendizagem ativa**: curadoria de fontes, pensamento crítico, engenharia de prompts e organização do conhecimento.

---

## 📌 1. Contexto e Objetivos

### 1.1 Assunto de interesse escolhido

**Engenharia social aplicada a fraudes bancárias no Brasil** — com foco em phishing/smishing, uso indevido do Pix e no golpe que se aproveita do serviço legítimo de **"Valores a Receber"** do Banco Central.

Escolhi este tema porque ele está diretamente conectado ao projeto em que atuo, o
[**AntiFraude**](https://github.com/JhonatanVitorio/AntiFraude) — um sistema de detecção de links suspeitos ligados a golpes de "Valores a Receber", construído com **Java + Spring Boot, IA e Threat Intelligence**.
Ou seja: o caderno temático não é um estudo solto, ele alimenta decisões técnicas reais de um produto de segurança.

### 1.2 Objetivos de estudo

| # | Objetivo | Resultado esperado |
|---|---|---|
| 1 | Entender a **anatomia** de um golpe de engenharia social bancária (isca → pretexto → urgência → captura → monetização) | Modelo mental para classificar qualquer golpe novo |
| 2 | Mapear **sinais observáveis** (IoCs) que tornam um link ou mensagem suspeito | Lista de heurísticas candidatas a virar regra no AntiFraude |
| 3 | Consolidar o **vocabulário técnico** de fraude e Threat Intelligence em português | Glossário próprio (seção 5.2) |
| 4 | Comparar **camadas de defesa**: usuário, instituição financeira e tecnologia | Visão de arquitetura antifraude, não só de "dica de segurança" |
| 5 | Criar uma **rotina de estudo com IA** que eu consiga repetir em outros temas | Biblioteca de prompts reutilizáveis (seção 5.3) |

### 1.3 Pergunta norteadora do caderno

> *"Quais sinais tornam uma mensagem ou link bancário suspeito, e quais desses sinais podem ser automatizados por software?"*

Todo o caderno foi construído para responder a essa pergunta — as fontes, os prompts e o miniguia final orbitam em torno dela.

---

## 📚 2. Curadoria de Fontes

Critérios de seleção: **fonte aberta**, **autoridade no assunto** (regulador, CERT nacional, entidade do setor), **atualidade** e **complementaridade** (regulação + técnica + estatística + orientação ao usuário).

| # | Fonte | Tipo | Por que entrou no caderno |
|---|---|---|---|
| 1 | [Cartilha de Segurança para Internet — CERT.br](https://cartilha.cert.br/) | Site / PDF | Base técnica e didática sobre golpes, phishing e códigos maliciosos, escrita pelo CERT nacional |
| 2 | [Fascículos da Cartilha CERT.br (Golpes / Senhas / Redes Sociais)](https://cartilha.cert.br/fasciculos/) | PDF | Material curto e objetivo, ideal para virar resumo e checklist |
| 3 | [Valores a Receber — Banco Central do Brasil](https://www.bcb.gov.br/meubc/valoresareceber) | Site oficial | Define como o serviço **legítimo** funciona; é o contraste que expõe o golpe |
| 4 | [Pix — Banco Central do Brasil](https://www.bcb.gov.br/estabilidadefinanceira/pix) | Site oficial / PDF | Mecanismos do Pix e recursos de segurança (limites, MED, chaves) explorados pelos fraudadores |
| 5 | [FEBRABAN — segurança e prevenção a fraudes](https://portal.febraban.org.br/) | Site / relatórios | Visão do setor bancário: volume de tentativas, tendências e boas práticas de comunicação com o cliente |

> ⚠️ **Nota de método:** todas as fontes são públicas e de acesso aberto. No NotebookLM elas foram adicionadas como **fonte de site** (URL) e, quando havia PDF oficial, também como **arquivo**, para garantir que a IA respondesse ancorada no documento e não em conhecimento genérico.

---

## 🧪 3. Como o caderno foi montado no NotebookLM

1. **Criação do notebook** com o nome *"Engenharia Social & Fraudes Bancárias BR"*.
2. **Upload/adição das 5 fontes** acima (sites + PDFs oficiais).
3. **Leitura do resumo automático** gerado pelo NotebookLM para checar se ele entendeu o escopo — e ajuste das fontes quando o resumo ficou genérico demais.
4. **Rodada de perguntas estratégicas** (seção 4), sempre conferindo as **citações** que o NotebookLM aponta em cada resposta.
5. **Uso dos formatos do Estúdio** para consolidar o material:
   - **Resumo / Documento informativo** → base da seção 5.1
   - **Perguntas frequentes (FAQ)** → base do glossário
   - **Mapa mental** → visão da taxonomia dos golpes
   - **Guia de estudos** → checklist de revisão
   - **Áudio (Visão Geral)** → revisão passiva no deslocamento
6. **Curadoria manual final**: nada entrou neste README sem eu conferir a citação da fonte. O NotebookLM organizou; a decisão do que é verdade foi minha.

---

## 🧠 4. Engenharia de Prompts e "Cicatrizes"

### 4.1 Evolução dos prompts

| Prompt (versão) | O que eu pedi | O que aconteceu | Correção aplicada |
|---|---|---|---|
| **v1 — amplo** | "Resuma o tema fraudes bancárias" | Resumo raso, tipo folheto: repetia "não clique em links" sem estrutura | Restringir o escopo e pedir formato explícito |
| **v2 — escopo + formato** | "Com base nas fontes, descreva as **etapas** de um golpe de phishing bancário, em tópicos, citando a fonte de cada etapa" | Resposta muito melhor e rastreável; virou o esqueleto da seção 5.1 | Manter o padrão *escopo + formato + citação* |
| **v3 — comparativo** | "Compare o funcionamento **legítimo** do serviço Valores a Receber com a forma como golpistas o exploram; monte uma tabela de 2 colunas" | Excelente — a tabela expôs exatamente os pontos de atrito que o usuário confunde | Adotar prompts comparativos para temas com "versão falsa" |
| **v4 — extração de IoCs** | "Liste sinais **observáveis** em uma mensagem/URL que indiquem fraude, separando o que é verificável por software do que depende do julgamento humano" | Ótimo para o AntiFraude, mas a IA misturou as duas categorias na 1ª tentativa | Pedir **duas listas separadas e numeradas** em vez de "separando" |
| **v5 — role prompting** | "Assuma o papel de analista de Threat Intelligence e explique quais dados eu deveria coletar de um domínio suspeito" | Boa didática, porém começou a extrapolar as fontes | Acrescentar a trava: *"use apenas as fontes; se não estiver nelas, responda 'não consta nas fontes'"* |
| **v6 — checagem crítica** | "Quais afirmações da sua resposta anterior **não** estão sustentadas pelas fontes?" | O modelo reconheceu 2 pontos sem lastro | Virou passo obrigatório da minha rotina: **sempre auditar a resposta** |
| **v7 — didático** | "Explique 'engenharia social' para um cliente idoso, em 5 frases, sem jargão" | Ficou realmente acessível | Guardado como prompt reutilizável de comunicação |

### 4.2 Cicatrizes (o que deu errado e o que aprendi)

- **Prompt vago = resposta genérica.** A qualidade da saída foi quase sempre proporcional à precisão do recorte que eu dei.
- **Fonte fraca contamina tudo.** Enquanto o notebook tinha material superficial, nenhum prompt salvava a resposta. Trocar/reforçar fontes rendeu mais que reescrever prompt.
- **Ancoragem não é automática.** Mesmo com grounding em fontes, ao pedir opinião técnica ("como eu implementaria...") o modelo escorrega para conhecimento geral. A trava *"se não estiver nas fontes, diga que não consta"* resolveu a maior parte.
- **Sempre abrir as citações.** Em uma resposta a citação apontava para um trecho que falava de outro tipo de golpe — parecia certo, mas o lastro estava errado.
- **Pedir formato desde o início** (tabela, N itens, colunas nomeadas) economiza várias rodadas de refinamento.
- **A IA não decide o que é relevante para o meu objetivo.** Ela acelera a organização; a curadoria e o recorte continuam sendo trabalho humano — e é aí que o estudo realmente acontece.

---

## 📖 5. Miniguia de Estudo (Entrega Final)

### 5.1 Resumos estruturados

#### A) Anatomia de um golpe de engenharia social bancária

1. **Coleta / gatilho** — o golpista parte de um fato público e crível (um serviço real, uma notícia, um vazamento de dados) para escolher a isca.
2. **Isca e canal** — a abordagem chega por SMS, WhatsApp, e-mail, anúncio patrocinado ou ligação, imitando a identidade visual e o tom de uma instituição.
3. **Pretexto + urgência** — cria-se uma janela curta ("consulte antes do prazo", "seu acesso será bloqueado") para desligar o pensamento analítico da vítima.
4. **Captura** — página falsa que pede dados sensíveis, aplicativo malicioso, pedido de código de verificação ou pagamento de uma "taxa" inexistente.
5. **Monetização e apagamento de rastros** — transferências rápidas em cadeia, contas de passagem e descarte do domínio usado, que costuma ter vida curta.

> **Insight central do caderno:** o elo explorado não é a criptografia nem o sistema de pagamentos — é a **confiança e a pressa do usuário**. Por isso a defesa precisa combinar tecnologia *e* educação.

#### B) Taxonomia dos golpes mais comuns no contexto brasileiro

| Categoria | Como se apresenta | Sinal de alerta principal |
|---|---|---|
| **Phishing / smishing** | Link que imita o site do banco ou de um órgão público | Domínio parecido, mas não oficial; encurtadores |
| **Falso "Valores a Receber"** | Promessa de dinheiro esquecido, com "taxa" ou login falso | O serviço oficial **não** cobra taxa nem pede senha por link |
| **Falso funcionário / central** | Ligação ou contato pedindo confirmação de dados ou "teste" de transferência | Banco não pede senha, token ou transferência "para teste" |
| **Golpe do Pix / chave falsa** | QR Code ou chave adulterada em cobranças | Nome do recebedor diferente do esperado na confirmação |
| **Aplicativo/atualização falsa** | APK ou "app de segurança" fora da loja oficial | Instalação fora das lojas oficiais, pedido de permissões amplas |
| **Sequestro de conta (SIM swap / código)** | Pedido do código de verificação recebido por SMS | Código de 6 dígitos **nunca** se compartilha |

#### C) Camadas de defesa

- **Usuário:** desconfiar de urgência, nunca acessar o banco por link recebido, digitar o endereço ou usar o app oficial, ativar 2FA, conferir o nome do recebedor antes de confirmar o Pix, manter limites baixos.
- **Instituição:** canais oficiais bem definidos, comunicação que nunca pede credencial, monitoramento de domínios que imitam a marca (*brand abuse*), derrubada de páginas falsas, autenticação forte e mecanismos de contestação.
- **Tecnologia (onde entra o AntiFraude):** análise de reputação e idade de domínio, checagem de similaridade/typosquatting com marcas, expansão de encurtadores, verificação de certificado, listas de ameaças (Threat Intelligence) e classificação por modelo de IA — devolvendo um **score de risco** em vez de um simples "sim/não".

### 5.2 Glossário

| Termo | Definição resumida |
|---|---|
| **Engenharia social** | Manipulação psicológica para obter dados, acessos ou dinheiro, explorando confiança, medo ou pressa |
| **Phishing** | Fraude que imita entidade confiável para capturar credenciais ou dados sensíveis |
| **Smishing / Vishing** | Phishing por SMS (*smishing*) ou por chamada de voz (*vishing*) |
| **Pretexting** | Construção de uma história/papel falso para justificar o pedido feito à vítima |
| **Typosquatting** | Registro de domínio quase idêntico ao legítimo, explorando erro de leitura ou digitação |
| **Brand abuse** | Uso indevido de marca e identidade visual de uma instituição para dar credibilidade à fraude |
| **IoC (Indicator of Compromise)** | Evidência técnica associada a atividade maliciosa (URL, domínio, hash, IP) |
| **Threat Intelligence** | Coleta, análise e uso de informação sobre ameaças para antecipar e bloquear ataques |
| **2FA / MFA** | Autenticação com dois ou mais fatores independentes (senha + dispositivo, por exemplo) |
| **SIM swap** | Clonagem/portabilidade fraudulenta do chip para interceptar SMS e códigos de verificação |
| **Malware bancário** | Código malicioso especializado em roubar credenciais ou manipular sessões bancárias |
| **Conta de passagem (laranja)** | Conta usada apenas para receber e repassar valores de origem fraudulenta |
| **Valores a Receber (SVR)** | Sistema oficial do Banco Central para consulta de valores esquecidos em instituições financeiras |
| **Pix** | Sistema brasileiro de pagamentos instantâneos, cujo imediatismo é explorado por golpistas |
| **Score de risco** | Nota calculada a partir de vários sinais, usada para decidir bloquear, alertar ou liberar |
| **Falso positivo / falso negativo** | Bloquear algo legítimo / deixar passar algo fraudulento — o equilíbrio central de um antifraude |
| **Grounding** | Ancoragem das respostas da IA em fontes fornecidas, reduzindo invenção de conteúdo |
| **Alucinação** | Resposta plausível, porém sem sustentação nas fontes |

### 5.3 Prompts reutilizáveis

Prontos para reaproveitar em qualquer caderno temático — basta trocar o assunto entre chaves.

**1. Mapa inicial do tema**
~~~text
Com base APENAS nas fontes deste notebook, monte um mapa do tema {TEMA} em 5 blocos:
definição, atores envolvidos, mecanismos, riscos e formas de mitigação.
Cite a fonte de cada bloco. Se algo não estiver nas fontes, escreva "não consta nas fontes".
~~~

**2. Passo a passo de um processo**
~~~text
Descreva, em etapas numeradas, como ocorre {PROCESSO} segundo as fontes.
Para cada etapa: o que acontece, quem age e qual sinal observável ela deixa.
~~~

**3. Legítimo x fraudulento (comparativo)**
~~~text
Monte uma tabela de 2 colunas comparando o funcionamento LEGÍTIMO de {SERVIÇO}
com a forma como golpistas o exploram. Ao final, liste os 3 pontos que mais confundem o usuário.
~~~

**4. Extração de sinais automatizáveis**
~~~text
Liste os sinais de fraude citados nas fontes em DUAS listas numeradas e separadas:
(A) verificáveis por software; (B) dependentes de julgamento humano.
Para cada item de (A), sugira qual dado precisaria ser coletado.
~~~

**5. Auditoria da própria resposta**
~~~text
Revise sua resposta anterior e aponte quais afirmações NÃO estão sustentadas pelas fontes.
Liste apenas essas afirmações e explique por que ficaram sem lastro.
~~~

**6. Glossário sob demanda**
~~~text
Extraia das fontes os 15 termos técnicos mais relevantes de {TEMA}.
Formato: tabela com Termo | Definição em uma frase | Fonte.
~~~

**7. Tradução para leigos**
~~~text
Explique {CONCEITO} em 5 frases curtas, sem jargão, para uma pessoa idosa que usa
o aplicativo do banco no celular. Termine com uma única recomendação prática.
~~~

**8. Revisão ativa (auto-teste)**
~~~text
Gere 10 perguntas de revisão sobre {TEMA} em ordem crescente de dificuldade,
com o gabarito comentado no final e a fonte de cada resposta.
~~~

**9. Ponte teoria → código**
~~~text
Com base nas fontes, liste as regras de verificação que um serviço de análise de links
deveria aplicar sobre uma URL suspeita. Para cada regra: objetivo, dado de entrada e
risco de falso positivo.
~~~

---

## ✅ 6. Checklist rápido: "essa mensagem é golpe?"

- [ ] Chegou sem eu ter solicitado?
- [ ] Cria urgência, prazo curto ou ameaça de bloqueio?
- [ ] Pede senha, token, código de 6 dígitos ou selfie?
- [ ] Promete dinheiro fácil ou cobra taxa para liberar valores?
- [ ] O domínio é realmente o oficial (sem letras trocadas, sem encurtador)?
- [ ] O nome do recebedor bate com quem eu espero pagar?
- [ ] Se eu ignorar essa mensagem e entrar pelo app oficial, a informação existe lá?

> Uma resposta "sim" nas quatro primeiras já é motivo suficiente para parar. **Golpe sobrevive de pressa.**

---

## 🚀 7. Próximos passos

- Transformar as regras da seção 5.3 (prompt 9) em **testes automatizados** no projeto AntiFraude.
- Montar um segundo caderno focado em **detecção com IA** (features, dataset, métricas de falso positivo).
- Publicar o áudio de visão geral gerado no Estúdio como material de conscientização.

---

## 👤 Autor

**Guilherme Cintra** — [@GuiC1ntra](https://github.com/GuiC1ntra)

Projeto relacionado: [AntiFraude](https://github.com/JhonatanVitorio/AntiFraude) — detecção de links suspeitos em golpes de "Valores a Receber" com Java, Spring Boot, IA e Threat Intelligence.

---

<sub>Desafio de projeto da <strong>DIO</strong> — <em>Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM</em> · Trilha Bradesco: Dados, Cibersegurança e GenAI.<br>Conteúdo organizado com apoio do NotebookLM e revisado manualmente fonte por fonte.</sub>
# miniguia-notebooklm-fraudes-bancarias
Caderno tematico e miniguia de estudos criado no NotebookLM sobre engenharia social e fraudes bancarias no Brasil - Desafio DIO (Bradesco: Dados, Ciberseguranca e GenAI)
