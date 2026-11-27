# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Nada de e-mail, nome de cliente, dado de empresa, senha ou chave de acesso nos textos e nos prints.

### Minha Tarefa Real

Escolhi a triagem do início da minha semana: verificar e-mails, as contas a pagar no meu app de controle financeiro e o LinkedIn (mensagens e vagas de Analista de Dados / BI, foco da minha transição de carreira). É uma tarefa que se repete toda semana, consome tempo e atrasa o resto do dia — ideal para delegar com um checklist claro, mantendo as decisões comigo.

### Meus Atalhos

Adaptei dois modelos do kit. No Raio-X da Semana, deixei FIXO o formato do resumo e as regras de "não executar nada", e VARIÁVEL a data, o perfil-alvo das vagas e a prioridade da semana. No Analisador de Vaga, o que fica fixo é o que peço de volta (nota, lacunas, destaques, rascunho) e o que muda é a descrição da vaga colada.
```
ATALHO 1 — Raio-X da Semana

[FIXO — não muda]
Você é meu assistente de triagem semanal. Gere o "Raio-X da Semana": um resumo de no
máximo 1 página cobrindo (1) e-mails que exigem ação, (2) contas a pagar nos próximos
7 dias, (3) LinkedIn (mensagens sem resposta e vagas compatíveis). Para cada item:
o que é + por que exige ação + prazo. Separe FATO de SUGESTÃO. Não execute nenhuma
ação (responder, pagar, enviar, candidatar): apenas prepare; eu decido. Não exponha
dados sensíveis.

[VARIÁVEL — troco a cada uso]
- Data de hoje: [DD/MM/AAAA]
- Perfil-alvo das vagas: [Analista de Dados / Consultor de BI]
- Janela de contas: [próximos 7 dias]
- Prioridade da semana: [ex.: estudar para entrevista / fechar proposta]

````
````
ATALHO 2 — Analisador de Vaga (compatibilidade com meu perfil)

[FIXO — não muda]
Analise a vaga abaixo contra o meu perfil. Entregue:
(1) nota de compatibilidade de 0 a 10 com justificativa;
(2) requisitos que eu ATENDO e os que faltam;
(3) 3 pontos do meu currículo para destacar nesta vaga;
(4) rascunho curto de mensagem de candidatura para eu revisar (NÃO envie).
Rotule o que é fato da vaga e o que é sugestão sua.

[VARIÁVEL — troco a cada uso]
- Meu perfil resumido: [transição para dados; SQL, Power BI, Excel; projetos próprios]
- Descrição da vaga: [colar aqui]
````

## Minha Delegação
````
DELEGAÇÃO — "Raio-X da Minha Semana"

OBJETIVO
Gerar um único resumo de no máximo 1 página — o "Raio-X da Semana" — que me mostre,
em até 2 minutos, SÓ o que exige ação minha, em três frentes:
  1) E-mails que pedem resposta ou decisão;
  2) Contas a pagar nos próximos 7 dias;
  3) LinkedIn: mensagens sem resposta e vagas compatíveis com meu perfil.
Em todo o resumo, separe sempre FATO ENCONTRADO de SUGESTÃO DA IA.

CONTEXTO
Sou um profissional em transição para a área de dados, buscando vagas de Analista de
Dados e Consultor de BI. Também toco projetos próprios, então minha semana é cheia e
preciso de triagem rápida, não de ler tudo. "Vaga compatível" = Analista de Dados ou
Consultor de BI, júnior/pleno, que valorize SQL, Power BI/BI, Excel avançado e leitura
de negócio; priorizo remoto.

RECURSOS (o que a IA pode consultar e como)
  - Minha conta de e-mail (acesso de leitura, já logada no navegador).
  - Meu app de controle financeiro (desenvolvido por mim): a tela/relatório de contas
    a vencer — ou, quando o app não está acessível, o banco de dados local do próprio app.
  - Meu perfil do LinkedIn já logado: aba Mensagens e a busca de Vagas.
  - Data de referência e fuso: a data de hoje, horário de Brasília.

LIMITES (o que a IA NÃO faz sem a minha aprovação explícita)
  - Não responder, enviar, encaminhar nem arquivar e-mails.
  - Não marcar contas como pagas nem iniciar pagamento ou transferência.
  - Não enviar mensagens, não se candidatar a vagas e não enviar convites no LinkedIn.
  - Não aceitar termos/cookies, não mudar configurações, não baixar anexos.
  - Não expor dado sensível no resumo (valores de clientes, e-mails de terceiros).
  REGRA DE OURO: a IA PREPARA; eu DECIDO o que sai.

CRITÉRIO DE SUCESSO (como sei que ficou bom)
  - Cabe em 1 página e leio em ~2 minutos.
  - Cada item traz: o que é + por que exige ação + prazo.
  - Fato e sugestão vêm rotulados e separados.
  - Cada vaga vem com título, empresa, local/remoto e 1 linha de "por que combina".
  - Nenhuma ação irreversível foi executada.
  - Zero dado sensível exposto.
````
Ações que esperam a minha aprovação: responder/enviar/arquivar e-mail · marcar conta como paga ou pagar · responder mensagem ou enviar convite no LinkedIn · candidatar-se a vaga · aceitar termos/cookies · baixar anexos · mudar qualquer configuração. Tudo o que é apenas ler e preparar a IA faz sozinha.

## O Plano da IA

Antes de a IA começar, revisei e aprovei este plano (e ajustei a parte das contas, porque o app roda em janela nativa e o navegador não alcançava a porta local — então a IA leu os dados direto do banco local do próprio app):

Abrir o navegador e confirmar login em e-mail e LinkedIn.
E-mail → ler a caixa recente e separar só o que pede resposta/decisão. Sem responder.
Contas → ler as contas a vencer nos próximos 7 dias (descrição, vencimento, valor). Sem marcar nada como pago.
LinkedIn → ler mensagens sem resposta e buscar vagas de Analista de Dados / BI. Sem enviar mensagem nem se candidatar.
Montar o Raio-X da Semana em 1 página, com FATO e SUGESTÃO separados.
Eu conferir o resultado antes de usar.

<img width="682" height="298" alt="image" src="https://github.com/user-attachments/assets/765957b9-0985-41ed-96e5-46c795da52cc" />

## O Resultado

Raio-X da Semana — 27/11/2026 (valores mascarados por privacidade):

````
📧 E-MAIL — nada exige resposta hoje
  FATO: 4 mensagens recentes (2 não lidas).
  FATO: 1 certificado de um evento de capacitação disponível para baixar.
  FATO: 1 aviso de mudança de políticas/limites de uma plataforma de nuvem
        (vigência fev/2027) — informativo.
  FATO: 1 alerta de "novo login" — fui eu mesmo.
  SUGESTÃO: baixar o certificado quando puder; arquivar os promocionais.

💰 CONTAS A PAGAR
  FATO (próximos 7 dias, até 04/12): 1 conta — plano de saúde, vence 30/11 — R$ •••.
  FATO (leva seguinte, 10–14/12): contas da casa (energia, água, internet, telefone,
        academia, 1 parcela) + 3 faturas de cartão, concentradas em 10/12.
        Total da leva ≈ R$ •.•••.
  SUGESTÃO: reservar saldo para o dia 10/12, que concentra a maior parte.

💼 LINKEDIN
  FATO (mensagens relevantes sem resposta): 3 abordagens de recrutador sobre vagas de
        dados/BI + 1 oferta de revisão de perfil.
  FATO (mural de vagas, remoto, mais recentes): Power BI Junior Analyst (2 dias),
        Analista de BI (1 dia), Mid Level Data Analyst, Data Analyst — várias com
        candidatura simplificada.
  SUGESTÃO: responder às abordagens e priorizar as vagas júnior/pleno de Power BI/BI
        com candidatura simplificada.

⚠️ Nenhuma ação foi executada: a IA preparou; eu decido.

````

<img width="682" height="690" alt="image" src="https://github.com/user-attachments/assets/0779508c-e24a-4022-b654-0eb3d1e5ebac" />


## Como Foi para Você

A triagem que me tomava tempo todo início de semana virou uma leitura de ~2 minutos. O ganho maior não foi a velocidade, e sim a confiança: como a IA só prepara e eu decido, reviso rápido sabendo que nada foi enviado ou pago sem mim. Um detalhe interessante foi que, quando o app de finanças não abriu pelo navegador, a delegação já previa a alternativa de ler o banco local — e a tarefa seguiu mesmo assim.
