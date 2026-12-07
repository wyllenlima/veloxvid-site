# VeloxVid — Design Brief · Landing Page

> **Nota (07/12/2026):** a identidade visual do site é a da marca **"Play veloz"**. As seções 3, 4 e 5 abaixo resumem a marca;
> a referência completa é `design/marca/BRAND-SITE.md`, e os valores estão em `assets/tokens.css` (variáveis `--vv-*`).
> A identidade anterior (azul `Velox`+`Vid`, glow, degradê, grain) saiu do site em 07/12/2026; os arquivos antigos estão em `design/marca-antiga/`.
> O produto, as seções da página e o texto (seções 1, 2, 6 e 7) estão superados: o conteúdo atual é o de `REVISAO-SITE-SEO-2026-11-22.md`.

---

## 1. Produto

**VeloxVid** é um app desktop Windows para criadores de conteúdo que usam IA.
Diferencial absoluto: **processamento 100% local** — nenhum áudio ou vídeo é enviado para a nuvem.
Monetizado por assinatura mensal (plano Free + Pro).

**URL de download:** `https://github.com/wyllenlima/VeloxVid-releases/releases/latest`
**Versão atual:** `1.0.29`
**Plataforma:** Windows 10/11 · 64-bit exclusivamente

---

## 2. Público-alvo

| Perfil | Detalhe |
|--------|---------|
| YouTubers brasileiros | Escalam produção com IA, precisam de velocidade |
| Podcasters | Querem transcrição rápida e precisa sem pagar por minuto |
| Criadores de conteúdo | Usam ferramentas como VEO3, precisam de automação |
| Nível técnico | Médio — instalam software, não são devs |

**Dor principal:** ferramentas de IA na nuvem cobram por uso, são lentas e expõem conteúdo sigiloso.
**Desejo:** produzir mais, gastar menos, manter privacidade.

---

## 3. Direção estética — OBRIGATÓRIO SEGUIR

### Estilo geral
> **"Play veloz"** — um play cortado em três fatias. Cada fatia é uma cena; juntas, o vídeo.
> Os cortes inclinam para a frente: velocidade.
> Preto, osso e um único destaque, o volt. Tudo chapado. Cada pixel tem propósito.

### O que torna INESQUECÍVEL
O visitante deve sentir que está olhando para **uma ferramenta séria, rápida e confiável** —
não mais um app genérico de IA. A sensação é de **controle e velocidade**.
O volt aparece pouco, e por isso pesa: no botão principal de cada seção, no destaque do título, no que está "ok".

### Regras que não podem ser quebradas
1. **Sempre os tokens** (`--vv-*`, de `assets/tokens.css`). Nada de cor escrita direto no código.
2. **Texto sobre volt é preto** (`--vv-on-destaque`). Nunca branco.
3. **Chapado:** sem degradê, sem glow (`box-shadow` colorido), sem neon, sem grain.
4. **"Ok" é volt** (`--vv-ok`). Erro é `--vv-erro`; alerta é `--vv-alerta` (âmbar).
5. **Um botão principal (volt) por seção.** Os outros são secundários (transparentes, com borda).
6. **Sem emoji.** Ícones de linha (Lucide), traço de 1,75 px, na cor do texto.
7. **Destaque que não é fundo** (borda, anel, barra, ponto, foco) usa `--vv-destaque-linha`.

Guia completo, com a tabela de tokens e os critérios de conferência: `design/marca/BRAND-SITE.md`.

---

## 4. Identidade visual

### Paleta de cores
As quatro cores da marca. No código entram só pelos tokens.
```
Volt     #C8FF3D   → destaque; usar pouco               --vv-destaque
Preto    #0A0A0A   → fundo da página                    --vv-superficie-0
Grafite  #1C1C1C   → superfícies elevadas               --vv-superficie-2
Osso     #F5F5F0   → texto sobre escuro                 --vv-texto-1
```
Os demais valores (superfícies, bordas, textos secundários, erro, alerta, raios, tempos de movimento)
estão em `assets/tokens.css`. A cópia de origem é `design/marca/tokens.css`; se a marca mudar, troque as duas.

