# Publicação Defensiva — Lote 1 — Victor OS

## Governança de Agentes de IA, Acervo de Problemas por Mecanismo e Padrão de Gravação em Dois Formatos

**Autor:** Victor Henrique Pereira (VIPKING)
**Afiliação:** Victor OS
**Data:** 28 de dezembro de 2026
**Versão:** 1.0
**Licença do texto:** Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)

---

## Resumo

Este documento é uma publicação defensiva: ele coloca em domínio público, com
data certa e verificável, três peças de método desenvolvidas e praticadas no
âmbito do Victor OS, um sistema pessoal de trabalho com múltiplos agentes de
inteligência artificial. A publicação defensiva é uma estratégia conhecida de
propriedade intelectual: ao descrever publicamente um método, o autor cria
anterioridade (*prior art*) que impede terceiros de patenteá-lo contra ele e
preserva a própria liberdade de operar [4][5][6]. As três peças são:
**(1)** um **Protocolo de Governança para Agentes de IA**, que disciplina como
software e agentes de terceiros entram num sistema (uma fila de instalação em
cinco estações) e como classes de trabalho ganham autonomia (um portão de
qualidade em cinco estágios, com portões eternos que nunca se delegam);
**(2)** a **Doutrina do Predador Onívoro**, que define um acervo de problemas
fichados pelo *mecanismo* — e não pela área de origem — como matéria-prima de
um gerador de soluções capaz de importar soluções entre áreas; e
**(3)** a **Regra dos Dois Formatos**, um padrão de engenharia de dados segundo
o qual todo pipeline que acumula dados nasce gravando simultaneamente em
SQLite (consulta) e em JSON Lines (intercâmbio e treino). O documento fecha
com uma seção comercial honesta: o que esta publicação protege, o que ela
deliberadamente não divulga e quais frentes ela lastreia — sem prometer
nenhum produto que ainda não exista.

**Palavras-chave:** governança de agentes de IA; sistemas multiagente;
publicação defensiva; anterioridade; acervo de problemas; engenharia de dados.

---

## 1 · Introdução e nota de anterioridade

Sistemas de agentes de IA deixaram de ser demonstrações: eles clicam,
instalam, executam e escrevem em nome de quem os opera. A literatura de
engenharia recente distingue *workflows* (caminhos de código predefinidos) de
agentes (o modelo dirige o próprio processo) e recomenda começar simples e só
escalar a autonomia quando ela se paga [3]. A governança de risco de IA, por
sua vez, ganhou um marco voluntário de referência no *AI Risk Management
Framework* do NIST, organizado nas funções *govern, map, measure, manage*
[1]. O que falta entre os dois — e o que a prática diária de um sistema real
cobra — é o nível operacional: quem decide, com que evidência, o que um
agente pode fazer sozinho amanhã que não podia fazer ontem. É nesse nível que
trabalham as três peças deste lote.

A forma desta publicação também é parte do método. Desde os anos 1960,
periódicos especializados como o *Research Disclosure* (Kenneth Mason
Publications, ISSN 0374-4353) servem exatamente para divulgações rápidas com
data não ambígua, e seu arquivo integra a documentação mínima que os
escritórios de patentes consultam nas buscas de anterioridade sob o PCT [5].
Nos Estados Unidos, uma descrição feita em publicação impressa ou de outro
modo tornada disponível ao público antes da data de depósito efetivo é
anterioridade nos termos do 35 U.S.C. seção 102(a)(1), na redação do
*Leahy-Smith America Invents Act*, vigente desde 16 de março de 2013 [6].
Publicar, portanto, não é vaidade: é cercar território com data.

**Nota de anterioridade e de método.** Nenhuma busca externa de anterioridade
(Google Patents, Espacenet, USPTO) foi rodada sobre estas três peças antes
desta publicação; uma busca sistemática está agendada no pipeline de
propriedade intelectual do autor para 4 de janeiro de 2027. Isso não
compromete o objetivo deste lote: publicação defensiva não exige novidade
absoluta — ela **cria** anterioridade datada a partir de hoje. Os textos das
seções 2 e 3 foram aprovados pelo autor em dezembro de 2026 e são reproduzidos
com adaptações editoriais de formato e com a supressão de codinomes internos,
sem alteração de conteúdo normativo. Críticas técnicas dos revisores do
sistema serão incorporadas numa versão 1.1, com registro público das mudanças.

