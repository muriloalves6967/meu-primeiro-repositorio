# Projeto Viva Sua Profissão — Carreira Policial

Portal informativo sobre a **carreira policial**, desenvolvido na disciplina **Administração de Websites** (Curso Técnico em Desenvolvimento de Sistemas — Proz Educação).

## Estrutura de Pastas

```text
├── index.html               # Página inicial do portal
├── css/
│   └── style.css            # Estilos globais e variáveis de cores
├── img/                     # Pasta para banner e imagens do grupo
└── pages/
    ├── habilidades.html     # Habilidades, formação e mercado
    ├── materiais.html       # Banner, proposta de e-book e esboço de landing page
    └── sobre.html           # Mapa do site e justificativa técnica
```

## SEO On-Page aplicado (Aula 2 — Parte 1)

### Palavras-chave e intenção de busca

| Elemento | Definição do grupo |
|---|---|
| Palavra-chave principal (Home) | como ser policial / carreira policial |
| Palavra-chave secundária 1 (Habilidades) | habilidades do policial |
| Palavra-chave secundária 2 (Mercado/Materiais) | e-book carreira policial / concursos policiais |
| Intenção de busca do visitante | Informacional: estudante que quer saber o que faz um policial, o que estudar e como ingressar |

### Títulos e descrições por página

| Página | `<title>` |
|---|---|
| `index.html` | Como Ser Policial: Carreira e Concursos \| Viva Sua Profissão |
| `pages/habilidades.html` | Habilidades do Policial e Mercado \| Viva Sua Profissão |
| `pages/materiais.html` | E-book Grátis: Guia da Carreira Policial \| Viva Sua Profissão |
| `pages/sobre.html` | Sobre o Projeto Carreira Policial \| Viva Sua Profissão |

### Checklist aplicado

- `<title>` e `<meta name="description">` únicos em todas as páginas.
- Apenas um `<h1>` por página (o logotipo é um link, não um título), sem pular níveis (H1 → H2 → H3).
- Semântica HTML5: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`.
- Textos âncora descritivos (ex.: "Ver habilidades necessárias para ser policial").
- Link "pular para o conteúdo" e `aria-current` no menu, para acessibilidade.

## Como publicar no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `viva-sua-profissao`).
2. Envie todos os arquivos mantendo exatamente esta estrutura de pastas.
3. No repositório, acesse **Settings > Pages**.
4. Em **Source**, selecione `Deploy from a branch`, escolha a branch `main` e a pasta `/ (root)` e clique em **Save**.
5. Aguarde cerca de 1 minuto e acesse `https://seu-usuario.github.io/viva-sua-profissao/`.

Para atualizações: `git add .` → `git commit -m "Aplica SEO on-page nas paginas"` → `git push`, depois abra o site com **Ctrl + Shift + R**.

## Regras de Ouro para Não Quebrar o Site

- **Nunca** use barra `/` no início de links ou imagens (use `css/style.css` e não `/css/style.css`).
- Nomeie imagens e arquivos sempre em **letras minúsculas, sem espaços e sem acentos** (ex.: `banner-policial.png`).
- Nas páginas dentro de `pages/`, use `../` para voltar à raiz (ex.: `../css/style.css`).

## Integrantes

[Nome 1], [Nome 2], [Nome 3]
