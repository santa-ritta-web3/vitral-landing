# Vitral — Landing page

Página estática da landing do Vitral (Santa Ritta Web3 Engineering). Sem build: é só `index.html` e a pasta `assets/`.

## Rodar localmente

```bash
npx serve .
# ou
python3 -m http.server 8080
```

## Publicar

Qualquer hospedagem de arquivos estáticos serve (Vercel, Netlify, GitHub Pages). Na Vercel, importe o repositório e deixe o framework como "Other", sem comando de build.

## Conteúdo

- `index.html`: a página inteira (HTML, CSS e o script das abas e das dúvidas).
- `assets/`: telas do protótipo (com dados de exemplo), fotos do time e os mosaicos de vitral.

As telas do protótipo usam dados de exemplo; o nome da empresa da prova de conceito e o endereço do contrato foram removidos das imagens.