---

## 2 · Peça 1 — Protocolo de Governança para Agentes de IA

### 2.0 · A ideia em uma frase

**Capacidade se ganha por evidência; consequência nunca se delega por
atacado.**

Um agente pode fazer cada vez mais sozinho — desde que cada classe de
trabalho prove, com recibo, que merece. E há coisas que não entram em
promoção nenhuma: dinheiro, publicação, mensagem em nome do dono, crédito e
apagar.

### 2.1 · Categorias de verdade (valem em todo o protocolo)

Toda afirmação carrega um de seis rótulos: **Fato · Citação · Interpretação ·
Inferência · Hipótese · Recomendação**. Hipótese nunca se veste de fato;
alegação de terceiro (anúncio, vendedor, outro agente) entra como alegação
até a fonte primária ser lida. Quem reporta separa: o que verificou, o que
ouviu, o que acha.

### 2.2 · A Fila — como qualquer coisa entra no sistema

Nada executa direto da prateleira. Toda sugestão (curso, repositório,
habilidade, ferramenta) atravessa cinco estações:

1. **Sugestão registrada** — nome, fonte, data, caso de uso declarado e o que
   será conferido na auditoria. Registrar não é aprovar: é colocar na fila.
2. **Clone em quarentena** — o código mora congelado numa área de auditoria,
   separado do sistema vivo. Nada roda nesta estação.
3. **Auditoria estática** — leitura do código e das dependências: o que
   executa além do anunciado, rede e telemetria, instaladores, licenças dos
   pesos e dos ativos, superfície de injeção de prompt (habilidades e
   conectores recebem escrutínio máximo: são instruções que outro escreveu
   rodando dentro do agente).
4. **Parecer** — um de quatro vereditos, arquivado com commit e versão
   fixados: **adotar**, **adotar com condições** (condições nomeadas),
   **referência de estudo** (lê-se; não se instala nem executa) ou
   **recusar**.
5. **Instalação** — só do commit auditado, pelas mãos do sistema, nunca pelo
   instalador de terceiro (delegar a instalação às instruções do próprio
   pacote é proibido).

**Classe "referência de estudo":** ferramentas cuja compreensão vale e cuja
execução não (por exemplo, ferramentas de busca de pessoas e agentes de
ataque autônomo). O clone fica congelado; a referência viva é o repositório
oficial. Estudar o outro lado da mesa é legítimo; montar o outro lado da
mesa, não.

