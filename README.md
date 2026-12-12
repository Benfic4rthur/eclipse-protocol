<h1 align="center">ECLIPSE PROTOCOL</h1>

<p align="center">
  Um jogo de terror orbital em primeira pessoa criado com a skill <a href="https://github.com/Benfic4rthur/easyRenderCreate"><strong>easyRenderCreate</strong></a>.<br>
  <a href="https://github.com/Benfic4rthur/easyRenderCreate/releases/latest/download/easyrendercreate.zip"><strong>Baixar a skill</strong></a> ·
  <a href="https://github.com/Benfic4rthur/easyRenderCreate#install">Como instalar</a> ·
  <a href="#como-jogar">Jogar no PC</a>
</p>

![A passarela da estação diante do buraco negro. O receptor de sinal está a 15 metros.](capa.png)

> Nove milhões de anos de silêncio. Alguém acabou de usar o seu código de chamada.

Você está na passarela de observação. O primeiro sinal vem do receptor à direita, mas o resto da estação está sem energia. Siga a transmissão, recupere a energia e descubra o que se move no laboratório. O oxigênio acaba. E o que está lá dentro escuta seus passos.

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

O jogo inteiro está no [index.html](index.html), com gráficos em WebGPU e áudio integrado. Use um computador com teclado, mouse e um navegador com WebGPU e aceleração gráfica habilitados. A interface do jogo está em inglês.

1. [Baixe o jogo em ZIP](https://github.com/Benfic4rthur/eclipse-protocol/archive/refs/heads/main.zip) e extraia a pasta.
2. Na pasta que contém `index.html`, abra um terminal e inicie um servidor local com Python 3.

   ```sh
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Abra [http://127.0.0.1:8000](http://127.0.0.1:8000) no Chrome ou Edge e pressione **Enter**. O progresso fica salvo no navegador. Use o mesmo endereço para continuar.

## Controles

| Comando | Ação |
| --- | --- |
| Mouse | Mover a câmera sem segurar um botão |
| W, A, S, D | Andar |
| Shift, Ctrl, Espaço | Correr, agachar e pular |
| E | Interagir ou confirmar no painel |
| A e D ou ← e → | Ajustar os seletores dos painéis |
| F e Q | Alternar a lanterna e fazer uma varredura |
| Tab e M | Abrir o inventário e o mapa |
| 1 a 6 | Usar um item do traje |
| Clique esquerdo | Interagir ou repetir o uso do item |
| Clique direito | Lançar uma isca sonora |
| L | Alternar a captura do mouse |
| Esc | Pausar e liberar o ponteiro |
| F3 | Abrir ou fechar o painel de desempenho |

Em voo, **Espaço** e **Ctrl** controlam a altitude. Use **Q** e **E** para girar a nave e **E** junto ao anel azul para atracar.

## Licenças de áudio

As amostras externas incorporadas ao jogo foram disponibilizadas em [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

| Fonte | Amostras |
| --- | --- |
| Kenney | [Impact Sounds](https://kenney.nl/assets/impact-sounds) e [Sci-fi Sounds](https://kenney.nl/assets/sci-fi-sounds) |
| Paul Wortmann | [Dark Cavern Ambient](https://opengameart.org/content/dark-cavern-ambient) |
| qubodup | [Ghost Monster Voice Moaning & Growling](https://opengameart.org/content/ghost-monster-voice-moaning-growling) |
