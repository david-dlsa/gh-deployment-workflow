# GitHub Pages Deployment Workflow

Site estático publicado automaticamente no GitHub Pages com GitHub Actions.
Projeto do roadmap.sh: https://roadmap.sh/projects/github-actions-deployment-workflow

**Site:** https://SEU-USUARIO.github.io/gh-deployment-workflow/

## Estrutura
- `index.html`: página do site
- `.github/workflows/deploy.yml`: workflow de deploy
- `README.md`: este arquivo

## Como funciona
Todo push na branch `main` que altere o `index.html` dispara o workflow,
que empacota os arquivos e publica no GitHub Pages.

### Explicação do workflow
(2 a 4 linhas sobre `on`, `permissions`, `environment` e `steps`, com suas palavras)

## Como configurei
1. Habilitei o Pages com Source = GitHub Actions
2. Criei o workflow
3. Testei: mudar o index.html dispara o deploy; mudar só o README não dispara

## Aprendizados / problemas encontrados
(erros que apareceram e como resolveu)