### Logo
- Símbolo volt (o play fatiado) + `VELOXVID` em osso, sobre fundo escuro. O "Vid" de outra cor não existe mais.
- No site a logo é um SVG desenhado uma vez por página (`<symbol id="vv-logo">`) e usado com `<use>`.
  Com até 24 px de altura usa-se a versão de cortes largos, que é a que está no site (22 px no topo, 18 px no rodapé).
- O símbolo sozinho (`<symbol id="vv-mark">`) marca as barras de título das janelas desenhadas.
- Arquivos de origem: `design/marca/logo/`. Ícones do site: `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`,
  `assets/img/icon-192-v2.png`, `logo-v2.png`, `assets/img/og-cover-v2.jpg`.
- Imagem nova entra com nome novo (`-v2`, `-v3`…): `/assets/img/` fica 30 dias no cache do visitante.

### Tipografia
| Função | Fonte | Peso | Observação |
|--------|-------|------|-----------|
| Títulos / Display | **Bricolage Grotesque** | 700–800 | `letter-spacing: -0.03em` · editorial, forte |
| Corpo / UI | **DM Sans** | 300–500 | botões em 500 |
| Rótulos / Selos / Mono | **JetBrains Mono** | 400–500 | rótulos, selos, valores, versão |

> **Nunca usar:** Inter, Roboto, Arial, system-ui como fonte de títulos.
> As fontes são servidas do próprio domínio (`assets/fonts/`), sem chamada externa.

### Tom de voz
- Direto: "Crie mais." não "Aumente sua produtividade com soluções inovadoras"
- Confiante: afirmações, não perguntas
- Números concretos quando existirem
- O Robô produz; não fala em primeira pessoa
- Português BR coloquial mas profissional

---

## 5. Animações e microinterações

- **Transições curtas, de 120 a 200 ms** (`--vv-movimento-rapido`, `--vv-movimento-base`, `--vv-movimento-lento`), corte seco
- **Fade-up com IntersectionObserver** nas seções ao entrar na tela (12 px, uma vez)
- **Hover em cards:** `translateY(-2px)` + borda `--vv-destaque-borda`. Sem sombra colorida
- **Hero em três atos** (roteiro, cenas, vídeo pronto), com a onda de narração em `scaleY`
- **Só o ponto de status pulsa:** cor `--vv-ok`, 1,6 s, só opacidade (sem anel, sem brilho)
- **Nav** ganha fundo e desfoque ao rolar: `backdrop-filter: blur(20px)`
- **FAQ accordion** com transição de `max-height`
- **Botão principal:** volt com texto preto; no hover, `--vv-destaque-hover`. Sem sombra
- **Foco pelo teclado:** contorno de 2 px em `--vv-destaque-linha`
- Com "reduzir movimento" ligado no sistema, as animações param
- Sem animações excessivas — cada movimento tem significado

---

## 6. Estrutura da página (9 seções)

### [1] NAV
- Logo: símbolo volt + `VELOXVID` em osso (ver seção 4)
- Links: Ferramentas · Como funciona · Planos · FAQ
- CTA: botão principal (volt, texto preto)
- Fixo no topo, glassmorphism ao scroll

### [2] HERO
- **Headline:** "Crie mais. Envie zero para a nuvem."
- **Sub:** VeloxVid processa seus áudios e vídeos com IA diretamente no seu computador.
- **CTA primário:** "↓ Baixar Grátis"
- **CTA secundário:** "Ver planos →"
- **Badge animado:** `● WINDOWS · IA LOCAL · SEM ENVIO DE DADOS`
- **Visual direito:** mockup de janela do app estilo macOS/Windows com waveform animado e transcrição em tempo real
- **Nota:** `Windows 10/11 · 64-bit · v1.0.29`
- Fundo chapado atrás do mockup (o degradê radial azul saiu com a marca nova)

### [3] TRUST BAR
- Barra fina entre hero e features
- 4 itens: `⚡ Processamento 100% local` · `∞ Sem limite de arquivos` · `🔄 Atualização automática` · `🎬 MP3 · WAV · MP4 · M4A`
- Separadores verticais sutis

### [4] FERRAMENTAS (Features)
- Label: `// ferramentas`
- Título: "Tudo que você precisa, em um só lugar"
- Grid 3 colunas com 5 cards (o 4º ocupa 2 colunas)
- Cada card: ícone de linha + título bold + descrição 2 linhas + tags monospace

