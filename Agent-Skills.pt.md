> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Deixe um agente de IA operar este projeto

Instale uma skill e depois descreva o resultado que você quer

A skill é autônoma — instala o serviço, produz o vídeo e descobre as falhas sozinha; este projeto é apenas o motor que ela conduz. Você não clona este repositório nem decora comando algum.

> 📖 **Official page:** [Deixe um agente de IA operar este projeto](https://video.lichuanyang.top/pt/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/agent-skills

## O que ela faz: um ciclo

- Instalar: sondar o ambiente, pedir consentimento, instalar o serviço em `~/.agnes-video`, iniciar e verificar
- Criar: escolher o pipeline, receber a chave de API com segurança, enviar a tarefa e reportar o progresso
- Entregar: copiar o arquivo para o diretório de saída e informar caminho, duração e resolução
- Diagnosticar: em caso de falha, reunir evidências e classificar como configuração, capacidade do upstream ou defeito real
- Corrigir: após sua aprovação, corrigir um defeito pequeno, rodar a pré-verificação e abrir um PR

## Instalação: dois comandos

**Recomendado: instalar com o flint**

O flint é um gerenciador de skills local-first e de código aberto: registre esta skill uma vez e distribua para qualquer diretório de agente ou projeto. Ele trabalha apenas com fontes locais e nunca clona por você, então a fonte registrada é o diretório que você clonou acima. Gratuito e aberto; uma estrela é bem-vinda.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory (flint reads its skills/ subdirectory)
```

**O agente instala o serviço sozinho**

A skill instala e inicia o serviço sob demanda, então não é preciso clonar nada antes. Runtime, configuração e vídeos finais ficam na mesma raiz de dados, e as execuções seguintes não instalam nada.

**Ou: copiar à mão (sem o flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

A mesma skill é um diretório comum: copie para .agents/skills/ de um projeto (qualquer agente que leia esse diretório pode usá-la). O custo: repetir por projeto e por cada novo agente.

## Depois, peça resultados

- Minha tarefa falhou — descubra a causa e diga se vale corrigir.
- O vídeo criativo saiu sem som. Quero narração e legendas — configure e execute.
- Pegue minha tarefa concluída, melhore os prompts do storyboard e regenere só o que for afetado.

- [Repositório de habilidades](https://github.com/lcy362/agnes-video-generator-skills)
- [Guia completo (documentos do repositório)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

## Onde o agente mais ajuda: o modo manual

O modo manual pausa o fluxo em um ponto de verificação: o agente lê o manifesto de artefatos, edita o arquivo no lugar, mostra quais etapas seguintes serão refeitas e aprova. «Refine a narração» vira um único pedido.

- [Guia do modo manual](https://video.lichuanyang.top/pt/guides/manual-mode)

## Comece agora

Agente não é obrigatório: o Studio web dispensa instalação e a versão auto-hospedada é a mais completa.

- [Guia de auto-hospedagem](https://video.lichuanyang.top/pt/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/pt/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top