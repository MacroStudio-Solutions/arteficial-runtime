# arteficial-motor

Release channel do runtime `arteficial-motor` — o motor local de geração de arte
do Arteficial: um executável único, sem navegador, que renderiza pacotes de
modelos em imagem.

O código-fonte é privado. Este repositório publica apenas os executáveis por
plataforma referenciados pelo manifesto da extensão Arteficial do Studio
(`releases/download/v<versão>/...`), com `sha256` e tamanho conferidos na
instalação. Os executáveis são a construção de produção: aceitam só a liberação
assinada pela chave pública de produção do arteficial.app.

Contrato: parceiros v1 (https://arteficial.app).

## v0.1.1

Substitui a v0.1.0. Traz o pacote de modelos arteficial 2.0.0 embutido.

| Plataforma | Arquivo | sha256 | Tamanho (bytes) |
|---|---|---|---|
| Linux x64 | `arteficial-motor-v0.1.1-linux-x64.tar.gz` | `a572bdb8f3b509bbd2210526c3732590284a6f4ab3bc2e861c662f1f45214431` | 8630737 |
| Windows x64 | `arteficial-motor-v0.1.1-windows-x64.zip` | `d80bb093c0eb5bf729bbef9078050cbb7996c70ee014c664b7e6d0de8208a9bf` | 8634847 |

## v0.1.0

Substituída pela v0.1.1: levava o pacote de modelos reprovado e não deve ser usada.

| Plataforma | Arquivo | sha256 | Tamanho (bytes) |
|---|---|---|---|
| Linux x64 | `arteficial-motor-v0.1.0-linux-x64.tar.gz` | `b9b4a5524d66bd1a0ea46770cb843d759909c62dd86e3ef340133d407c2b51a4` | 6829199 |
| Windows x64 | `arteficial-motor-v0.1.0-windows-x64.zip` | `bff26243a3452b2187f93a89f159fa6fca5798cf3dbc96ceaf21b1f36ef569c1` | 6877472 |

## Conteúdo dos arquivos

Cada arquivo traz o executável, o pacote de modelos (`pacote/`) ao lado dele e os
avisos de licença de terceiros (`AVISOS-DE-TERCEIROS.md`). O Windows x64 leva o
CRT dentro do executável: roda sem instalar o Visual C++ Redistributable.

Conferir um arquivo baixado:

```
sha256sum -c SHA256SUMS
```

As construções são reproduzíveis: a mesma fonte gera os mesmos arquivos, com o
mesmo `sha256`.

## Licenças de terceiros

O motor reúne bibliotecas de terceiros, todas em MIT, Apache-2.0, BSD,
MPL-2.0, Unicode-3.0, Zlib, BSL-1.0 ou IJG. A lista completa e o texto de cada
licença estão em `AVISOS-DE-TERCEIROS.md`, na raiz de cada arquivo e como
anexo de cada release. As fontes do pacote de modelos (Outfit, OFL) viajam em
`pacote/templates/<modelo>/fontes/`, junto da licença.
