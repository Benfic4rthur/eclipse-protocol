<h1 align="center">ECLIPSE PROTOCOL</h1>

<p align="center">
  Um jogo de terror orbital em primeira pessoa criado com a skill <a href="https://github.com/Benfic4rthur/easyRenderCreate"><strong>easyRenderCreate</strong></a>.<br><br>
  <a href="https://benfic4rthur.github.io/eclipse-protocol/"><kbd>&nbsp; ▶ &nbsp; <strong>Jogar agora</strong> &nbsp;</kbd></a> &nbsp; · &nbsp;
  <a href="https://github.com/Benfic4rthur/easyRenderCreate/releases/latest/download/easyrendercreate.zip"><strong>Baixar a skill</strong></a> ·
  <a href="https://github.com/Benfic4rthur/easyRenderCreate#install">Como instalar</a> ·
  <a href="#controles">Controles</a>
</p>

![A passarela da estação diante do buraco negro e o receptor de sinal à direita.](capa.png)

> Nove milhões de anos de silêncio. Alguém acabou de usar o seu código de chamada.

Você está na passarela de observação. O primeiro sinal vem do receptor à direita, mas o resto da estação está sem energia. Siga a transmissão, recupere a energia e descubra o que se move no laboratório. O oxigênio acaba. E o que está lá dentro escuta seus passos.

## Duas cidades, uma estação

A escotilha dá para duas cidades presas a lados opostos do casco. Lá embaixo há luz em milhares de janelas. O registro da enfermaria diz que não sobrou ninguém.

Sete capítulos levam da passarela às enfermarias, ao reator e à fuga orbital. Há quatro ameaças e três finais. O Rastejante acompanha seus passos pelo teto. O Eco imita seus movimentos. O Guardião rastreia luz e ruído. Se o Observador aparecer, desvie os olhos.

Na ala oeste, procure o emissor de estase. Cada pulso dá alguns segundos para escapar. Em dúvida, abra o mapa com **M**. A marca âmbar mostra o próximo objetivo. O resgate no Refúgio 09 e o arquivo neural são opcionais e podem mudar o desfecho.

## Crie seu próprio jogo com a easyRenderCreate

