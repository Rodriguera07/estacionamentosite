# Erivan Estacionamento

Site institucional de página única para o Erivan Estacionamento, em Bertioga (SP).

HTML, CSS e JavaScript puros em `index.html` — sem build, sem npm, sem framework. Veja `CLAUDE.md` para o contexto completo do negócio, design system e convenções do projeto.

## Estrutura

```
index.html   página inteira (estilos no <head>, markup, script no fim do <body>)
assets/      imagens, vídeo, favicon
```

## Deploy

Deploy estático na Vercel, direto do GitHub (branch `main`). Sem comando de build — a Vercel serve `index.html` e `assets/` como estão. Veja `vercel.json` para rewrites e headers de segurança.
