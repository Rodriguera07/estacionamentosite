# Erivan Estacionamento — contexto do projeto

Site institucional de página única para um estacionamento de praia em Bertioga (SP). HTML, CSS e JavaScript puros em `index.html`. **Sem build, sem npm, sem framework, sem TypeScript.** Se uma tarefa parecer pedir React, Tailwind ou um bundler, resolva em HTML/CSS/JS e explique por quê — não introduza dependências.

## Estrutura

```
index.html          página inteira: <style> no <head>, markup, <script> no fim do <body>
assets/             imagens, vídeo, favicon
```

O `index.html` é dividido por comentários de seção em caixa alta (`HEADER`, `HERO`, `TRUST`, `SOBRE`, `SERVIÇOS`, `PREÇOS`, `GALERIA`, `VISTA AÉREA`, `LOCALIZAÇÃO`, `CTA FINAL`, `FOOTER`). Ao adicionar uma seção, siga o mesmo padrão de comentário e registre-a na navegação do header, no menu mobile e no rodapé. Não existe seção de FAQ hoje — não crie uma sem pedido explícito e fatos reais para preenchê-la.

Arquivos fora de `index.html`, `assets/`, `vercel.json` e `.vercelignore` não fazem parte do site publicado — o `.vercelignore` exclui explicitamente tudo que não é conteúdo do site (docs internas, pastas de skills) do deploy na Vercel. Se criar um arquivo novo na raiz que não deva ser público, adicione-o ao `.vercelignore`.

---

## Fatos do negócio

Estes são os dados reais. Não invente nem altere nenhum deles sem que eu peça.

| | |
|---|---|
| Nome | Erivan Estacionamento |
| Desde | 2013 |
| Endereço | Av. Tomé de Souza, 3489 — Rio da Praia, Bertioga-SP, CEP 11256-005 |
| Referência | Ao lado do Sesc Bertioga, de frente para a faixa de areia |
| Horário | Todos os dias, das 08h às 18h (período fechado) |
| Preço carro | R$ 70 por período |
| Preço moto | R$ 40 por período |
| Vagas | 50, numeradas |
| WhatsApp | (13) 99727-8944 → `https://wa.me/5513997278944` |
| Instagram | @erivanestacionamento |

**Incluso no valor:** vaga numerada em pátio murado, banheiros, duchas, pulseira de acesso impermeável, acessibilidade para PCD.

**Regra da pulseira (corrigida em 2026-12-07):** a pulseira fica com o cliente durante toda a permanência e só é retirada na saída final. **Não é entra-e-sai livre** — é uma entrada e uma saída, não várias idas e vindas pelo portão.

### Nunca escreva no site

- **Seguro, cobertura, indenização, "carro segurado"** — removido de propósito de todas as seções em 2026-09-07. Não reintroduza em nenhuma redação, FAQ, meta tag ou texto de botão.
- Vigilância 24h, câmeras, monitoramento, segurança armada, pernoite, formas de pagamento, política de cancelamento — nada disso foi confirmado.
- Qualquer promessa de disponibilidade ("vaga garantida", "sempre tem vaga"). A vaga se confirma no WhatsApp.

Se um texto novo precisar de um fato que não está na tabela acima, **pergunte antes de escrever**. Preencher lacuna com suposição plausível é o pior erro possível aqui: é um negócio real e o texto vira promessa ao cliente.

---

## Design system

Todos os valores vivem no bloco `:root` do `<style>`. **Use sempre a variável, nunca o hex literal.**

### Cores

```css
--ink:#071a19   --ink-1:#0c2523   --ink-2:#123330   --ink-3:#1a423d   /* fundos, do mais profundo ao mais claro */
--sand:#f4ebdb  --sand-2:#cbd8d2  --sand-3:#93a9a3                     /* texto: principal, secundário, legenda */
--gold:#f0b429  --gold-2:#ffd166  --gold-deep:#a8710a                  /* acento da marca */
--surf:#7fd4c1                                                          /* estado positivo: "aberto agora" */
--red:#c0392b                                                           /* uso pontual */
--paper:#f5ede0 --paper-2:#ebdfcc --paper-ink:#0c2523 --paper-mut:#5d716b  /* seção clara (preços) */
--line:rgba(244,235,219,.13)  --line-2:rgba(244,235,219,.24)           /* bordas no escuro */
--line-dark:rgba(12,37,35,.14)                                          /* bordas no claro */
```

O site é **dark-first e tema único**: é a identidade da marca, não acompanha o tema do sistema. Não adicione `prefers-color-scheme` nem alternador de tema.

Sobre fundo claro (`.paper`, usado na seção de preços), troque os tokens de texto e borda pelos de papel — `--sand` sobre `--paper` é ilegível. Classes auxiliares: `.eyebrow.on-paper`, `.lede.on-paper`.

### Tipografia

```css
--disp:'Archivo'          /* títulos e botões — 700/800, letter-spacing negativo */
--body:'Instrument Sans'  /* texto corrido */
--mono:'JetBrains Mono'   /* dados: horário, CEP, telefone, preços, eyebrows, legendas */
```

Regras: títulos sempre com `text-wrap: balance`; texto corrido com no máximo ~56 caracteres de largura (`.lede` já faz isso); todo número que se alinha em coluna leva `font-variant-numeric: tabular-nums`; eyebrows e labels em caixa alta levam `letter-spacing` entre `.16em` e `.2em`.

O `--mono` sinaliza "isto é um dado verificável". Não use por estética em texto corrido.

### Escala e espaçamento

Tamanhos fluidos com `clamp(mínimo, vw, máximo)`. Espaçamento entre irmãos com `gap` em flex/grid — **não** com `margin` por elemento. Padding lateral pelo `--pad`, largura máxima pelo `--maxw`, raios por `--r` / `--r-lg`.

