# 🎙️Podcast Manager

O Podcast Manager é uma aplicação inspirada no estilo da Netflix, que permite centralizar diferentes episódios de podcasts separados por categoria. Este projeto visa facilitar o acesso e a organização de episódios de podcasts em formato de vídeo, proporcionando uma experiência de navegação intuitiva e agradável para os usuários.

## Funcionalidades

- **Listar os episódios de podcasts em sessões de categorias:** Os episódios são organizados em categorias como saúde, bodybuilder, esporte e humor, permitindo aos usuários explorar facilmente os conteúdos disponíveis.
- **Filtrar episódios por nome de podcast:** Os usuários podem realizar buscas específicas por nome de podcast, facilitando o acesso aos episódios desejados.

## Implementação

### Listar os episódios de podcasts em sessões de categorias

- **Endpoint:** `GET /list`
- **Descrição:** Retorna uma lista de episódios de podcasts organizados por categorias.
- **Exemplo de resposta:**

```json
[
    {
    "podcastName": "flow",
    "episode": "MARIO SERGIO CORTELLA - Flow #474",
    "videoId": "Gd6aSyT2NqE",
    "cover": "https://i.ytimg.com/vi/Gd6aSyT2NqE/hqdefault.jpg",
    "link": "https://www.youtube.com/watch?v=Gd6aSyT2NqE",
    "categories": ["mentalidade, filosofia"]
    },
    {
    "podcastName": "flow",
    "episode": "TIAGO TCAR + RICARDINHO ACF - Flow #476",
    "videoId": "grVc1z6lwVk",
    "cover": "https://i.ytimg.com/vi/grVc1z6lwVk/hqdefault.jpg",
    "link": "https://www.youtube.com/watch?v=grVc1z6lwVk",
    "categories": ["esporte, carro"]
    }
]
```

### Filtrar episódios por nome de podcast

- **Endpoint:** `GET /episode?podcastName={nome}`
- **Descrição:** Retorna uma lista de episódios de podcast com base no nome do podcast fornecido.
- **Exemplo de requisição:** `GET /episode?podcastName=flow`

## Tecnologias Utilizadas

|Categorias:|Ferramentas:|
|-|-|
|**Linguagem:**|<img align="center" alt="TypeScript" height="40" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-plain.svg">|
|**Ambiente de Execução:**|<img align="center" alt="Node.js" height="40" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-plain.svg">|
|**Gerenciador de Pacotes:**|<img align="center" height="40" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/npm/npm-original-wordmark.svg">|

## Dependências de Desenvolvimento

|Pacotes:|Versões:|Descrição:|
|-|-|-|
|`typescript`|5.9.2|Linguagem de programação utilizada para o projeto.|
|`tsup`|8.5.0|Ferramenta de construção e empacotamento.|
|`tsx`|4.20.3|Compilador TypeScript com suporte para execução imediata.|
|`@types/node`|24.1.0|Definições de tipos para o Node.js.|

## Como Utilizar?

1. Clone este repositório.
2. Instale as dependências usando `npm install`.
3. Inicie o servidor executando `start:dev`.
4. Acesse os endpoints fornecidos para listar os episódios de podcasts ou filtrá-los por nome de podcast.
