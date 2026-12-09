# Aula 3 - Artefatos

Código da aula 3 do curso [Pipelines no GitLab: Do Zero ao Deploy](https://gitlab.com/codeinloop/pipelines-no-gitlab-do-zero-ao-deploy).

Vídeo: [GitLab #03 — Artefatos: salvando e compartilhando arquivos entre jobs](https://www.youtube.com/watch?v=II8suPF8GGQ&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-)

## O que a pipeline mostra

O `.gitlab-ci.yml` tem dois jobs:

- `gerador_artefatos` cria arquivos em `output/` e publica parte deles como artefato `log_teste`. A configuração usa `paths`, `exclude` (os arquivos `.bin` ficam de fora), `when: always`, `expire_in: 1 hour` e `access: all`.
- `recebe_arquivo` declara `needs: [gerador_artefatos]`, recebe o artefato e lê o arquivo gerado no job anterior.

## Como usar

1. Faça um fork e rode a pipeline.
2. Baixe o artefato `log_teste` na página do job `gerador_artefatos` (ele expira em 1 hora).
3. Mude `paths`, `exclude` e `expire_in` e veja o que muda no artefato.

## Dúvidas

Abra uma issue neste repositório.
