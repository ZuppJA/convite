# Convites digitais animados — estudo inicial

Projeto separado da ZAYRON e da Fios & Artes.
Referência enviada por Joceyr em 2026-12-19: reel da @convitepremium com convite de 15 anos tema Enrolados, abertura cantando, confirmação de presença, dress code, localização (Maps/Waze) e presentear via Pix.
Plano de Joceyr: estudar como funciona primeiro, depois fazer um convite específico.

## A ideia em linguagem simples

Não é uma imagem, um PDF nem só um vídeo. É um **mini-site do evento**, enviado por um link (geralmente pelo WhatsApp).
O convidado toca no link, vê uma abertura animada com música, rola a tela e usa botões para confirmar presença, ver o traje, abrir a rota e copiar a chave Pix. Nada para instalar.

## As 4 peças por trás

1. **A página (o que o convidado vê)**
   - Design no tema da festa, pensado primeiro para celular.
   - Animações de abertura e ao rolar, fotos, contagem regressiva.
   - Música: o navegador só deixa tocar som depois de um toque do usuário — por isso quase todo convite tem uma tela inicial de "toque para abrir". Esse toque libera a música.

2. **Os dados do evento**
   - Nome do homenageado, data, horário, local, traje, mensagem, fotos.
   - Num modelo reaproveitável, trocar o convite é trocar esses dados e as imagens, sem refazer a página.

3. **As ações (botões que levam para fora)**
   - Localização: link que abre Google Maps ou Waze já com o destino.
   - Presentear: chave Pix com botão "copiar" (o pagamento acontece no banco do convidado, não no convite).
   - Confirmar pelo WhatsApp: botão que abre uma conversa já com a mensagem pronta.

4. **O painel (só se quiser guardar as respostas)**
   - Se a confirmação de presença fica dentro do convite (nome, celular, acompanhantes), precisa de um banco de dados para guardar e um painel para o organizador ver quem confirmou.
   - Sem painel, a confirmação pode ir direto para o WhatsApp do organizador — mais simples e sem custo.

## O truque do "cante para abrir"

No vídeo não dá para confirmar se o convite reconhece a letra certa. Tecnicamente existem 3 níveis:

- **Simples (ilusão):** a pessoa toca, a letra aparece e a animação avança sozinha no tempo da música. Não usa microfone.
- **Médio (recomendado):** pede o microfone e detecta som/volume por alguns segundos. Qualquer canto (ou barulho) destrava. Não julga afinação nem letra.
- **Avançado:** reconhecimento de voz procurando palavras-chave da letra. Mais frágil: falha com barulho, sotaque e em alguns navegadores.

Em qualquer nível, precisa de uma saída discreta do tipo "não posso cantar agora", senão quem está no trabalho/ônibus não abre o convite. Pedir microfone também assusta parte dos convidados.

## Referência de mercado (checada em 2026-12-19)

- Convite Premium (a referência do vídeo): modelos a partir de R$ 247; personalizado sob orçamento. Formatos do essencial ao imersivo, com animação, música, confirmação, dress code, galeria e lista de presentes.
- Plataformas de modelo pronto existem de graça ou por poucos reais por convite, com confirmação e painel.
- Conclusão: o valor não está só na tecnologia (que é uma página web), e sim no design, na animação e na experiência personalizada.

## Cuidados

- **Direitos autorais:** personagens de filme, arte oficial e música comercial são risco se um dia for vender. Para uso próprio o risco é menor, mas o caminho seguro é arte inspirada/original e música licenciada ou livre.
- **Privacidade:** nome, foto, local e chave Pix ficam num link que qualquer um pode repassar. Evitar endereço residencial detalhado e dados sensíveis.
- **Celular fraco/internet lenta:** imagens e vídeo de abertura precisam ser leves, senão o convite trava justamente na primeira tela.

## Caminho proposto

1. Estudo (este documento).
2. Protótipo fictício para Joceyr testar no celular: abertura animada, música, seções e botões, sem dados reais.
3. Convite específico com os dados reais: tipo de evento, homenageado, tema/cores, data, horário, local, foto, música e quais seções entram (confirmar presença, dress code, localização, Pix, galeria, contagem regressiva).
4. Publicação em link próprio, separado dos projetos da loja, e teste no celular antes de enviar aos convidados.
