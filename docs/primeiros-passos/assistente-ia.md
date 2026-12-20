# :robot: Assistente (IA)

O **Assistente** é uma inteligência artificial do Ragnalothus para conversar sobre o jogo. Pergunte do jeito que você falaria com um amigo veterano: ele busca a resposta nas informações do próprio servidor.

## Como usar

**No jogo, por mensagem privada:** mande uma mensagem privada (a mesma de falar com um jogador) para **Assistente**. A resposta chega como mensagem privada do Assistente, como se ele fosse um jogador. Cada login vira uma conversa salva: depois ela aparece no `@ia` com o nome "PM - ...".

**No jogo, conversas salvas:** digite só `@ia`. Abre a janela do Assistente com as **suas conversas salvas**:

- **Nova conversa:** começa um assunto do zero.
- **Uma conversa antiga** (com a data e o começo da primeira pergunta): mostra onde vocês pararam e continua de lá, mesmo depois de relogar.
- **Apagar uma conversa:** some com ela da lista.

Dentro da conversa, escreva a pergunta, espere o "Pensando..." e a resposta aparece na própria janela. Depois escolha **Perguntar de novo**, **Voltar às conversas** ou **Sair**. A lista mostra as 8 conversas mais recentes da conta.

**No jogo, pelo chat:** digite `@ia` e a pergunta. A resposta chega no chat em alguns segundos, em azul.

```
@ia sou cavaleiro nível 50, onde farmo zeny?
@ia e algum mapa com monstro de fogo?
@ia onde cai a Carta Poring?
```

**No patcher:** clique em **Perguntar à IA**, abaixo de Configurações. Abre um chat: escreva e aperte **Enter**.

## O que ele sabe

- :crossed_swords: **Onde upar:** mapas com monstros da sua faixa de nível, com elemento e EXP (já com as taxas do servidor).
- :moneybag: **Onde farmar zeny:** monstros da sua faixa que mais rendem vendendo os drops para NPC.
- :gem: **Itens e drops:** efeito, de quais monstros caem e a chance, em quais caixas vêm.
- :japanese_ogre: **Monstros:** nível, HP, raça, tamanho, elemento, mapas e drops.
- :gift: **Caixas e álbuns:** o que pode sair e a chance.
- :magic_wand: **Habilidades:** a descrição de cada habilidade, como aparece no jogo.
- :scroll: **NPCs, eventos e sistemas:** tudo o que está nesta wiki e o que os NPCs do servidor explicam.
- :globe_with_meridians: **Ragnarok em geral:** quando o servidor não tem a resposta, ele procura na wiki oficial do jogo (em inglês) e avisa que a informação é de lá, porque taxas e alguns valores são diferentes dos nossos.

## Conversa

- Ele **lembra do que foi falado** (as últimas perguntas e respostas). Dá para continuar o assunto: "e no nível 70?", "e um mapa mais fácil?".
- **Na janela (`@ia`) e pela mensagem privada**, as conversas ficam salvas na conta: dá para voltar nelas outro dia pelo `@ia`. A mensagem privada começa uma conversa nova a cada login.
- **Pelo chat (`@ia <pergunta>`)**, relogou, a conversa começa do zero. No patcher, a conversa zera depois de 30 minutos sem perguntar.
- Se ele precisar do seu nível ou da sua classe para ajudar, ele pergunta.

## Sua própria chave do Gemini

**Opcional.** No patcher, você pode usar a **sua própria chave grátis** do Gemini (a inteligência artificial do Google). Com ela, as suas perguntas no patcher **não contam no limite diário** do servidor.

### Como pegar a chave (grátis, uns 2 minutos)

1. Abra **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** e entre com a sua conta Google. Na primeira vez, aceite os termos.
2. Clique em **Criar chave de API** (em inglês: **Create API key**). Se não achar, procure no menu da esquerda por **Chaves de API** / **Get API key** (às vezes fica escondido no botão de menu ☰ ou em **Painel / Dashboard**).
3. Se ele pedir um projeto, escolha o que aparecer ou deixe criar um novo.
4. Clique na chave e depois em **Copiar chave**. Ela começa com **AQ.** (as mais antigas começam com **AIza**).

### Como usar no patcher

1. Clique em **Perguntar à IA**.
2. Embaixo do chat, clique em **Usar a minha chave do Gemini (opcional)**.
3. Cole a chave e clique em **Salvar**. Pronto: o botão passa a dizer "Usando a sua chave do Gemini".

Para voltar para a IA do servidor, abra o mesmo botão e clique em **Apagar chave**.

!!! warning "Cuidado com a chave"
    - A chave é como uma senha da sua conta Google para a IA: **não mande para ninguém** (nem para a equipe).
    - Ela fica guardada **só no seu computador**, dentro do patcher. O servidor só usa a chave na hora de responder a sua pergunta e não guarda.
    - O plano grátis do Google tem um limite de perguntas por dia. Se passar, o assistente avisa; apague a chave para voltar para a IA do servidor.
    - No plano grátis, o Google pode usar as conversas para melhorar a IA dele.
    - Por enquanto a chave própria vale **só no patcher** (o `@ia` dentro do jogo usa a IA do servidor).

## Limites

- **Até 60 perguntas por dia** por conta (no patcher, por conexão). Com a [sua própria chave](#sua-propria-chave-do-gemini), o patcher não tem esse limite.
- No jogo, **uma pergunta por vez** e 10 segundos entre uma e outra.
- Ele **pode errar**, principalmente em perguntas vagas. Na dúvida, confira nesta wiki ou chame um GM no Discord.
- As perguntas são respondidas por um serviço de inteligência artificial do Google. **Não escreva dados pessoais** (nome, telefone, senha) nas perguntas.
- Ele **não sabe nada de contas**: não vê senhas, emails, personagens de outros jogadores nem nada da administração do servidor. Nunca passe a sua senha para ninguém, nem para ele.
