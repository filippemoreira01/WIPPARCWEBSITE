# PARC · Site (Home)

Home institucional do **PARC Autódromo** e do vertical **B1 (NÓS)**,
desenvolvido pela **BAIRRU**. Página única em rolagem longa, organizada em
6 capítulos (Home · PARC · Terrenos · B1/NÓS · BAIRRU · Contato) mais um bloco
"Casas · Em breve".

**Stack:** HTML5 semântico + CSS puro (custom properties) + JavaScript vanilla.
Sem build, sem framework, sem CDN, sem Google Fonts. Fontes e imagens são
self-hosted → o site roda offline, em qualquer hospedagem estática ou no
**GitHub Pages**, e foi estruturado para migração direta para **WordPress**.

---

## Estrutura de pastas

```
parc-website/
├── index.html            # Página única (6 capítulos + Casas)
├── css/
│   ├── tokens.css        # Identidade: @font-face, cores, tipografia, espaços
│   └── styles.css        # Todos os componentes (consome os tokens)
├── js/
│   └── main.js           # Nav, menu mobile, reveal, carrosséis, form (vanilla)
├── fonts/                # 4 fontes .otf/.ttf self-hosted
├── img/                  # Imagens responsivas (webp + jpg, 3 larguras)
├── assets/logos/         # PARC.svg · BAIRRU.svg · NOS_Branco.svg
├── README.md
└── ASSET_MANIFEST.md     # Mapa de placeholders e slots de vídeo
```

---

## 1. Rodar localmente

Como não há build, basta servir a pasta por HTTP (abrir o `index.html` direto
via `file://` funciona, mas um servidor evita avisos de CORS nas fontes):

```bash
cd parc-website
python3 -m http.server 8000
# abra http://localhost:8000
```

Qualquer servidor estático serve (`npx serve`, Live Server do VS Code, etc.).

---

## 2. Publicar no GitHub Pages

1. Crie um repositório e suba o conteúdo desta pasta na **raiz** (o
   `index.html` precisa ficar na raiz do repo, não dentro de subpasta).
2. No GitHub: **Settings → Pages → Build and deployment**.
3. Em *Source*, escolha **Deploy from a branch**, selecione a branch
   (`main`) e a pasta **/ (root)**. Salve.
4. Em ~1 min o site fica disponível em
   `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

> Todos os caminhos são **relativos** (`css/…`, `img/…`), então funciona tanto
> na raiz de um domínio quanto num subdiretório de projeto do Pages.

---

## 3. Trocar assets e ativar vídeos

Veja o **`ASSET_MANIFEST.md`** para a lista completa de slots. Em resumo:

- **Imagens:** substitua o arquivo em `img/` mantendo o nome, ou ajuste o
  `src`/`srcset` no `index.html`. Para gerar as variações responsivas
  (1600/800/400 em webp + jpg de fallback) reaproveite o pipeline Pillow:

  ```python
  # exige: pip install pillow
  from PIL import Image; import pathlib
  for src in pathlib.Path("_originais").glob("*"):
      im = Image.open(src).convert("RGB")
      base = src.stem
      for w in (1600, 800, 400):
          r = im.resize((w, round(im.height * w / im.width)))
          suf = "" if w == 1600 else f"-{w}"
          r.save(f"img/{base}{suf}.webp", "WEBP", quality=82)
          if w in (1600, 800):
              r.save(f"img/{base}{'' if w==1600 else '-800'}.jpg", "JPEG", quality=86)
  ```

- **Vídeos:** cada slot (`data-slot`) já tem poster e botão. Para ativar,
  descomente o `<source>` e aponte para o `.mp4` (sugestão: pasta `video/`).

---

## 4. Trocar os links do menu

O menu usa **âncoras internas** (`#home`, `#parc`, `#terrenos`, `#casas`,
`#b1`, `#bairru`, `#contato`) porque hoje tudo vive numa página só. Quando cada
capítulo virar uma página/URL própria, basta editar os `href` no `<nav>` (e no
rodapé) — a marcação e o CSS não mudam.

---

## 5. Plugar o formulário de contato

O formulário (seção Contato) é **apenas front-end** e hoje simula o envio.
O elemento tem `data-form-endpoint="/api/contato"`. Para conectar de verdade:

- **Estático (Pages):** use um serviço tipo Formspree/Basin — troque o
  `data-form-endpoint` pela URL do serviço e ajuste o envio em `js/main.js`
  (função de submit), ou converta o bloco em um `<form action="…">` normal.
- **WordPress:** substitua o bloco por um shortcode de plugin (Contact Form 7,
  WPForms, Gravity Forms) — ver seção 6.

---

## 6. Migração para WordPress

O HTML foi escrito para migrar sem retrabalho de identidade:

**a) Tokens primeiro.** Copie o conteúdo de `css/tokens.css` para o
`style.css`/`theme.json` do tema (ou enfileire o arquivo). Todas as cores,
fontes e escalas vêm de variáveis em `:root` — o tema herda a identidade inteira
sem reescrever componentes. Em seguida enfileire `css/styles.css` e
`js/main.js` via `wp_enqueue_style` / `wp_enqueue_script`.

**b) Cada `<section>` é um bloco.** A Home é uma sequência de
`<section id="…">` autocontidos. Mapeamento sugerido:

| `<section>` | Vira | Observação |
|---|---|---|
| `#home` | Bloco/template "Hero + Home" | Hero com slot de vídeo |
| `#parc` | Bloco "PARC" | Divisor de capítulo + galerias |
| `#terrenos` | Bloco "Terrenos" | Cards de diferenciais |
| `#casas` | Bloco "Casas (Em breve)" | Placeholder |
| `#b1` | Bloco "B1 / NÓS" | Campanha + grid de produto |
| `#bairru` | Bloco "BAIRRU" | Manifesto institucional |
| `#contato` | Bloco "Contato" | Trocar `<form>` por shortcode |

Cada seção pode virar um **bloco reutilizável**, um **pattern** do editor, ou um
template com campos **ACF**. As classes seguem convenção previsível
(`.block__headline`, `.block__sub`, `.block__copy`, `.chapter__*`, `.hero__*`,
`.split__*`, etc.), então o markup dos blocos reaproveita o CSS existente.

**c) Conteúdo fora do JS.** Todo texto e imagem está no HTML (o JS só cuida de
comportamento: menu, reveal, carrosséis, fallback de imagem, form). Isso
significa que o conteúdo editável mapeia direto para campos do WordPress sem
precisar tocar em JavaScript.

**d) Imagens.** Suba os arquivos de `img/` para a Biblioteca de Mídia e troque
os caminhos, ou mantenha a pasta `img/` no tema e referencie via
`get_template_directory_uri()`. A estrutura responsiva (`srcset`) já está pronta.

---

## Acessibilidade e performance

- Contraste AA, navegação por teclado, `:focus-visible`, skip-link e
  `aria-current` no menu.
- `prefers-reduced-motion` respeitado (revelações e animações desligam).
- Imagens com `width`/`height` (sem CLS), `loading="lazy"` e `webp` + fallback.
- Meta tags de SEO e Open Graph no `<head>`.
- Placeholder estilizado automático se alguma imagem faltar (`data-fallback`).

Consulte **`ASSET_MANIFEST.md`** para a lista de slots a substituir.
