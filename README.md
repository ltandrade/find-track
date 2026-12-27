# Track Finder

Encontre músicas pela letra: digite uma palavra, frase ou tema e serviços públicos de IA sugerem faixas. Cada sugestão é conferida no catálogo e marcada como **confirmada** ou não. Dá para filtrar por idioma, artista, gênero e figura de linguagem, escolher a quantidade, copiar a lista, baixar em CSV ou TXT e baixar um script do Spotify (`.py`).

Interface em português, inglês e espanhol.

As buscas vão para serviços públicos de IA (Pollinations e APILLMFree): não digite dados pessoais e confira os resultados, que podem ter erros. As credenciais do Spotify são opcionais e servem para links exatos e capas.

## Rodar localmente

O projeto é um único arquivo, `index.html`, sem build e sem dependências. Sirva a pasta e abra no navegador:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Design

O visual segue o design system **Portfólio**, o sistema do portfólio de direção de arte & motion: off-white e preto, lima para ação, laranja para contato, roxo para divisor; Space Grotesk, Instrument Serif itálico, Inter e Roboto Mono em caixa-alta; blocos retos, cor chapada, sem sombra nem gradiente, só a pílula arredondada.

Como o projeto é um arquivo só, **o design está dentro do `<style>` do `index.html`**, separado por comentários `/* ───── … ───── */`:

| O que | Onde, dentro do `<style>` |
| --- | --- |
| **Tokens**: cores, margem, gutter, coluna, pílula, fontes, tamanhos de texto (`.display-l`, `.texto-m`, `.label-m`…) | bloco `Tokens do design system "Portfólio"`, no início |
| **Componentes do sistema**: `.pf-titulo`, `.pf-pill` (e `--contorno`, `--contorno-escuro`), `.pf-faixa`, `.pf-meta`, `.link-m` | bloco `Componentes do sistema` |
| **Telas e estilos próprios** | blocos `Página`, `Painel de conexões` e `Responsivo` |
| **Fontes** | `<link>` do Google Fonts no `<head>` |
| **Design original** | Arquivo `Portfolio_Wireframe_Site_e_Slides_v2`, de onde o sistema foi extraído |

Os tokens e os componentes são cópias reduzidas do que está no sistema (`tokens.css` e `components/bundle.css`), sem os tokens de slides, por exemplo. Se o sistema mudar, atualize esses dois blocos.

### Visual "Mesa"

O visual padrão recebe por cima o bloco `Visual "Mesa"`, no fim do `<style>`: um desktop retrô em duas cores (`#1F1D1E` e `#F4F2ED`), com fundo pontilhado, janelas de borda de 2 px e sombra dura, barra de título invertida, Pixelify Sans nos rótulos e Archivo nos textos. O bloco só muda a aparência e vale para `html:not([data-skin="fm"])`; apagar o bloco devolve o visual do sistema Portfólio. O visual "FM" não é afetado.

## Visual alternativo "FM" (cheat)

Existe um segundo visual, escondido, inspirado em sites de scrobble de música: topo escuro, vermelho como cor de ação, filtros numa coluna lateral e resultados em formato de parada. É responsivo e acessível (contraste AA, foco visível, alvos de toque de 44 px, mesma ordem para teclado e leitor de tela).

Para ligar ou desligar:

- digite **scrobble** (ou **lastfm**) na busca e aperte Enter;
- ou clique (ou toque) **5 vezes seguidas no título Track Finder**, em até 2 segundos;
- ou use o código Konami fora de um campo de texto: ↑ ↑ ↓ ↓ ← → ← → B A;
- ou abra o site com `?skin=fm` (e `?skin=padrao` para voltar).

No visual FM aparece o botão **Visual padrão** no topo, para sair sem precisar do código. A escolha fica salva no navegador.

O CSS fica no bloco `Visual alternativo "FM"`, no fim do `<style>`, e só vale com `html[data-skin="fm"]`; o visual padrão não muda.

Criado por [www.ltandrade.com](https://www.ltandrade.com).
