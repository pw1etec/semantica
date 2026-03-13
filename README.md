# 🧭 Guia Prático de **Tags Semânticas** em HTML5

> Semântica é sobre **significado**. Quando você usa a tag certa, o navegador, leitores de tela e buscadores entendem **o que** é cada pedaço da sua página — não só **como** ela parece.

---

## 🌐 Landmarks (marcos) principais da página

Use **um** de cada onde fizer sentido. Esses marcos ajudam navegação por teclado e leitores de tela.

* `<header>` — Cabeçalho de **uma página** ou **seção** (pode ter logo, título, busca, nav).
* `<nav>` — Conjunto de **links de navegação** (menu principal, breadcrumbs, paginação).
* `<main>` — **Conteúdo principal** da página (único por página).
* `<section>` — **Seção temática** do documento (com título próprio).
* `<article>` — Conteúdo **independente** e **reutilizável** (post, card de notícia, comentário).
* `<aside>` — Conteúdo **relacionado**, porém secundário (sidebar, box de links, anúncios).
* `<footer>` — Rodapé de **página** ou **seção** (autor, direitos, links, contatos).

> Regra de ouro: se você puder **recortar e colar** aquele bloco em outro lugar e ele ainda fizer sentido sozinho, tende a ser um `<article>`. Se é um **tópico** dentro de algo maior, tende a ser `<section>`.

---

## 🧩 Estrutura semântica típica (exemplo completo)

```html
<body>
  <header>
    <h1>Jornal Tech</h1>
    <nav aria-label="Principal">
      <ul>
        <li><a href="/">Início</a></li>
        <li><a href="/noticias">Notícias</a></li>
        <li><a href="/guias">Guias</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h2>HTML Semântico na Prática</h2>
        <p><time datetime="2025-08-22">22 ago 2025</time> • por <a href="/autor/alessandro">Alessandro</a></p>
      </header>

      <p>Usar as tags certas melhora acessibilidade e SEO.</p>

      <figure>
        <img src="semantica.png" alt="Diagrama mostrando a estrutura semântica de uma página">
        <figcaption>Estrutura semântica típica de uma página.</figcaption>
      </figure>

      <section>
        <h3>Quando usar &lt;section&gt;?</h3>
        <p>Para agrupar conteúdo por tema, com um <strong>título</strong> próprio.</p>
      </section>

      <section>
        <h3>Quando usar &lt;article&gt;?</h3>
        <p>Para conteúdo que se sustenta sozinho (post, card de produto, comentário).</p>
      </section>

      <footer>
        <p>Categorias: <a href="/guias">Guias</a></p>
      </footer>
    </article>

    <aside aria-label="Relacionado">
      <h2>Mais lidos</h2>
      <ul>
        <li><a href="/guia-css-grid">Guia CSS Grid</a></li>
        <li><a href="/accessibility">Acessibilidade essencial</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <address>
      Contato: <a href="mailto:contato@jornalt.tech">contato@jornalt.tech</a>
    </address>
    <small>&copy; 2025 Jornal Tech</small>
  </footer>
</body>
```

---

## 🏷️ Semântica em nível de texto (inline)

* `<h1>…<h6>` — Hierarquia de títulos (um **H1 por página** é boa prática).
* `<p>` — Parágrafo.
* `<strong>` — Ênfase **forte** (importância).
* `<em>` — Ênfase **leve** (entonação).
* `<a href>` — Link (use textos descritivos, evite “clique aqui”).
* `<time datetime="2025-08-22">22 ago 2025</time>` — Data/hora legível por máquina.
* `<abbr title="Cascading Style Sheets">CSS</abbr>` — Abreviações.
* `<code>`, `<pre>`, `<kbd>` — Código, bloco pré-formatado, entrada de teclado.
* `<blockquote cite="…">` — Citação em bloco; `<q>` para citação curta.
* Listas: `<ul>`, `<ol>`, `<li>`; definição: `<dl>`, `<dt>`, `<dd>`.
* Imagens acessíveis: `<img alt="descrição objetiva">` (descreva função, não só aparência).

---

## 🧠 Section vs Article (decisão rápida)

