# Giz Digital — Landing Page Jekyll

Landing page estática gerada com Jekyll, pronta para hospedagem no GitHub Pages.

## Estrutura

```
giz-digital/
├── _config.yml          ← configuração geral do site
├── index.html           ← template da landing page (não editar manualmente)
├── Gemfile
├── docker-compose.yml   ← ambiente local com Docker
├── _layouts/
│   └── default.html     ← estrutura HTML base
├── _data/
│   └── landing.yml      ← ✅ EDITE AQUI o conteúdo da página
└── assets/
    ├── css/style.css
    └── img/logo.jpg
```

## Como editar o conteúdo

**Todo o conteúdo da landing page está em `_data/landing.yml`.**

Basta abrir esse arquivo e editar os textos, links, cursos, depoimentos etc.
Não é necessário mexer no HTML.

## Rodar localmente

### Com Docker (recomendado)
```bash
docker-compose up
# Acesse http://localhost:4000
```

### Com Ruby/Jekyll instalado
```bash
bundle install
bundle exec jekyll serve
# Acesse http://localhost:4000
```

## Publicar no GitHub Pages

1. Crie um repositório chamado `giz-digital` no GitHub
2. No `_config.yml`, ajuste:
   - `baseurl: "/giz-digital"`
   - `url: "https://SEU-USUARIO.github.io"`
3. Faça push dos arquivos
4. Vá em **Settings → Pages → Source → GitHub Actions** (ou `Deploy from branch: main`)
5. Seu site estará em: `https://SEU-USUARIO.github.io/giz-digital`