### Componentes existentes

Antes de criar algo novo, reaproveite: `.btn` (com `.btn-primary`, `.btn-ghost`, `.btn-dark`), `.eyebrow`, `.svc` (card de serviço), `.price` (card de preço, tema claro dentro da seção `.pricing`), `.loc-card`, `.gal-item` (galeria), `.chatbox`/`.chat-fab`.

Nem todo bloco é card. Borda, fundo, raio e sombra dizem "objeto separado" — gaste isso onde há hierarquia de verdade, não em tudo.

---

## Interação

O site tem um sistema de movimento coerente. Ao adicionar algo, encaixe nele em vez de inventar um efeito novo.

- **Curva padrão:** `--ease` (`cubic-bezier(.22,.61,.36,1)`). Transições entre 250ms e 450ms; entradas de seção em 800ms.
- **Entrada por scroll:** a classe `.reveal` (com `.in` quando visível e `data-d="1|2|3"` para escalonar) já é controlada por um `IntersectionObserver`. Sem JavaScript o conteúdo aparece normalmente — mantenha assim.
- **Hero sempre visível no primeiro quadro.** O hero usa `.reveal.in` direto no HTML (sem esperar scroll) — nada acima da dobra pode começar oculto esperando o observer.
- **`prefers-reduced-motion`** já desliga tudo num bloco no fim do CSS. Qualquer animação nova precisa estar coberta por ele.
- **Foco visível** em todo controle (`:focus-visible` global já cobre; não remova outline sem substituir).

---

## JavaScript

Um único bloco `<script>` no fim do `<body>`, ES6+ direto no navegador (const/arrow/template strings), sem transpilação nem bibliotecas.

Blocos existentes, nesta ordem: header sólido + scrollspy no scroll → menu mobile → vídeo do hero (mute toggle + pausa via `IntersectionObserver` quando sai da tela) → vídeo aéreo (pausa quando sai da tela) → contadores animados (`[data-count]`, também via `IntersectionObserver`) → lightbox da galeria (lê `--img1/2/3` do `:root` para montar o `src`) → preço do carro por data (tabela de datas fixas, só atualiza o número no card `.price.feat .val`) → widget de chat de reserva.

### Tabela de preço por data (carro)

O preço do carro em `#precos` é calculado no cliente, pela data local do navegador, comparando com datas fixas no código (não é configurável por painel). Hoje:

| Período | Preço carro |
|---|---|
| até 24/12/2026 | R$ 70 (padrão, já escrito no HTML) |
| 25/12/2026 a 30/12/2026 | R$ 80 |
| 31/12/2026 e 01/01/2027 | R$ 100 |
| 02/01/2027 em diante | R$ 80 (fixo, permanente) |

O preço da **moto não muda nunca** — fica R$ 40 em todos os períodos acima. Se o dono pedir pra mudar essas datas/valores de novo, edite só as três comparações de data no bloco `/* preço do carro por período */` do `<script>`; não toque no preço da moto sem ele pedir explicitamente.

Não existe lógica de horário de funcionamento/fuso horário no site hoje — não presuma que ela existe nem a remova achando que é redundante.

**O widget de chat** (`chat reservation widget`, IIFE perto do fim do script) é um assistente passo a passo (tipo → nome → veículo → placa → data) que valida a placa com regex (`/^[A-Z]{3}[0-9][A-Z0-9][0-9]{2}$/`) e no fim monta um link `https://wa.me/5513997278944?text=...` com os dados preenchidos. Os botões "Reservar vaga de carro/moto" nos cards de preço (`data-tipo="carro|moto"`) abrem esse chat já com o tipo pré-selecionado, em vez de ir direto pro WhatsApp. Os outros botões "Reservar" (header, hero, CTA final) vão direto para um link `wa.me` com mensagem fixa. Se mudar preço, tipo de vaga ou textos de mensagem, atualize os dois caminhos.

---

## Voz do texto

Português do Brasil, informal e direto, como o dono falaria com um cliente na praia. Frases curtas. Segunda pessoa ("você chega, deixa o carro"). Concreto no lugar de vago: "poucos passos até a areia" em vez de "localização privilegiada".

Evite jargão de marketing — "soluções", "experiência única", "excelência", "comodidade". Botões dizem o que acontece: "Reservar no WhatsApp", não "Saiba mais".

---

## Antes de dar uma tarefa por concluída

1. Abriu no navegador e olhou de fato o resultado.
2. Conferiu em 1440px, ~900px e 390px de largura.
3. Nada de texto cortado, nada de rolagem horizontal no `body`.
4. Contraste legível em ambos os fundos (escuro e `.paper`).
5. Console sem erros.
6. Nenhum fato novo inventado, nenhuma menção a seguro.

## SEO

Hoje o `<head>` só tem `charset`, `viewport` e `<title>` — não há meta description, Open Graph, canonical nem JSON-LD ainda. Se for adicionar isso, pergunte antes de escrever a descrição (é texto de marketing, mesma regra de "não inventar fato"). Se algum dia existir JSON-LD `ParkingFacility`, mantenha endereço/telefone/horário sincronizados com a tabela de fatos acima.

## Performance

`index.html` deve ficar abaixo de ~150 KB de HTML/CSS/JS. **Hoje ele não cumpre isso**: há três imagens grandes (`--img1`, `--img2`, `--img3`) embutidas como base64 direto no CSS, deixando o arquivo com quase 1 MB. Isso é dívida técnica conhecida, não um padrão a seguir — não embuta imagem ou vídeo novo em base64, tudo vai para `assets/`. Imagens novas: no máximo 1600px de largura e ~250 KB. Vídeo sem áudio, `preload="metadata"`, com `poster`. Mantenha a estética do chatbox ao mexer nele.