**Evidência viva da Fila (até 20/12/2026):** mais de 30 itens fichados;
pareceres arquivados (dois "adotar com condições", dois "referência de
estudo", entre outros); um subconjunto curado de 158 habilidades de uma
coleção pública aprovado item a item; zero instalações fora do protocolo.

### 2.3 · O Portão — como trabalho ganha autonomia

O portão humano trava por **classe de trabalho**, não por item. Uma classe
ganha **aprovação permanente** quando cumpre cinco estágios verificáveis:

1. **Planejado** — plano escrito: objetivo em uma linha, escopo e exclusões
   nomeados, destino onde o resultado mora. Plano só falado não conta.
2. **Construído** — o artefato existe no lugar certo, com nome e versão — não
   em pasta temporária, não "na conversa".
3. **Rodado** — executou ao menos uma vez em condições reais, com saída real
   arquivada.
4. **Testado** — checagem adversarial definida antes: contagens conferidas,
   casos-limite exercitados. Falha = volta ao estágio 2, com a falha
   registrada.
5. **Validado** — evidência completa (seção 2.4) e recibo arquivado. Só o
   validado destrava autonomia.

### 2.4 · O que "validado" exige (os quatro elementos)

1. **Fonte primária lida** no turno da validação — resumo anterior, recibo ou
   memória são alegações a reconciliar, não a fonte.
2. **Contagens reconciliadas** — enumeração por identificador estável contra
   a fonte; divergência corrige o total no mesmo turno, nomeando a causa.
   Nunca declarar fechado, completo ou zero pendente sem essa reconciliação.
3. **Recibo arquivado** — registro durável do que foi feito e verificado,
   incluindo nota de governança quando houve alerta, exceção ou correção.
4. **Rótulos íntegros** (seção 2.1) em cada afirmação do recibo.

Sem os quatro, o estado honesto é "não verificado ainda" — e é assim que se
reporta.

### 2.5 · Aprovação permanente — ganho, escopo e perda

- Classe validada executa **sem nova aprovação**, dentro do escopo e das
  exclusões do plano aprovado. Mudar destino, público, formato ou risco =
  item novo, volta ao portão.
- Cada execução sob status permanente gera recibo do mesmo jeito — a
  diferença é que o recibo **informa**, não **pede**.
- **Ganho:** três execuções consecutivas da classe com os cinco estágios e a
  evidência da seção 2.4, sem correção posterior do dono do sistema.
- **Perda:** uma execução que a checagem deveria ter pego e não pegou; uma
  contagem declarada fechada sem reconciliação que se mostra errada; mudança
  de escopo sem voltar ao portão; ou revogação do dono, que vale de uma
  palavra. Perda = volta ao item a item até revalidar pelo mesmo critério.
  Perda e causa ficam registradas — o histórico da concessão não se apaga.

### 2.6 · Os portões eternos — o que NUNCA entra na aprovação permanente

Padrão de qualidade nenhum absorve estes. Item a item, para sempre:

- **Compras e pagamentos** — qualquer saída de dinheiro, assinatura ou
  cobrança.
- **Publicação externa** — postar, vender ou expor fora dos espaços do
  próprio sistema. (A fronteira entre espaço interno e publicação externa é
  definida pelo dono. Esta publicação é ela mesma um ato expresso do dono.)
- **Mensagens em nome do dono** — rascunho se prepara; envio é ato dele.
- **Crédito e contas** — abrir, fechar, trocar método de pagamento,
  recuperar.
- **Apagar** — exclusão destrutiva de arquivos, registros ou repositórios.
- **Lote sinalizado pela plataforma** — lote que dispara alerta de segurança
  é nomeado arquivo a arquivo, auditado e decidido pelo dono, lote a lote.
  Aprovação geral ou permanente **não** se transfere a lote recém-sinalizado.
  Exceção nomeada e única: retransmissões de um modelo parceiro (documentos
  de pedido do dono disparam o alerta sistematicamente) executam sob o
  alerta, com nota de governança em cada recibo — e só dentro do padrão;
  lote fora do padrão volta ao portão.

### 2.7 · A camada nova — agentes que agem (dezembro/2026)

Ferramenta que só lê é uma coisa; agente que clica, instala e executa é
outra. A teoria clássica de sistemas multiagente sempre tratou os componentes
como autônomos, capazes de controlar o próprio comportamento em busca dos
próprios objetivos [2] — é exatamente essa autonomia que exige jaula.
Regras desta camada, aprendidas com os casos do mês:

1. **Jaula antes de capacidade.** Agente de uso de computador roda em
   máquina ou sandbox isolada e descartável, nunca na máquina principal com
   a vida aberta. Se ele errar, erra num lugar que se apaga.
2. **Credencial fora do alcance.** Chaves e segredos nunca entram no
   ambiente do agente; um componente fora da jaula os detém e os injeta por
   operação.
3. **Tudo gravado.** Ação de agente sem registro não aconteceu — e o
   registro é o que permite auditar, reverter e aprender.
4. **Habilidade é código de terceiro com poder de instrução.** Antes de
   instalar: leitura integral. O risco nomeado da classe é injeção de
   prompt — a habilidade fala com o agente por dentro.
5. **Portão de consequência é diferente de andaime de capacidade.** Auditar
   o harness (rituais, revisores redundantes, processos fixos) é higiene
   bem-vinda. Mas remover andaime de *capacidade* nunca remove portão de
   *consequência*: dinheiro, publicação e apagar continuam na seção 2.6
   mesmo num harness "desobstruído".
6. **Clone aberto de ferramenta fechada não pula a fila.** Que um projeto
   seja aberto, gratuito e popular (estrelas se compram e se inflam) não é
   parecer. Entra pela estação 1 como qualquer sugestão.

### 2.8 · Apêndice — de onde cada regra nasceu (recibos, não teoria)

- **Guia de preços (dez/2026):** figura sem fonte citável e valor de
  referência desatualizado num PDF "pronto" deram origem às seções 2.4.1 e
  2.4.2 e à checagem de fonte vigente. Erro factual em material validado =
  perda de status (seção 2.5).
- **Ferramenta de busca de pessoas (30/11/2026):** checagem de risco travou a
  execução e deu origem à classe "referência de estudo" (seção 2.2).
- **Orquestrador com telemetria (04/12/2026):** telemetria por padrão,
  agentes sem sandbox e instalador sem fixação de versão deram origem ao
  parecer de referência e às condições que viraram as seções 2.7.1 e 2.2,
  estação 5.
- **Lote de habilidades de animação (06/12/2026):** habilidades de terceiro
  via instalador automático deram origem à seção 2.2, estação 3 (escrutínio
  máximo) e à seção 2.7.4.
- **Auditoria de prompts (16/12/2026):** distinguir andaime de capacidade de
  portão de consequência deu origem à seção 2.7.5.
- **Três arquiteturas do mesmo agente (20/12/2026):** a mesma capacidade em
  três arquiteturas de risco deu origem às seções 2.7.1 a 2.7.3 e 2.7.6.
- **Pagamento dito versus agendado (dez/2026):** um "paguei" dito contra um
  boleto agendado descoberto no e-mail deu origem à aplicação das seções
  2.4.1 e 2.4.2 a dinheiro: confirmação de saldo e de débito postado antes
  de fechar a contagem.

---

## 3 · Peça 2 — Doutrina do Predador Onívoro: o acervo de problemas e o gerador de soluções

*Posta pelo autor em 27/12/2026, nas palavras dele:*

> "Quero o acervo completo dos problemas, variados e muitas áreas — assim
> montamos um gerador de soluções, e não apenas uma solução simples e
> solitária. Todo o mundo foi feito na mentalidade de ser bom só em uma área,
> mas nós somos generalistas e predadores onívoros."

### 3.1 · O princípio

1. **Problema é a matéria-prima; solução é derivada.** Uma solução sozinha
   serve uma vez. Um problema bem fichado serve para sempre — porque o mesmo
   mecanismo aparece em outras áreas com outra roupa.
2. **Especialista resolve o problema da área dele. Generalista reconhece o
   mecanismo em qualquer área.** O mundo treina gente boa numa área só; a
   casa caça em todas — onívoro: cada área nova é comida para o mesmo
   estômago.
3. **O acervo vem antes do gerador.** Sem arquivo de problemas variados, o
   "gerador de soluções" é só chute. Com o acervo, gerar solução é cruzar
   mecanismos já vistos.

### 3.2 · A ficha de problema (formato do acervo)

Cada problema entra com: **área** · **mecanismo** (a física e a lógica por
trás, sem a roupa da área) · **contexto** · **consequência** · **soluções
conhecidas** (com a área de onde vieram) · **padrões transferíveis** (o que
desta ficha serve em outra área).

O campo que muda tudo é o **mecanismo**: "fluxo que corre e sólido que fica"
é inclinação de esgoto — e também é fila de conferência, é funil de vendas, é
rio de cartas. Quem ficha o mecanismo, caça em qualquer território.

### 3.3 · O gerador de soluções (modelo)

1. **Ingestão contínua** — problemas entram de toda área (obra, conteúdo,
   finanças, comércio, sistemas, vida), no formato da ficha.
2. **Extração do mecanismo** — cada problema é despido da roupa da área e
   indexado pelo mecanismo.
3. **Cruzamento** — diante de um problema novo, o gerador busca o mesmo
   mecanismo em OUTRAS áreas e importa as soluções de lá como candidatas.
4. **Conferência** — solução gerada é proposta, não fato: passa pela régua da
   casa (outra mão confere; número só com fonte) antes de virar prática — a
   mesma disciplina de evidência da Peça 1.

### 3.4 · O que já é acervo de problemas na casa (a doutrina unifica)

- **Compilações de problemas de ofício**: centenas de problemas de construção
  fichados em linhas temáticas — a semente do acervo.
- **Problemas que os mestres não resolveram**: uma coleção de problemas
  abertos deixados por grandes nomes de várias áreas — acervo de problemas
  por definição.
- **Bancadas e ambientes de teste**: problemas virando experimento.
- **Os fósseis das conversas**: as ideias mais ousadas são problemas em
  estado bruto — os motores internos de ideação se alimentam deles.
- **Os erros de enquadramento do próprio autor na obra**: os primeiros
  problemas fichados da casa vieram do trabalho real dele.

### 3.5 · Regra prática que sai da doutrina

Toda frente nova da casa nasce com duas perguntas: **qual é o acervo de
problemas desta área, e qual mecanismo ele compartilha com os acervos que já
temos?** Quem responde as duas, nunca começa do zero — começa caçando.

---

## 4 · Peça 3 — Regra dos Dois Formatos (nota-padrão de gravação)

*Regra adotada em 27/12/2026 e aplicada desde então a todos os pipelines da
casa.*

**A regra.** Todo pipeline que acumula dados nasce gravando **ao mesmo
tempo** em dois formatos:

1. **SQLite** — o formato de consulta: banco relacional em arquivo único,
   consultável por SQL, que serve a painéis, gráficos e perguntas rápidas
   sobre o acervo acumulado [8].
2. **JSON Lines (JSONL)** — o formato de intercâmbio e treino: texto UTF-8,
   um valor JSON completo por linha, gravável por acréscimo (*append*) sem
   reescrever o arquivo, legível registro a registro por qualquer ferramenta
   [7]. Cada linha segue um esquema de ficha único e versionado, definido
   pela casa para o domínio do pipeline.

**Corolários.**

- **Pipeline que nasce num formato só nasce errado.** A conversão posterior é
  onde os dados se perdem e onde as contagens divergem.
- **Mexeu na semente, reconstrói os dois.** Correções e reprocessamentos
  regeneram SQLite e JSONL a partir da mesma fonte, no mesmo ato — nunca se
  edita um formato só, porque os dois formatos são duas vistas do mesmo
  fato, e vista divergente é defeito, não opinião.
- **Conferência é contagem cruzada.** A reconciliação entre os dois formatos
  (mesma contagem, mesmos identificadores) é a checagem mais barata de que o
  pipeline gravou o que devia — e conversa diretamente com a seção 2.4.2 da
  Peça 1.

**Por que dois formatos e não um.** Porque os dois usos são irreconciliáveis
num formato só: consultar exige índice e estrutura; treinar e transportar
exigem texto plano, incremental e independente de fornecedor. A regra custa
uma gravação a mais por registro e devolve um acervo que pode ser perguntado
hoje e reaproveitado amanhã, por qualquer ferramenta, sem conversão.

---

## 5 · O que esta publicação protege (seção comercial)

**O que ela protege.** Esta publicação estabelece, com data pública e
verificável, a anterioridade do autor sobre: (i) o método de governança de
agentes descrito na Peça 1 — fila de instalação auditada, portão de qualidade
por classe de trabalho e portões eternos; (ii) o método de acervo de
problemas por mecanismo e o formato de ficha da Peça 2; e (iii) o padrão de
gravação em dois formatos da Peça 3. Na prática, isso preserva a liberdade do
autor de usar, ensinar e um dia comercializar esses métodos sem que um
terceiro os patenteie contra ele [4][6].

**O que ela não faz.** Publicação defensiva **não** concede direito exclusivo
a ninguém — nem ao autor. Ela impede a exclusividade dos outros; não cria a
do autor. Quem quiser exclusividade sobre uma invenção específica precisa
percorrer a via de patente, que é outra trilha, com busca de anterioridade e
depósito próprios.

**O que ela deliberadamente não divulga.** Ficam fora deste documento, por
decisão expressa do autor: os núcleos operacionais dos sistemas que aplicam
estes métodos (esquemas internos de ficha de dados, parâmetros e pesos de
conferência, processos internos de pontuação), todos os conjuntos de dados
acumulados, preços, números financeiros e qualquer dado pessoal além do nome
público do autor. Itens de maior valor inventivo identificados na mesma
auditoria que originou este lote foram **reservados** para a trilha de
patente (ficha de invenção e busca de anterioridade, a partir de 4 de
janeiro de 2027) e não são descritos aqui nem de passagem.

**Frentes que esta publicação lastreia.** Sem prometer produto algum que
ainda não exista, o registro público destes métodos sustenta três frentes de
trabalho do Victor OS: (a) método e eventual consultoria em governança de
agentes de IA para operações pequenas que adotam agentes sem disciplina de
evidência; (b) ferramental de acervo de problemas e geração de soluções por
cruzamento de mecanismos; e (c) padrões de dados para sistemas pessoais de
IA. Produtos, preços e datas dessas frentes, quando existirem, serão
anunciados separadamente — este documento é lastro, não vitrine.

---

## 6 · Referências

[1] NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). *Artificial
Intelligence Risk Management Framework (AI RMF 1.0)*. NIST.AI.100-1, 26 de
janeiro de 2023. DOI: 10.6028/NIST.AI.100-1.

