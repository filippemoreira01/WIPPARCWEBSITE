# ASSET_MANIFEST — PARC / B1 (NÓS)

Mapa de todos os **slots de mídia** do site: onde estão, o que exibem hoje
(provisório) e o que deve entrar na versão final. Todo slot foi montado para
**troca de 1 arquivo** — mantenha o mesmo nome de arquivo (ou ajuste o `src`/
`srcset` no `index.html`) e a arte final assume o lugar sem mexer no CSS/JS.

Convenção de nomes: `NOME.jpg` (fallback) + `NOME.webp` / `NOME-800.*` /
`NOME-400.*` (responsivos). Ao substituir uma imagem, gere as 3 larguras
(1600 / 800 / 400) em `.webp` **e** o `.jpg` de fallback, ou rode novamente o
pipeline de imagens (ver README).

---

## 1. Slots de vídeo (`data-slot`)

Renderizam hoje um **poster estático** + botão de play falso + selo "Vídeo · em
breve". Para ativar: descomente o `<source>` dentro do elemento e aponte para o
`.mp4`. O `<video>` do hero já está pronto — basta inserir o `<source>`.

| Slot (`data-slot`) | Seção | Poster provisório | Mídia final esperada | Onde trocar |
|---|---|---|---|---|
| `hero-home-video` | 1.1 Home / Hero | `img/BAIAP_86.jpg` | Filme Produto (loop, mudo) | `index.html` linha ~70, `<video><source src="video/filme-produto.mp4">` |
| `parc-leed-video` | 2.7 Sustentabilidade | `img/Selo_LEED.jpg` | Cinema "Selo LEED" | `index.html` bloco `.video-slot[data-slot="parc-leed-video"]` |
| `bairru-institucional-video` | 5.1 BAIRRU / Hero institucional | `img/BAIAP_86.jpg` | Vídeo institucional BAIRRU | `index.html` bloco `.video-slot[data-slot="bairru-institucional-video"]` |

> Sugestão: crie a pasta `video/` na raiz e coloque os `.mp4` lá.
> Mantenha um `poster` sempre definido para evitar layout shift.

---

## 2. Imagens provisórias que devem virar arte final

Estas posições usam **renders/KVs existentes** como ocupante temporário. A
identidade já está correta; troque pela arte definitiva quando disponível.

| Posição | Seção | Provisório atual | Arte final esperada |
|---|---|---|---|
| Capa capítulo B1 | 4.2 O primeiro capítulo | `img/BAIB1_KV13.jpg` | Fachada / KV oficial do B1 |
| Vista destaque | 4.3 O melhor ponto | `img/BAIAP_90.jpg` | Vista aérea do terreno do B1 |
| Carrossel "camadas" | 4.4 Três camadas | `img/BaiP1_SOUNOS_1/05/07/09` | Fotos/renders SOU·NÓS finais |
| Grid estilo de vida | 4.5 Estilo de vida | `SOUNOS_07`, `CRIANCAS_IA`, `BAIAP_76` | Lifestyle B1 definitivo |
| Gráfico de valorização | 4.6 Entrar cedo | **SVG nativo** (pronto) | Ajustar dados se houver curva oficial |
| Grid de produto / plantas | 4.7 O produto | `img/BAIB1_KV04–07.jpg` | Plantas e diagramas de unidades |
| CTA final B1 | 4.8 | `img/BAIAP_76.jpg` | KV de fechamento da campanha |
| Cards de diferenciais | 3.3 Terrenos | **SVG inline** (pronto) | — (ícones vetoriais próprios) |
| Seção "Casas" | Casas | **Placeholder "Em breve"** | Conteúdo quando o produto lançar |

---

## 3. Imagens definitivas (podem permanecer)

Renders do masterplan e da campanha usados como conteúdo final: aéreas do PARC
(`BAIAP_01, 03, 45, 75, 76, 80, 84, 86, 88, 90, 96, 100`…), distritos
(`BAIAP_52, 53, 58`), mapas (`Mapa_Masterplan.jpg`, `Site_Map.jpg`),
Jaime Lerner (`Fotografia_Jaime_Lerner.jpg`, `Jaime_Lerner_assinatura.jpg`),
pilares (`Grid_pilares.jpg`), selo (`Selo_LEED.jpg`), KVs do B1
(`BAIB1_KV01–13`), texturas (`BAIB1_Texture1/2`) e ilustrações IA
(`CAPIVARA_IA`, `CRIANCAS_IA`, `CICLISTA_IA`).

---

## 4. Logos (vetoriais, `assets/logos/`)

| Arquivo | Uso |
|---|---|
| `PARC.svg` | Logo principal — nav (inline) e rodapé |
| `BAIRRU.svg` | Assinatura da incorporadora — hero 5.1 e rodapé |
| `NOS_Branco.svg` | Marca B1 / NÓS — divisor do capítulo 04 (campanha) |

---

## 5. Fontes (self-hosted, `fonts/`)

| Arquivo | Papel na identidade |
|---|---|
| `Biennale_Light.otf` | Display / Hero / títulos |
| `NeueHaasDisplayRoman.ttf` | Corpo de texto e UI |
| `Rocky_Brush.otf` | Acento manuscrito (campanha B1, uso pontual) |
| `DesMontilles-Regular.otf` | Citações editoriais |

Todas declaradas em `css/tokens.css` (`@font-face`). Nenhuma dependência de
Google Fonts ou CDN — o site funciona 100% offline / em GitHub Pages.

---

## 6. Resumo técnico

- **60** bases de imagem × (webp 1600/800/400 + jpg 1600/800) = **292** arquivos em `img/`.
- **3** slots de vídeo, **3** logos SVG, **4** fontes.
- Todo `<img>` tem `width`/`height` (evita CLS), `loading="lazy"` e
  `data-fallback` (troca automática por placeholder estilizado se a imagem
  faltar — ver `js/main.js`).
