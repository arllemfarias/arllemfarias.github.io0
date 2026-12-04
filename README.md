# Arllem Farias — Academic Portfolio

**Bilingual academic portfolio and technical resource website**, built with [Jekyll](https://jekyllrb.com/) and published with [GitHub Pages](https://pages.github.com/).

Website: <https://arllemfarias.github.io>

This repository contains the source files for the English and Portuguese versions of the website. It includes profile and research pages, project/tutorial/resource indexes, and Jekyll collections for individual entries.

---

## Table of contents

- [Overview](#overview)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Pages and routes](#pages-and-routes)
- [How the site is assembled](#how-the-site-is-assembled)
- [Local development](#local-development)
- [Build the website](#build-the-website)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [Manage website content](#manage-website-content)
- [Bilingual content](#bilingual-content)
- [Images, icons, and styles](#images-icons-and-styles)
- [Configuration reference](#configuration-reference)
- [Maintenance checklist](#maintenance-checklist)
- [License](#license)

## Overview

The website is hosted at `https://arllemfarias.github.io`.

Current sections:

- Home
- About
- Research
- Projects
- Tutorials
- Templates & Resources

The site has separate English (`en/`) and Portuguese (`pt/`) pages. The root `index.html` redirects visitors to `/en/`.

The Projects, Tutorials, and Templates pages are collection indexes. They automatically list matching entries from their corresponding Jekyll collections.

## Technology stack

| Technology | Role |
|---|---|
| GitHub Pages | Hosting and deployment |
| Jekyll | Static site generator |
| Liquid | Layouts, includes, loops, and template logic |
| Markdown | Page and collection content |
| Kramdown | Markdown processor |
| Ruby and Bundler | Local dependency management and development |
| CSS | Layout, typography, colors, and responsive styling |
| Inline SVG | Homepage navigation-card icons |

The `Gemfile` declares the `github-pages` gem to provide a GitHub Pages-compatible Jekyll environment for local development. The homepage icons are embedded as SVG in the Markdown pages; no icon CDN or JavaScript framework is required by the current source.

## Repository structure

```text
arllemfarias.github.io/
├── _config.yml
├── Gemfile
├── README.md
├── index.html
│
├── _includes/
│   └── inner-header.html
│
├── _layouts/
│   ├── default.html
│   └── item.html
│
├── _projects/
│   └── example-project.md
├── _templates/
│   └── example-template.md
├── _tutorials/
│   └── example-tutorial.md
│
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
│       └── my-photo.png
│
├── en/
│   ├── index.md
│   ├── about.md
│   ├── research.md
│   ├── projects.md
│   ├── tutorials.md
│   └── templates.md
│
└── pt/
    ├── index.md
    ├── about.md
    ├── research.md
    ├── projects.md
    ├── tutorials.md
    └── templates.md
```

### Directory and file responsibilities

| Path | Responsibility |
|---|---|
| `_config.yml` | Site metadata, permalink rules, collection definitions, defaults, plugins, and excluded files |
| `Gemfile` | Ruby dependency declaration for local development |
| `index.html` | Redirect from the domain root to `/en/` |
| `_layouts/default.html` | Base HTML document, stylesheet, shared internal header, page content, and footer |
| `_layouts/item.html` | Article wrapper used for individual collection entries |
| `_includes/inner-header.html` | Shared navigation header for internal pages |
| `_projects/` | Markdown documents belonging to the Projects collection |
| `_tutorials/` | Markdown documents belonging to the Tutorials collection |
| `_templates/` | Markdown documents belonging to the Templates collection |
| `assets/css/style.css` | Shared homepage and internal-page styling |
| `assets/images/` | Website image assets, including the profile image |
| `en/` | English pages |
| `pt/` | Portuguese pages |

## Pages and routes

| Section | English route | Portuguese route |
|---|---|---|
| Home | `/en/` | `/pt/` |
| About | `/en/about/` | `/pt/about/` |
| Research | `/en/research/` | `/pt/research/` |
| Projects index | `/en/projects/` | `/pt/projects/` |
| Tutorials index | `/en/tutorials/` | `/pt/tutorials/` |
| Templates index | `/en/templates/` | `/pt/templates/` |

The root `/` redirects to `/en/`.

Individual collection entries are generated using the permalink patterns in `_config.yml`:

- Projects: `/projects/<document-name>/`
- Tutorials: `/tutorials/<document-name>/`
- Templates: `/templates/<document-name>/`

Collection item URLs are not language-prefixed. The `lang` front-matter field controls which language index lists an item; it does not create a translated URL automatically.

## How the site is assembled

### Base layout

`_layouts/default.html` defines the HTML document and common page structure. It:

1. Sets the document language using `page.lang` (defaulting to English).
2. Loads `assets/css/style.css`.
3. Includes `_includes/inner-header.html` on pages other than `/en/` and `/pt/`.
4. Renders the page body through `{{ content }}`.
5. Displays the footer and external profile links.

The homepages contain their own navigation and hero sections, which is why the shared internal header is skipped for those two routes.

### Collection item layout

`_layouts/item.html` uses `layout: default` and wraps each collection document in an article. It displays the document category (or collection name), title, optional summary, and Markdown content.

### Collections

`_config.yml` defines three collections with `output: true`:

- `projects`
- `tutorials`
- `templates`

Each collection document becomes an individual generated page. The collection index pages use Liquid loops to sort entries by date (newest first) and include only entries whose `lang` value matches the page language.

## Local development

### Prerequisites

Install Ruby, RubyGems, and Bundler. Use a Ruby version compatible with the GitHub Pages dependency set.

Check the tools:

```bash
ruby --version
gem --version
bundle --version
```

### Install dependencies

Run these commands from the repository root:

```bash
bundle install
```

Bundler reads the `Gemfile` and installs the dependencies required for a local GitHub Pages-compatible build.

### Start the local server

```bash
bundle exec jekyll serve
```

Then open:

<http://localhost:4000>

Stop the server with `Ctrl+C`.

## Build the website

Generate the static site without starting the development server:

```bash
bundle exec jekyll build
```

Jekyll writes the generated website to `_site/`.

For more diagnostic output:

```bash
bundle exec jekyll build --verbose
```

Do not edit `_site/` manually. It is generated output; make changes to the source files and rebuild.

## Deploy with GitHub Pages

This repository is intended to be the GitHub user-site repository named `arllemfarias.github.io`.

1. Push the project contents to the `main` branch of the `arllemfarias/arllemfarias.github.io` repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`.
5. Save the settings.
6. Monitor the deployment in the repository's **Actions** tab or Pages settings.

After a successful deployment, the site is available at:

<https://arllemfarias.github.io>

If deployment fails, inspect the GitHub Pages build log. It normally identifies the Jekyll, Liquid, plugin, or dependency error that prevented publication.

## Manage website content

### Edit a regular page

Edit the appropriate Markdown file under `en/` or `pt/`. For example:

- `en/about.md` — English About page.
- `pt/about.md` — Portuguese About page.
- `en/research.md` — English Research page.
- `pt/research.md` — Portuguese Research page.

Most internal pages use YAML front matter similar to:

```yaml
---
layout: default
lang: en
title: "About"
description: "A short description of the page."
---
```

The `lang` field is used by the shared header and collection index filtering. The `description` field is descriptive metadata in the source; it will be exposed as an SEO description only when the SEO plugin is invoked in the page head.

### Add a project

Create a Markdown file inside `_projects/`, for example `_projects/pemfc-air-supply.md`:

```yaml
---
title: "PEM Fuel Cell Air Supply"
lang: en
summary: "Modeling and control of a PEM fuel cell air supply subsystem."
category: "Fuel cell systems"
date: 2026-12-04
---

## Overview

Describe the motivation, objectives, scope, and context.

## Methodology

Describe the models, methods, software, and validation approach.

## Results

Present the main results, figures, tables, and conclusions.

## Resources

- [Source code](https://github.com/your-account/your-repository)
```

The document is automatically generated as a collection item and appears in the English Projects index because `lang: en`.

### Add a tutorial

Create a Markdown file in `_tutorials/`, for example `_tutorials/matlab-state-estimation.md`. Use the same front-matter structure (`title`, `lang`, `summary`, `category`, and `date`).

A useful tutorial structure is:

- Overview and expected outcome
- Prerequisites
- Theoretical background
- Implementation
- Example or validation
- References

### Add a template or technical resource

Create a Markdown file in `_templates/`, for example `_templates/matlab-function-template.md`. Describe:

- What the resource is for.
- Required software and versions.
- Included files.
- Installation or usage instructions.
- Limitations and license, if applicable.
- Download or source-code links.

### Collection front matter

The collection listing pages rely on `lang`. Use:

```yaml
lang: en
```

for English entries, or:

```yaml
lang: pt
```

for Portuguese entries.

If an item must be available in both languages, create separate language-specific collection documents (with distinct filenames/permalinks) or implement an explicit translation mechanism. The current collection configuration does not automatically translate documents.

## Bilingual content

The website stores translated pages separately:

- English content in `en/`.
- Portuguese content in `pt/`.

When changing a regular page, update its counterpart in the other language and preserve consistent navigation and meaning.

The `translation_en` and `translation_pt` fields currently present in some page front matter are not read by the current templates. The header currently constructs language-switch URLs by replacing `/en/` with `/pt/` or vice versa. This works for the regular language-prefixed pages. It does not map collection item pages, because collection routes do not contain `/en/` or `/pt/`.

## Images, icons, and styles

### Profile image

The homepages reference:

`assets/images/my-photo.png`

To replace the image, either keep this filename or update the `src` in both `en/index.md` and `pt/index.md`. The current `alt` text still describes the image as a generic placeholder; update it to an accurate, useful description when the final portrait is in place.

### CSS

The shared stylesheet is `assets/css/style.css`. It contains styles for:

- Site shell and page background.
- Header and navigation.
- Homepage hero and profile image.
- Skill/technology tags.
- Homepage cards and SVG icon containers.
- Footer.
- Internal content pages and Markdown elements.
- Responsive layouts for smaller screens.

### Icons

The homepage cards contain inline SVG markup. Their artwork is embedded in `en/index.md` and `pt/index.md`, so the site does not need an external Lucide script or icon stylesheet to display them.

## Configuration reference

The `_config.yml` file defines:

- Site title, description, canonical URL, and base URL.
- Kramdown as the Markdown processor.
- `pretty` permalink behavior.
- The three Jekyll collections and their output URL patterns.
- `item` as the default layout for collection documents.
- `jekyll-feed` and `jekyll-seo-tag` plugins.
- Files excluded from the generated website.

The configuration sets `kramdown.math_engine: mathjax`. If mathematical notation is added, verify that the MathJax JavaScript is loaded by the generated page; the current base layout does not itself include a MathJax script tag.

The plugins are listed in configuration. To make their output available in the page head, add the relevant plugin template tags (for example, `{% seo %}` and `{% feed_meta %}`) to `_layouts/default.html`.

## Maintenance checklist

Before publishing a significant change:

- [ ] Run `bundle exec jekyll build` successfully.
- [ ] Check `/en/` and `/pt/`.
- [ ] Check all homepage card links.
- [ ] Check internal navigation in both languages.
- [ ] Check language switching on regular pages.
- [ ] Check collection index filtering for `lang: en` and `lang: pt`.
- [ ] Open at least one individual item from each collection.
- [ ] Verify the profile image and its alternative text.
- [ ] Check the site at desktop, tablet, and mobile widths.
- [ ] Verify GitHub, ORCID, Google Scholar, and LinkedIn links.
- [ ] Confirm the GitHub Pages deployment succeeds.

## License

No `LICENSE` file is included in the current project archive. Without an explicit license, visitors should not assume that the source code or content is licensed for reuse. Add a license file if you want to grant specific reuse and redistribution permissions.

---

# Português

## Portfólio acadêmico — Arllem Farias

Este repositório contém o código-fonte do site pessoal e portfólio acadêmico publicado em:

<https://arllemfarias.github.io>

O projeto utiliza **Jekyll** e **GitHub Pages**, com conteúdo em inglês e português.

### Seções do site

- Início
- Sobre
- Pesquisa
- Projetos
- Tutoriais
- Templates e Recursos

A página raiz (`/`) redireciona atualmente para a página inicial em inglês (`/en/`). As páginas em português ficam em `/pt/`.

### Tecnologias utilizadas

- **GitHub Pages:** hospedagem e publicação.
- **Jekyll:** gerador de sites estáticos.
- **Liquid:** templates, layouts, includes e loops.
- **Markdown/Kramdown:** conteúdo das páginas.
- **Ruby/Bundler:** gerenciamento das dependências e execução local.
- **CSS:** apresentação visual e responsividade.
- **SVG inline:** ícones dos cartões da página inicial.

### Estrutura do projeto

| Caminho | Finalidade |
|---|---|
| `_config.yml` | Configurações do Jekyll, coleções, plugins e permalinks |
| `Gemfile` | Dependências Ruby para desenvolvimento local |
| `index.html` | Redirecionamento da raiz para `/en/` |
| `_layouts/` | Estruturas reutilizáveis das páginas |
| `_includes/` | Componentes reutilizáveis, como o cabeçalho interno |
| `_projects/` | Documentos da coleção de projetos |
| `_tutorials/` | Documentos da coleção de tutoriais |
| `_templates/` | Documentos da coleção de templates e recursos |
| `assets/css/` | Folha de estilos |
| `assets/images/` | Imagens utilizadas no site |
| `en/` | Páginas em inglês |
| `pt/` | Páginas em português |

### Executar localmente

Requisitos: Ruby, RubyGems e Bundler.

Na raiz do projeto, execute:

```bash
bundle install
bundle exec jekyll serve
```

Acesse <http://localhost:4000>.

Para gerar o site estático:

```bash
bundle exec jekyll build
```

O resultado será criado no diretório `_site/`. Não edite esse diretório manualmente: altere os arquivos-fonte e execute novamente o build.

### Publicar no GitHub Pages

1. Envie o conteúdo do projeto para a branch `main` do repositório `arllemfarias.github.io`.
2. Acesse **Settings → Pages**.
3. Selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/ (root)`.
5. Salve e acompanhe a publicação na aba **Actions** ou na seção Pages.

Após a publicação, o site estará disponível em <https://arllemfarias.github.io>.

### Adicionar e editar conteúdo

- Páginas comuns: edite os arquivos em `en/` e `pt/`.
- Projetos: crie arquivos Markdown em `_projects/`.
- Tutoriais: crie arquivos Markdown em `_tutorials/`.
- Templates e recursos: crie arquivos Markdown em `_templates/`.

Os documentos das coleções devem conter front matter YAML com campos como `title`, `lang`, `summary`, `category` e `date`.

Exemplo:

```yaml
---
title: "Título do conteúdo"
lang: pt
summary: "Breve descrição do conteúdo."
category: "Categoria"
date: 2026-12-04
---
```

O campo `lang` determina em qual página de listagem o item será exibido: `en` para inglês e `pt` para português. Para disponibilizar um mesmo conteúdo nos dois idiomas, crie documentos separados ou implemente uma relação explícita entre as traduções.

### Navegação entre idiomas

As páginas comuns possuem caminhos com prefixo `/en/` ou `/pt/`, e o cabeçalho utiliza esses prefixos para montar os links de alternância. As páginas individuais das coleções não possuem prefixo de idioma; portanto, a alternância nessas páginas precisa de tratamento específico caso sejam criadas traduções.

### Imagens e estilos

A fotografia de perfil utilizada nas páginas iniciais está em `assets/images/my-photo.png`. Para substituí-la, mantenha esse nome ou atualize o caminho nos arquivos `en/index.md` e `pt/index.md`.

Os estilos estão centralizados em `assets/css/style.css`. Os ícones da página inicial são SVGs incorporados diretamente no HTML das páginas Markdown.

### Configurações e manutenção

O arquivo `_config.yml` define as informações do site, as coleções, os permalinks, os layouts padrão e os plugins. A configuração também declara MathJax; se forem utilizadas equações, verifique se o script correspondente está sendo carregado no navegador.

Antes de publicar, confira o build local, as páginas nos dois idiomas, os links, as coleções, as imagens, a responsividade e o status de implantação no GitHub Pages.

### Licença

O arquivo ZIP atual não contém um arquivo `LICENSE`. Portanto, não há uma licença explícita concedendo permissões de reutilização ou redistribuição do código e do conteúdo. Adicione uma licença caso queira definir essas permissões.