A [easyRenderCreate](https://github.com/Benfic4rthur/easyRenderCreate) transforma uma ideia em um prompt para um agente de programação. Depois de instalar a skill, abra uma conversa e experimente este ponto de partida inspirado em ECLIPSE PROTOCOL.

```text
\easyrc em português
Quero um jogo de terror em primeira pessoa. Da passarela de uma estação
orbital, vejo um buraco negro. Um rádio que ficou em silêncio por milhões
de anos acabou de chamar pelo meu nome.
```

A skill faz perguntas sobre o cenário, os controles, o objetivo e o computador em que o jogo vai rodar. Você aprova o resumo e recebe um prompt com instruções de implementação e testes. Cole esse prompt no Codex, no Claude Code ou em outro agente de programação. O mesmo processo serve para cenas 3D interativas e vídeos.

O autor do projeto indica **Astra 6.3** como modelo usado no desenvolvimento de ECLIPSE PROTOCOL.

## Como jogar

[Abra o jogo no navegador](https://benfic4rthur.github.io/eclipse-protocol/) e pressione **Enter** para começar ou continuar. Use um computador com teclado, mouse e um navegador com WebGPU e aceleração gráfica habilitados. Escolha **Português**, **English** ou **Español** no menu inicial ou na última linha de **Configurações**. As setas laterais ajustam os valores. O navegador guarda o idioma escolhido. O progresso fica salvo no navegador, no endereço em que você jogou.

### Para jogar localmente

O jogo inteiro está no [index.html](index.html), com gráficos em WebGPU e áudio integrado.

1. [Baixe o jogo em ZIP](https://github.com/Benfic4rthur/eclipse-protocol/archive/refs/heads/main.zip) e extraia a pasta.
2. Na pasta que contém `index.html`, abra um terminal e inicie um servidor local com Python 3.

   ```sh
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Abra [http://127.0.0.1:8000](http://127.0.0.1:8000) no Chrome ou Edge e pressione **Enter**.

## Controles

| Comando | Ação |
| --- | --- |
| Mouse | Mover a câmera sem segurar um botão |
| W, A, S, D | Andar |
| Shift, Ctrl, Espaço | Correr, agachar e pular |
| E | Interagir ou confirmar no painel |
| F e Q | Alternar a lanterna e fazer uma varredura |
| Tab e M | Abrir o inventário e o mapa |
| 1 a 6 | Usar um item do traje |
| 7 e G | Equipar o emissor coletado e ativar estase |
| ← e → no título | Trocar o idioma |
| V no título | Iniciar a música de menu |
| O no menu | Ajustar gráficos, câmera, música e efeitos |
| Clique esquerdo | Ativar a estase com o emissor equipado ou interagir com o item atual |
| Clique direito | Lançar uma isca sonora |
| L | Alternar a captura do mouse |
| Esc | Pausar e liberar o ponteiro |
| F3 | Abrir ou fechar o painel de desempenho |

O corrimão protege você ao andar. Pular por cima dele causa queda fatal e retorno ao último checkpoint.

Em voo, **Espaço** e **Ctrl** controlam a altitude. Use **Q** e **E** para girar a nave e **E** junto ao anel azul para atracar.

### Painéis da estação

Pressione **Q** para sair de um painel e voltar à exploração.

| Painel | Como operar |
| --- | --- |
| Receptor de sinal | Ajuste a banda com **W/S** e a fase com **A/D**. Pressione **E** para decodificar o sinal. |
| Circuito elétrico | Selecione uma peça com **WASD** e gire com **Espaço**. Pressione **E** para energizar o circuito. |
| Gravidade | Segure **W** para elevar a carga ou **S** para baixá-la. Pressione **E** para travá-la quando aparecer *PODE TRAVAR*. |
| Arquivo de voz | Leia os pulsos da esquerda para a direita e selecione as respectivas linhas com **1–4**. |
| Cápsula lacrada | Digite o código da ficha salva no inventário e confirme com **E**. |
| Quarentena | Apague a grade com **WASD** e **Espaço**. Cada toque inverte as células vizinhas. |
| Bobinas | Use **A/D** para escolher a válvula e **W/S** para equilibrar as pressões. |
| Motor de maré | Pressione **E** quando cada massa entrar na faixa âmbar. Comece pela branca. |
| Anéis de ressonância | Pressione **E** quando o marcador entrar na faixa âmbar de cada anel. |

Use **H** para pedir uma dica na quarentena ou nas bobinas e **R** para reiniciar a etapa atual desses painéis.

### Imagem e som

A versão contém shaders WGSL, névoa volumétrica, reflexos por traçado de raios em espaço de tela e resolução dinâmica. Experimente os quatro perfis gráficos nas configurações. O tema de abertura, *Nine Million Years*, volta em fragmentos durante a exploração. A trilha é gerada no navegador e muda conforme o setor, as ameaças e suas escolhas no final. O contador de quadros e o gráfico em milissegundos funcionam no GitHub Pages. As leituras físicas de uso e temperatura dependem do monitor da versão de desenvolvimento.

## Licenças de áudio

As amostras externas incorporadas ao jogo foram disponibilizadas em [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

| Fonte | Amostras |
| --- | --- |
| Kenney | [Impact Sounds](https://kenney.nl/assets/impact-sounds) e [Sci-fi Sounds](https://kenney.nl/assets/sci-fi-sounds) |
| Paul Wortmann | [Dark Cavern Ambient](https://opengameart.org/content/dark-cavern-ambient) |
| qubodup | [Ghost Monster Voice Moaning & Growling](https://opengameart.org/content/ghost-monster-voice-moaning-growling) |