| # | Nome | Ícone | Tags |
|---|------|-------|------|
| 1 | Transcrição Inteligente | 🎙 | faster-whisper · 100% offline · timestamps |
| 2 | Gerador de Roteiro VEO3 | ✍️ | Google VEO3 · prompts otimizados |
| 3 | Gerador de Vídeos VEO3 | 🎥 | batch processing · API VEO3 |
| 4 | Títulos, Descrição & Thumbnails | 📝 | LLM local · SEO YouTube · thumbnails · metadados |
| 5 | Conversor .JSON | ⚙️ | JSON · utilitário |

### [5] COMO FUNCIONA (Steps)
- Label: `// como funciona`
- Título: "Três passos. Conteúdo pronto."
- 3 steps com número circulado
- Linha horizontal conectando os números
- 1. Instale o VeloxVid → 2. Importe áudio ou vídeo → 3. Deixe a IA trabalhar

### [6] PRIVACIDADE (IA Local)
- Card largo, fundo ligeiramente diferente
- Lado esquerdo: título + lista de 4 checks (volt)
- Lado direito: comparativo visual VeloxVid (LOCAL, pontos volt) vs Ferramentas na nuvem (CLOUD, dots apagados)
- Mensagem central: **"Seus dados ficam no seu computador."**

### [7] PLANOS (Pricing)
- Label: `// planos`
- Título: "Comece de graça. Escale quando quiser."
- 2 cards lado a lado, max-width 760px centralizado
- **Free:** Grátis · Transcrição + Conversor JSON
- **Pro:** R$ — /mês · Badge "Mais popular" · Todas as ferramentas + Suporte prioritário
- CTA Free: "Baixar grátis" (outline) · CTA Pro: "Assinar agora" (botão principal, volt)

### [8] FAQ (Acordeão)
- 7 perguntas, abertura suave
1. O VeloxVid funciona sem internet?
2. Quais formatos de arquivo são suportados?
3. Precisa de GPU potente para rodar?
4. Como funciona a atualização automática?
5. Meus arquivos são enviados para algum servidor?
6. Em quais sistemas operacionais roda?
7. Posso cancelar a assinatura a qualquer momento?

### [9] CTA FINAL
- Faixa chapada (`--vv-superficie-1`), sem degradê
- Título: "Comece agora. É grátis."
- CTA: "↓ Baixar VeloxVid Grátis" + "Ver plano Pro →"
- Nota: `Windows 10/11 · 64-bit · v1.0.29 · Atualização automática incluída`

### [10] FOOTER
- Logo + links (Termos · Privacidade · Contato · GitHub)
- `© 2026 VeloxVid · contato@veloxvid.com`
- Fonte mono pequena

---

## 7. Diferenciais para o copywriting

| Diferencial | Copy sugerido |
|-------------|---------------|
| IA local | "Seus áudios nunca saem do seu HD" |
| Sem limite | "Processa quantos arquivos quiser, sem contador" |
| Velocidade | "faster-whisper otimizado para CPU — rápido mesmo sem GPU" |
| Tudo em um | "Do áudio bruto ao título do YouTube em minutos" |
| Auto-update | "Sempre na versão mais recente, sem esforço" |

---

## 8. Assets disponíveis

- [x] Paleta de cores definida
- [x] Fontes definidas (Bricolage Grotesque + DM Sans + JetBrains Mono)
- [x] Copy das seções definido
- [x] Link de download: `https://github.com/wyllenlima/VeloxVid-releases/releases/latest`
- [x] Versão: `1.0.29`
- [x] Logo SVG e ícones da marca "Play veloz" (`design/marca/`)
- [ ] Screenshot real do app (usar mockup coded)
- [ ] Preço do plano Pro (usar `—` por enquanto)

---

## 9. Restrições técnicas

- HTML + CSS + JS vanilla (sem framework de build)
- Deploy via Cloudflare Workers (arquivo único `index.html`)
- Fontes servidas do próprio domínio (`assets/fonts/`)
- Sem dependências externas
- Responsivo: mobile (360px+) · tablet (768px+) · desktop (1100px max-width)
- `<meta name="theme-color" content="#0A0A0A">` obrigatório
- Acessibilidade: contraste mínimo WCAG AA nos textos principais
