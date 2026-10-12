> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Manual-Mode.fa)

# Guia do modo manual

Pausa nos pontos de verificação para revisar ou refinar artefatos — auto para vibe, manual para resultado preciso.

O Agnes Video Generator agora oferece um modo manual: o modo automático executa todo o pipeline de uma vez, ideal para «dê uma ideia e gere por vibe». O modo manual pausa nos pontos de verificação escolhidos, permitindo confirmar, modificar ou regenerar artefatos intermediários — ideal para trabalhos com resultado claro, e você pode entregar artefatos a IA externa mais forte ou outras ferramentas para melhorar o resultado.

> 📖 **Official page:** [Guia do modo manual](https://video.lichuanyang.top/pt/guides/manual-mode)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/manual-mode

## Modo automático vs modo manual

Ambos os modos usam o mesmo pipeline — a única diferença é parar ou não para inspecionar no caminho:

### Modo automático — vibe video generating

Insira uma ideia e todo o pipeline roda de uma vez: storyboard → referências → clipes → narração → legendas → final, sem intervenção.

- Ideal para gerar por vibe a partir de uma ideia (vibe video generating)
- Zero trabalho manual, resultado com um clique
- Certo acaso nos resultados — ótimo para explorar ideias

### Modo manual — precise output

Pausa nos pontos de verificação para confirmar ou refinar cada artefato. Ajuste o storyboard, aprimore a narração, corrija legendas, refine clipes — ou entregue artefatos a IA externa mais forte e reintroduza o resultado.

- Ideal para expectativas de saída claramente definidas
- Cada etapa pode ser pré-visualizada, modificada ou regenerada
- Funciona com IA externa mais forte / ffmpeg / PIL

## Onde o modo manual pausa

Os pontos de pausa diferem por tipo de tarefa: vídeos longos criativos (creative) suportam pontos de controle finos — cada etapa que produz um artefato pode pausar; manuscrito, poesia, apresentador e outros tipos usam os pontos padrão. Marque os pontos desejados ao criar a tarefa:

### Pontos de controle finos (Vídeo criativo)

- **Análise de imagem image_analysis** — Analisar referências e imagens finais
- **História story** — Gerar o enredo
- **Roteiro script** — Gerar o storyboard e o texto de narração
- **Referência de personagem character_ref** — Gerar a imagem de referência do personagem
- **Prompts de imagens finais end_frame_prompts** — Gerar prompts de imagens finais para cada cena
- **Imagens finais end_frame_gen** — Pré-gerar imagens finais
- **Clipes videos** — Pré-visualizar e refinar o clipe de cada cena
- **Narração audio** — Ouvir a narração; aprimorar o texto antes de ressintetizar se preciso
- **Legendas subtitle** — Verificar o timing e as quebras de linha
- **Final final** — Confirmar o vídeo final montado

### Pontos de controle padrão (Manuscrito / Poesia / Apresentador)

- **Storyboard scenes** — Revisar ou otimizar o roteiro, descrições visuais e texto de narração
- **Referências references** — Verificar a imagem de referência do personagem (apresentador)
- **Clipes videos** — Pré-visualizar e refinar o clipe de cada cena
- **Narração audio** — Ouvir a narração; aprimorar o texto antes de ressintetizar se preciso
- **Legendas subtitle** — Verificar o timing e as quebras de linha
- **Final final** — Confirmar o vídeo final montado

## Quatro formas de tratar um artefato

Em pausa, escolha uma forma de tratar o artefato atual:

- **🤖 A IA modifica por mim** — Escreva uma solicitação (ex.: «deixar a cena 2 mais cinematográfica»), o modelo modifica, revise o diff e aplique.
- **✏️ Eu mesmo edito** — Copie o caminho do artefato, edite localmente (JSON / legendas / imagens / vídeo) e clique em «modificado, continuar».
- **🤝 Agente externo** — Copie o prompt de colaboração para um agente local mais forte (ex.: TraeCode / CodeBuddy CLI), reintroduza o resultado e continue.
- **💻 Editor online** — Edite artefatos de texto (roteiro / narração / legendas) diretamente no editor, compare com o original a qualquer momento, salve e continue.

## Apenas as etapas afetadas são reexecutadas

Após uma modificação, o sistema reexecuta com precisão pelo grafo de dependências: mudar a narração → só áudio/legendas/final; mudar descrições visuais → só referências/vídeos/final. Artefatos não afetados são mantidos como estão.

## Alterne a qualquer momento

Uma tarefa automática muda para manual em um clique (pausa no próximo ponto seguro); uma tarefa manual em pausa volta para automática (limpa os pontos de pausa e termina imediatamente).

## Como escolher: automático ou manual?

Não há resposta única — escolha o que encaixa:

- Resultado rápido e exploração de ideias → modo automático, geração por vibe
- Expectativas claras de imagem / estilo / voz → modo manual, ajuste fino de cada artefato
- Resultado acima do padrão do modelo → modo manual + IA externa mais forte ou ferramentas

## Pontos de pausa padrão

Os pontos de pausa padrão são preenchidos automaticamente pelo tipo de tarefa ao criá-la (adicionáveis/removíveis; os não marcados passam automaticamente):

- Vídeo criativo: história, roteiro, referência de personagem, clipes, legendas
- Manuscrito / Poesia: storyboard, clipes, legendas
- Apresentador: storyboard, clipes

## Onde o modo manual não é suportado

Os tipos texto-para-vídeo simples (tomada única) e imagem simples não suportam o modo manual (os artefatos só são listados após a conclusão).

## Reutilize seus próprios Skills

Quanto mais você trabalha no modo manual, mais seus prompts, scripts e fluxos se repetem. Transforme-os em Skills reutilizáveis para que seu processo e hábitos sejam levados a qualquer agente ou ferramenta de IA.

Flint — um gerenciador de Skills de IA de código aberto, local-first, do mesmo autor — centraliza, etiqueta, deduplica e implanta seus Skills em qualquer diretório de agente ou projeto via symlink/cópia. Seus arquivos, seus ativos — nunca bloqueados.

- [Explore o Flint no GitHub](https://github.com/lcy362/flint)

## Começar a criar

A demo online usa o modo automático; o modo manual é um recurso de desktop — baixe e escolha «Manual» ao criar uma tarefa para viver as pausas de verificação.

- [Abrir demo online](https://video.lichuanyang.top/pt/demo)
- [Baixar versão desktop](https://github.com/lcy362/agnes-video-generator)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/manual-mode
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top