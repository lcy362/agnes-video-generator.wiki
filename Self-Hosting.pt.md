> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Self-Hosting.fa)

# Guia de auto-hospedagem — 4 maneiras gratuitas de rodar o gerador de vídeo IA

Rode o Agnes Video Generator no seu próprio computador ou servidor: manual, Docker, npm ou agente de IA — escolha qualquer uma, totalmente grátis, sem GPU.

> 📖 **Official page:** [Guia de auto-hospedagem — 4 maneiras gratuitas de rodar o gerador de vídeo IA](https://video.lichuanyang.top/pt/guides/self-hosting)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/self-hosting

## Requisitos do sistema

Verifique estes requisitos antes de implantar (pode pular com Docker — a imagem já inclui todas as dependências):

- Python 3.10+ (necessário para os métodos manual e npm)
- ffmpeg (apenas no método manual; Docker e npm já incluem)
- Node.js 18+ (apenas no método npm)
- Git (para clonar o repositório)
- Sem GPU, sem grande memória — todo o cálculo de IA acontece na nuvem, um notebook comum é suficiente

## Quatro métodos de implantação

Escolha um e o serviço inicia; abra http://localhost:8765 no navegador.

### Método A: implantação manual (start.sh)

A forma mais tradicional — ideal se você quiser ver cada etapa do que acontece.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
./start.sh
```

O script cria automaticamente um ambiente virtual, instala dependências e abre o navegador. Início manual: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python server.py

### Método B: implantação com Docker

Sem instalar Python ou ffmpeg — um comando inicia o serviço; as imagens são publicadas no GHCR e no Docker Hub (linux/amd64 e linux/arm64).

```bash
docker run -d -p 8765:8765 \
  -e AGNES_API_KEY=<sua-chave> \
  -v ~/agnes-data/working:/app/.working_dir \
  -v ~/agnes-data/config:/app/.agnes_config \
  ghcr.io/lcy362/free-short-video:latest
```

Usuários do Docker Hub: troque o nome da imagem por lcy362/free-short-video:latest. Monte sempre os dois diretórios de dados, senão seus vídeos e configurações serão perdidos ao recriar o contêiner. No PowerShell, substitua as \ de fim de linha por crases `.

### Método C: implantação com npm (CLI)

Um comando inicia todo o serviço — sem clonar, sem configurar ambiente manualmente, ffmpeg incluído automaticamente.

```bash
npx free-short-video
# Ou instale globalmente e execute: free-short-video (alias curto: fsv)
AGNES_API_KEY=<sua-chave> npx free-short-video
```

Opções: --port <n> para mudar a porta, --host 0.0.0.0 para acesso pela rede local, --no-open para não abrir o navegador automaticamente. A primeira execução cria o ambiente virtual e instala dependências automaticamente.

### Método D: implantação assistida por agente de IA

O projeto foi feito para assistentes de programação de IA — deixe um agente cuidar da implantação.

```bash
git clone https://github.com/lcy362/agnes-video-generator.git
cd agnes-video-generator
# Depois diga ao seu agente de IA:
"Leia o AGENTS.md deste projeto, instale as dependências, configure a chave de API e inicie o serviço."
```

O projeto inclui um guia de implantação AGENTS.md com uma lista de verificação em quatro camadas que o agente executa e reporta.

## Como confirmar a implantação

- O navegador abre (ou você visita) http://localhost:8765 — ver a interface do Agnes Video Generator significa sucesso
- Cole sua chave de API gratuita no topo da página e comece a gerar
- Referência de tempo: vídeo simples ≈ 1–3 min, vídeo longo criativo (5 cenas) ≈ 10–20 min

## Dicas de uso

- Retomar: após uma interrupção, reinicie o serviço e clique em "Retomar" na tarefa inacabada da lista
- Diretório de saída: todos os arquivos ficam em .working_dir/{timestamp}_{task_id}/; final_video.mp4 é o vídeo final (com narração e legendas)
- Porta ocupada: se a porta 8765 estiver em uso, execute lsof -ti:8765 | xargs kill no macOS/Linux; no Windows use netstat -ano | findstr :8765 para achar o PID e depois taskkill
- Há um limite de 16 chamadas de API por minuto — ele existe para manter o serviço gratuito; não é que seu computador seja lento

## Não quer instalar?

Abra o site oficial e experimente online gratuitamente — sem necessidade de instalação.

[Experimentar online →](https://video.lichuanyang.top)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/self-hosting
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top