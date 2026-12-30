# Projetos desenvolvidos para a Impacto Relâmpago

[Voltar ao perfil](README.md) · [English](cases.md)

<a name="atlas"></a>

## Atlas Gestão Ótica

![Óculos, ordem de serviço e calendário, referências ao acompanhamento do pedido.](assets/atlas-otica.png)

**Meus óculos já estão prontos?** · *Pausado*

Uma pessoa encomenda os óculos e, alguns dias depois, pergunta à ótica se já pode buscá-los. Se ainda estão no laboratório, ela precisa perguntar de novo mais tarde. A equipe já registra o andamento do pedido na ordem de serviço. Como dar ao cliente acesso a essa informação?

**O pedido tem um link próprio.** Na ordem de serviço, o atendente copia o link e o envia ao cliente. A pessoa abre o portal quando quiser e consulta a etapa registrada pela ótica. Pode ver, por exemplo, que os óculos estão no laboratório ou em montagem. Quando a ótica indica que estão prontos para retirada, o cliente sabe que já pode ir à loja. Ele usa o mesmo link a cada consulta.

Desenvolvi e mantive o Atlas. Também observei outra tarefa repetida no balcão. O atendente preenchia a ordem à mão e depois digitava os mesmos dados no computador. Com uma foto da receita, o Atlas preenche campos da ordem para o atendente conferir.

A ótica também conta com um módulo fiscal para gerenciar notas fiscais.

---

<a name="oraculo-crm"></a>

## Oráculo CRM

![Uma mensagem, uma ligação e um horário no calendário.](assets/oraculo-voz.png)

**Da primeira mensagem ao horário marcado** · *Em produção*

A agência gerava contatos para óticas. Algumas pessoas escreviam pelo WhatsApp e ficavam esperando uma resposta. A conversa podia acabar antes que alguém consultasse a agenda.

**“Tem horário amanhã à tarde?”** Para responder, a IA precisa saber quais horários estão livres. O Oráculo consulta a agenda do CRM e pode registrar a reserva quando a pessoa escolhe um horário. Assim, o atendimento pode continuar mesmo quando ninguém está acompanhando o celular. Depois, a equipe acompanha o contato no funil e registra se a pessoa compareceu.

**Ao telefone, o ritmo muda.** Quem lê uma mensagem pode voltar à primeira pergunta. Quem ouve várias perguntas em sequência precisa guardar todas antes de começar a responder. Por isso, a conversa por voz usa frases curtas, uma pergunta por vez e pausas para a pessoa concluir a resposta.

Trabalhei nas automações em n8n e nas integrações. Nas ligações, ajustei o ritmo e a entonação da voz da IA para que a pessoa pudesse acompanhar a pergunta e ter espaço para falar.

---

<a name="apolo-ops"></a>

## Apolo Ops

![Uma planilha ligada a uma pasta de cliente e a uma campanha.](assets/apolo-agencia.png)

**A planilha que deu origem ao Apolo** · *Uso interno*

Quando cheguei a uma agência de marketing, a equipe usava uma planilha para cadastrar empresas e registrar anotações dos clientes. Quem ia atender uma conta precisava recuperar o que já tinha sido discutido com aquele cliente.

Criei a primeira versão do Apolo Ops para automatizar essa rotina e organizar as informações por empresa. Hoje, a plataforma interna reúne os cadastros, o financeiro e a criação e gestão de campanhas no Meta Ads.

**Uma campanha está gerando poucas conversas. E agora?** A equipe pode consultar o objetivo combinado em reunião, comparar gastos e conversas por anúncio e abrir a prévia de cada peça. Assim, consegue avaliar se a mensagem deixa claro o que está sendo oferecido antes de decidir se vale a pena mudar o orçamento.

---

<a name="galact-studio"></a>

## Galact Studio

![Quadro selecionado e faixa de áudio na linha do tempo do editor de vídeo.](assets/galact-video.png)

**Editar um vídeo por conversa** · *Em desenvolvimento*

Quem assiste à primeira versão de um vídeo pode saber que a abertura está longa e que falta um título. Para fazer a mudança, ainda precisa localizar o ponto do corte e posicionar o texto na linha do tempo.

**“Encurte a abertura e insira um título.”** No Galact Studio, quem edita pode fazer esse pedido a um assistente de IA conectado ao editor. Em testes, foi possível conferir a mudança na prévia e na linha do tempo. Se o título aparece cedo demais, por exemplo, a pessoa pode pedir outro ajuste pelo chat e rever o resultado antes de exportar.

Em outro fluxo testado, a transcrição ajudou a localizar trechos da gravação e sugerir cortes verticais. Quem edita escolhe o que usar depois de conferir o trecho, o enquadramento e as legendas.

O Galact Studio está em desenvolvimento. Minha participação se limita à manutenção e a melhorias pontuais.

## Contato

[dev.gabrieldealmeida@gmail.com](mailto:dev.gabrieldealmeida@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gabriel-de-almeida-castro-b5078b459/) · [GitHub](https://github.com/xArycBR)