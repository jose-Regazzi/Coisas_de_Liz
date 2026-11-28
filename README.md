# Coisas de Liz — site do ateliê

Site vitrine do ateliê **Coisas de Liz** (bordado e costura personalizada). Página única, estática, sem build: HTML + CSS + JS puros.

- Instagram: [@_coisasdeliz](https://www.instagram.com/_coisasdeliz/)
- WhatsApp: (28) 99976-0116

## Estrutura

```
index.html   → o site inteiro (estilos e scripts embutidos)
logo.svg     → logo em vetor (também usada como ícone da aba)
img/         → fotos das peças (p*.jpg) e dos destaques (h*.jpg)
.nojekyll    → faz o GitHub Pages servir os arquivos como estão
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `coisasdeliz`), público.
2. Envie os arquivos desta pasta:
   ```bash
   git init
   git add .
   git commit -m "Site Coisas de Liz"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/coisasdeliz.git
   git push -u origin main
   ```
   Ou, sem usar o terminal: no repositório, **Add file → Upload files** e arraste `index.html`, `logo.svg`, `.nojekyll` e a pasta `img`.
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, pasta `/ (root)` → **Save**.
4. Em 1–2 minutos o site fica no ar em `https://SEU-USUARIO.github.io/coisasdeliz/`.

### Domínio próprio (opcional)

Para usar algo como `www.coisasdeliz.com.br`: em **Settings → Pages → Custom domain**, informe o domínio e, no painel do registro (Registro.br etc.), crie um registro `CNAME` de `www` apontando para `SEU-USUARIO.github.io`.

## Como editar

- **Peças da vitrine:** no `index.html`, procure a lista `const P=[` — cada linha é uma peça (`i` = nome da foto em `img/`, `c` = categoria, `n` = nome, `d` = descrição). Para incluir uma peça, coloque a foto em `img/` e adicione uma linha.
- **Destaques (bolinhas):** lista `const S=[`.
- **Categorias dos filtros:** `const cats=[`.
- **WhatsApp:** procure `5528999760116` e troque se mudar o número.

Fotos em formato vertical (9:16 ou 3:4), com ~600–1000 px de largura, ficam melhores nos cards.

A pasta `_originais/` (fotos brutas baixadas do Instagram) fica fora do Git pelo `.gitignore`.
