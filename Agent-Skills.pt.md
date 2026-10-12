> 🌐 **Languages:** [中文](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.zh) · [English](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills) · [Русский](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ru) · [日本語](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ja) · [한국어](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ko) · [Bahasa Melayu](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ms) · [Bahasa Indonesia](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.id) · [Deutsch](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.de) · [Français](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fr) · [Nederlands](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.nl) · [Español](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.es)
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Português](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.pt) · [Italiano](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.it) · [हिन्दी](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.hi) · [Türkçe](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tr) · [Tiếng Việt](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.vi) · [বাংলা](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.bn) · [ไทย](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.th) · [Filipino](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.tl) · [العربية](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ar) · [اردو](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.ur) · [فارسی](https://github.com/lcy362/agnes-video-generator/wiki/Agent-Skills.fa)

# Deixe um agente de IA operar este projeto

De «o agente lê o projeto» a «um conjunto de habilidades em todos os agentes» — três níveis

Este projeto inclui um AGENTS.md escrito para assistentes de código com IA: com esse único documento, um agente instala o projeto, gera vídeos e descobre por que uma execução falhou. Quer pular a etapa de «aprender primeiro»? Instale o conjunto de habilidades. Alterna entre agentes? Há um terceiro nível.

> 📖 **Official page:** [Deixe um agente de IA operar este projeto](https://video.lichuanyang.top/pt/guides/agent-skills)
> 🔗 **原文链接：** https://video.lichuanyang.top/pt/guides/agent-skills

## Três níveis

### 1. Nível 1: aponte o agente para este repositório

O repositório inclui AGENTS.md com os requisitos de ambiente, a lista de verificação de implantação em quatro camadas e as convenções compartilhadas (prefixos de log, modelo de repetição, regras de i18n). Clone-o e entregue a frase abaixo ao seu agente.

> Leia o AGENTS.md deste projeto, instale as dependências, configure a chave de API e inicie o servidor.

> Rode as verificações de implantação.

Limitação: o AGENTS.md fica no repositório, então o agente precisa conseguir lê-lo — e ele cobre tanto alterar o código quanto operá-lo.

### 2. Nível 2: instale o conjunto de habilidades

O conjunto reúne as operações do dia a dia em três habilidades prontas, para o agente não precisar descobrir o projeto. São apenas documentação e scripts pequenos — sem código do serviço, e nenhuma chave passa por eles.

**As três habilidades**

- Uso: implantar, escolher modo, enviar e acompanhar uma tarefa, editar artefatos nos pontos de verificação do modo manual
- Diagnóstico: descobrir a causa real de uma falha e se vale corrigi-la
- Contribuição: alterar o código e passar a PR pela CI

**Recomendado: instalar com o flint**

O flint é um gerenciador de habilidades local-first e de código aberto: mantenha as habilidades num só lugar, registre-as uma vez e distribua-as por qualquer diretório de agente ou projeto. Ele lê apenas fontes locais e nunca clona por você: a fonte registrada é o diretório clonado acima. Livre e gratuito, uma estrela é bem-vinda.

```bash
git clone https://github.com/lcy362/agnes-video-generator-skills.git
npx flint-skills-hub          # Sources → add the cloned directory
```

**Ou: copiar à mão (sem o flint)**

```bash
cp -R agnes-video-generator-skills/skills/* <project>/.agents/skills/
```

As mesmas habilidades são pastas comuns: copie-as para o .agents/skills/ de um projeto (qualquer agente que leia essa pasta). O custo: repetir em cada projeto e a cada agente novo.

**Depois, peça resultados**

- Minha tarefa falhou — descubra a causa e diga se vale corrigir.
- O vídeo criativo saiu sem som. Quero narração e legendas — configure e execute.
- Pegue minha tarefa concluída, melhore os prompts do storyboard e regenere só o que for afetado.

- [Repositório de habilidades](https://github.com/lcy362/agnes-video-generator-skills)
- [Guia completo (documentos do repositório)](https://github.com/lcy362/agnes-video-generator/blob/master/docs/public/agent-operations.md)

### 3. Nível 3: um conjunto de habilidades, todos os agentes

Se você alterna entre agentes, registre o repositório de habilidades uma vez no flint, um gerenciador de habilidades local: ele vincula ou copia as habilidades para cada diretório de agente e de projeto que você usa. Tudo roda localmente — sem nuvem, conta ou telemetria.

- [Flint](https://github.com/lcy362/flint)

## Onde o agente mais ajuda: o modo manual

O modo manual pausa o fluxo em um ponto de verificação: o agente lê o manifesto de artefatos, edita o arquivo no lugar, mostra quais etapas seguintes serão refeitas e aprova. «Refine a narração» vira um único pedido.

- [Guia do modo manual](https://video.lichuanyang.top/pt/guides/manual-mode)

## Como se diferenciam

- AGENTS.md — para alterar o código deste projeto
- O conjunto de habilidades — para operar este projeto
- Esta página — o resumo autoritativo citado pelo site

## Comece agora

Agente não é obrigatório: o Studio web dispensa instalação e a versão auto-hospedada é a mais completa.

- [Guia de auto-hospedagem](https://video.lichuanyang.top/pt/guides/self-hosting)
- [Studio](https://video.lichuanyang.top/pt/studio)

## Official Resources

- Official page: https://video.lichuanyang.top/pt/guides/agent-skills
- GitHub repository: https://github.com/lcy362/agnes-video-generator
- Official site: https://video.lichuanyang.top