[2] WOOLDRIDGE, Michael. *An Introduction to MultiAgent Systems*. 2. ed.
Chichester: John Wiley & Sons, 2009. ISBN 978-0470519462.

[3] SCHLUNTZ, Erik; ZHANG, Barry. *Building Effective Agents*. Anthropic
Engineering, 19 de dezembro de 2024.

[4] ADAMS, Stephen; HENSON-APOLLONIO, Victoria. *Defensive Publishing: A
Strategy for Maintaining Intellectual Property as Public Goods*. ISNAR
Briefing Paper 53. Haia: International Service for National Agricultural
Research, 2002.

[5] *Research Disclosure*. Westbourne, Reino Unido: Kenneth Mason
Publications, desde 1960. ISSN 0374-4353. (Periódico de divulgação defensiva
incluído na documentação mínima do PCT consultada pelos escritórios de
patentes.)

[6] ESTADOS UNIDOS. *35 U.S.C. seção 102 — Conditions for patentability;
novelty*, na redação do Leahy-Smith America Invents Act, vigente desde 16 de
março de 2013.

[7] *JSON Lines*. Especificação comunitária do formato: texto UTF-8, um valor
JSON válido por linha. jsonlines.org.

[8] *SQLite Documentation*. sqlite.org.

---

## Nota final de anterioridade

Publicado em 28 de dezembro de 2026, por ordem expressa do autor, como
publicação defensiva. O carimbo de data desta publicação é o registro
público do repositório que a hospeda (commit e, quando emitida, a release
v1.0), complementado pelo depósito do rascunho no correio interno do sistema
na mesma data. A busca sistemática de anterioridade externa está agendada
para 4 de janeiro de 2027; achados relevantes serão registrados em versão
1.1, junto com as críticas dos revisores. Nada neste documento constitui
aconselhamento jurídico.

---

© 2026 Victor Henrique Pereira (VIPKING). Este texto é licenciado sob a
Creative Commons Atribuição 4.0 Internacional (CC BY 4.0): você pode
compartilhar e adaptar, inclusive para fins comerciais, desde que dê o
crédito apropriado ao autor e indique se fez alterações.
