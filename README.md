# HUB NOFRIM

Índice central dos projetos NOFRIM no GitHub. Este repositório só organiza links, pastas e notas públicas — **sem segredos**: nada de senhas, tokens, chaves, `.env` ou dados pessoais aqui.

## Projetos

| Projeto | Pasta | Repositório | Situação |
| --- | --- | --- | --- |
| Agrosolo | [`agrosolo/`](agrosolo/) | — | Pasta criada; repositório próprio ainda não existe |
| DRN | [`drn/`](drn/) | — | Pasta criada; repositório próprio ainda não existe |
| Blox | [`blox/`](blox/) | — | Pasta criada; repositório próprio ainda não existe |
| Bora | [`bora/`](bora/) | [borabarganhar-site](https://github.com/nofrim/borabarganhar-site) | Site Bora Barganhar (público) |

## Como organizar

- Cada projeto tem uma pasta neste hub com um `README.md` próprio: objetivo, links e próximos passos.
- Código de cada projeto vive no seu repositório próprio (ex.: `borabarganhar-site`); aqui ficam só o índice e as notas.
- Ao criar um repositório novo de um projeto, adicione o link na tabela acima e na pasta do projeto.
- Nome sugerido para repositórios futuros: `agrosolo-*`, `drn-*`, `blox-*`, `bora-*` (ex.: `agrosolo-site`, `drn-app`).

## Ferramentas (forks)

Repositórios de terceiros mantidos como referência, fora das pastas dos projetos:

- [muse-skill-video](https://github.com/nofrim/muse-skill-video) — skill de edição de vídeo
- [blender-mcp](https://github.com/nofrim/blender-mcp) — Blender via MCP
- [muse-plugins](https://github.com/nofrim/muse-plugins) — plugins de agentes
- [muse-skill-brag](https://github.com/nofrim/muse-skill-brag)
- [muse-skill-caveman](https://github.com/nofrim/muse-skill-caveman)
- [muse-skill-video-research](https://github.com/nofrim/muse-skill-video-research)
- [muse-skill-critic](https://github.com/nofrim/muse-skill-critic)
- [muse-skill-design](https://github.com/nofrim/muse-skill-design)
- [muse-skill-humanize](https://github.com/nofrim/muse-skill-humanize)
- [muse-skill-video-clips](https://github.com/nofrim/muse-skill-video-clips)

## Regra de segredos

- Nunca commitar senhas, tokens, chaves de API, arquivos `.env` ou credenciais.
- Segredos ficam fora do GitHub (variáveis de ambiente / cofre de senhas); aqui, no máximo, o **nome** da variável, nunca o valor.
- O `.gitignore` deste repositório bloqueia os arquivos de segredo mais comuns.
