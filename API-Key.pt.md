> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/API-Key) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/API-Key.fa)

# Obtenha uma chave de API Agnes AI grátis — Guia completo

Todas as capacidades de IA do Agnes Video Generator funcionam com a API Agnes gratuita. Registre-se em 3 minutos, configure de três formas e comece a criar vídeos de IA a custo zero.

> 📖 **Official page:** [Obtenha uma chave de API Agnes AI grátis — Guia completo](https://video.lichuanyang.top/pt/guides/api-key)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/api-key

## Como obter a chave

1. **Abra a página de registro**

Acesse platform.agnes-ai.com e registre-se com seu e-mail — totalmente grátis, sem cartão de crédito.
2. **Abra o gerenciamento de chaves**

Depois de entrar, encontre "API Key" ou "Gerenciamento de chaves" no console.
3. **Crie e copie sua chave**

Clique em criar e copie sua chave de API — uma longa sequência de letras e números. Guarde em local seguro.
4. **Comece a usar gratuitamente**

Cole a chave na interface Web ou defina como variável de ambiente e comece a gerar vídeos grátis, sem limites. (máx. 16 chamadas de API por minuto)

## Três formas de configurar

Escolha uma — iniciantes começam pelo método 1.

### Método 1: colar na interface Web (recomendado para iniciantes)

Depois que o serviço iniciar, abra http://localhost:8765, cole a chave no campo no topo da página e salve — efeito imediato.


### Método 2: variável de ambiente AGNES_API_KEY

Ideal para Docker e implantações em servidor — a chave nunca aparece na interface.

```bash
export AGNES_API_KEY="your-api-key"
# Ou antes do comando de início:
AGNES_API_KEY=your-api-key ./start.sh
```

### Método 3: configurar via API

Equivalente a preencher na interface Web — prático para configuração por script.

```bash
curl -X POST http://localhost:8765/api/config \
  -H "Content-Type: application/json" \
  -d '{"api_key": "your-api-key"}'
```

## Como verificar se a chave funciona

- Salve e comece a gerar — se a chave estiver errada, a geração retorna erro 401.
- Não copie espaços extras ao redor da chave; um espaço solto quebra a autenticação.

## Onde usar a chave

- Demonstração online do site oficial (sem instalação — cole a chave e pronto)
- Agnes Video Generator implantado localmente (veja o guia de auto-hospedagem)
- Studio Web (monte as cenas no navegador)
- Chamadas diretas à API Agnes (veja a documentação e o guia de chamadas)

## Pronto em 3 minutos — comece a criar

Com a chave em mãos, o jeito mais rápido de testar é a demonstração online oficial — sem instalar nada.

[Abrir a demonstração online →](https://video.lichuanyang.top/pt/demo)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/api-key
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top