| Pergunta                                                         | Se “sim”, use                              |
| ---------------------------------------------------------------- | ------------------------------------------ |
| Faz sentido **fora do contexto** (pode ser distribuído por RSS)? | `<article>`                                |
| É apenas um **tópico** dentro de algo maior?                     | `<section>`                                |
| Precisa de **título próprio**? (quase sempre)                    | Ambos, mas `<section>` **deve** ter título |
| É conteúdo **auxiliar** ao principal?                            | `<aside>`                                  |
| É cabeçalho/rodapé **do documento** ou **da seção**?             | `<header>` / `<footer>`                    |

---

\##♿ Acessibilidade: boas práticas rápidas

* **Landmarks únicos**: use **um** `<main>` e mantenha `<nav>` com `aria-label` quando houver mais de um.
* **Títulos em ordem**: não “pule” níveis sem motivo (ex.: de `h2` para `h4`).
* **Links descritivos**: “Baixar guia de HTML (PDF)” > “clique aqui”.
* **Imagens**: `alt` significativo; se for decorativa, `alt=""`.
* **Formulários**: sempre `label` associado a `input` por `for`/`id`.
* **Foco visível**: não remova outline sem substituição adequada.

---

## 🔍 SEO (sem truque, só semântica)

* **Um H1** que resume a página; subtítulos com `h2`–`h4`.
* **`<title>`** e **`<meta name="description">`** bem escritos.
* Use `<article>` para conteúdos publicáveis; `<time>` com `datetime`.
* **`<figure>` + `<figcaption>`** para mídia com legenda.
* Marcação estruturada (JSON-LD) pode complementar, mas **semântica já ajuda muito**.

---

## 🧱 Quando usar `<div>`?

* Quando **não existir** uma tag semântica apropriada.
* Para **hooks** de layout/componente (ex.: container com grid/flex).
* Evite “divite”: excesso de `<div>` sem significado.

---

## 🧪 Padrões de uso (micro-exemplos)

### Cabeçalho da página

```html
<header>
  <a href="/" aria-label="Página inicial">
    <img src="logo.svg" alt="Jornal Tech">
  </a>
  <nav aria-label="Principal">…</nav>
</header>
```

### Post com autor e data

```html
<article>
  <header>
    <h2>Por que HTML semântico importa</h2>
    <p>por <a href="/alessandro">Alessandro</a> — <time datetime="2025-08-22">22/08/2025</time></p>
  </header>
  <p>…</p>
  <footer>
    <a href="#comentarios">12 comentários</a>
  </footer>
</article>
```

### Sidebar relacionada

```html
<aside aria-label="Conteúdo relacionado">
  <h2>Leituras sugeridas</h2>
  <ul>…</ul>
</aside>
```

---

## 🧯 Erros comuns (e como evitar)

* ❌ Usar `<section>` sem título → ✅ sempre inclua `h2/h3…`.
* ❌ Ter mais de um `<main>` → ✅ apenas um por página.
* ❌ Usar `<article>` para qualquer bloco → ✅ só se for independente.
* ❌ Trocar `<button>` por `<div>` clicável → ✅ use `<button>` (acessível por padrão).
* ❌ Imagens sem `alt` → ✅ `alt` descritivo ou `alt=""` se decorativa.

---

## ✅ Checklist rápido antes de publicar

* [ ] Existe **um** `<main>`?
* [ ] Títulos em hierarquia (`h1` → `h2` → …)?
* [ ] Seções têm **título**?
* [ ] Navegações marcadas com `<nav>` (e `aria-label` se várias)?
* [ ] Imagens com `alt` correto?
* [ ] Links descritivos?
* [ ] Formulários com `label`?
* [ ] Nada que deveria ser `<button>` está como `<div>`?

---

## 🎁 Snippet de “esqueleto semântico” reutilizável

```html
<header>
  <h1>Título do Site</h1>
  <nav aria-label="Principal">…</nav>
</header>

<main>
  <article>
    <header><h2>Título do conteúdo</h2></header>
    <section>
      <h3>Subtítulo</h3>
      <p>Conteúdo…</p>
    </section>
    <footer>…</footer>
  </article>

  <aside aria-label="Relacionado">…</aside>
</main>

<footer>
  <address>Contato: <a href="mailto:contato@site.com">contato@site.com</a></address>
  <small>&copy; 2025 — Todos os direitos reservados.</small>
</footer>
```

---

Se quiser, eu transformo esse guia em **PDF bonitão** com capa/índice pro Teams ou deixo como **canvas** pra você editar com a turma. Quer nesse formato?
