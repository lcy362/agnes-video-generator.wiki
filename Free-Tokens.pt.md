> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Free-Tokens.fa)

# Tokens grátis: duas formas de obter APIs de modelos de texto sem pagar

Ligue os modelos gratuitos do AMD Radeon Cloud e do OpenRouter ao provedor de texto do Agnes Video Generator e rode roteiro com IA e prompts sem custo

Desde a v7.0.0, a camada de geração de texto do Agnes Video Generator aceita provedores de terceiros. Roteiro com IA, prompts de cena, divisão de poemas, segmentação de manuscritos e reescrita de prompts de imagem não precisam mais rodar no modelo Agnes integrado: podem rodar em um modelo gratuito que você mesmo configura. Duas opções valem a pena agora: a API de modelos gratuita Radeon Cloud da AMD e os modelos grátis do OpenRouter cujo ID termina em `:free`.

> 📖 **Official page:** [Tokens grátis: duas formas de obter APIs de modelos de texto sem pagar](https://video.lichuanyang.top/pt/guides/free-tokens)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/free-tokens

## Duas opções gratuitas

### AMD Radeon Cloud — API de modelos gratuita oficial da AMD

Para modelos de texto recomendamos atualmente o AMD Radeon Cloud — a API de modelos gratuita oficial da AMD. Modelos gratuitos de outros fornecedores também são suportados (os pagos funcionam igualmente, mas não são necessários).

- Como obter uma chave: entre no Token Factory e abra Public Free Model APIs (telefone, e-mail ou login com GitHub já bastam — sem cartão de crédito).
- Escolha o protocolo compatível com OpenAI e use a Base URL abaixo.
- O endpoint compartilhado gratuito oferece vários modelos populares (por exemplo DeepSeek-V4-Flash, Qwen3.8-Flash-Next, MiniCPM5-1B); uma única chave serve para todos — confira a lista real na página.
- Atenção: o endpoint compartilhado tem limite por chave e por IP, com teto diário; serve para depuração e tarefas de texto leves, não como API de produção com alta concorrência.

**Base URL (protocolo compatível com OpenAI)**: `https://developer.amd.com.cn/radeon/api/v1`

- [Obter uma chave no Token Factory](https://developer.amd.com.cn/radeon/modelapis)

### OpenRouter — Gateway de agregação de modelos grátis

O OpenRouter reúne modelos de vários fornecedores atrás de um único endpoint compatível com OpenAI, e boa parte deles tem variante gratuita: se o ID do modelo termina em `:free` você pode chamá-lo de graça, e uma única chave serve para todos. Útil quando você quer vários modelos de uma vez ou comparar o estilo de escrita deles.

- Como obter uma chave: cadastre-se no OpenRouter (login com Google ou GitHub basta) e crie uma chave de API na página Keys — sem cartão de crédito.
- Exemplos de modelos grátis: `z-ai/glm-5.2:free`, `qwen/qwen3.8-27b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-super-120b-a12b:free` e outros; a lista muda com o tempo, então consulte a lista oficial de modelos gratuitos.
- Limites: as variantes gratuitas têm tetos por minuto e por dia, escalonados pelo total de créditos já comprados pela conta, e criar mais contas ou chaves não os contorna; o fornecedor de origem também pode devolver 429, e basta tentar de novo.
- Como usar: o protocolo também é compatível com OpenAI, a Base URL está abaixo, e basta colocar o id do modelo (com o sufixo `:free`) na lista de modelos do provedor.

**Base URL (protocolo compatível com OpenAI)**: `https://openrouter.ai/api/v1`

- [Criar uma chave no OpenRouter](https://openrouter.ai/keys)

## Ligando na versão auto-hospedada

1. 1. Consiga uma chave gratuita na AMD ou no OpenRouter.
2. 2. Rode a versão auto-hospedada 7.0.0 ou mais recente (o Studio web continua usando o modelo de texto Agnes integrado e ainda não abriu provedores externos).
3. 3. Abra a interface web local (padrão http://localhost:8765), vá em Gerenciamento de provedores, nas configurações, e clique em Adicionar provedor.
4. 4. Escolha o protocolo compatível com OpenAI, cole a Base URL correspondente e a sua chave, use Obter ou digite um id de modelo; salve e mude o modelo de texto para o desse provedor.

## Vale lembrar

- Esse recurso existe por enquanto apenas na versão auto-hospedada (v7.0.0 e superiores): o Studio web continua usando o modelo de texto Agnes integrado e virá depois.
- As cotas gratuitas são limitadas e podem mudar a qualquer momento: teste primeiro uma tarefa pequena e depois decida se vai depender delas todo dia.
- As chaves ficam apenas na sua instância auto-hospedada (ou no navegador) e não são enviadas a este site — ainda assim, não compartilhe uma chave publicamente.
- Modelos de imagem e vídeo ainda não têm alternativa gratuita adequada, então não podem ser configurados; se você conhece um bom, abra uma Issue ou Discussion no GitHub.

## Comece a criar

Com o modelo de texto gratuito configurado, roteiro com IA, prompts de cena e prompts de imagem passam pelo seu próprio provedor, e a geração de vídeo continua gratuita.

- [Abrir o Studio web](https://video.lichuanyang.top/pt/studio)
- [Guia de auto-hospedagem](https://video.lichuanyang.top/pt/guides/self-hosting)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/free-tokens
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top