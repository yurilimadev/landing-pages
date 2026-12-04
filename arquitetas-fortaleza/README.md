# Protótipo — site das arquitetas (Fortaleza)

`index.html` autocontido: sem CDN, sem fonte externa, sem imagem de terceiro. Funciona offline e em qualquer servidor estático.

## O que já está pronto

- **Ficha técnica** em cada projeto: bairro, área, ano, escopo. É o que nenhum concorrente local mostra.
- **Avaliação** com estado vazio honesto: o bloco existe, mas não inventa nota nem depoimento.
- **Captação** em formulário de 6 campos que monta a mensagem e abre o WhatsApp. Sem backend, sem armazenar dado.
- Mobile primeiro, contraste e foco acessíveis, `prefers-reduced-motion`.
- Faixa "DEMONSTRAÇÃO" no topo — remover só na versão final.

## O que falta preencher (insuficiente hoje)

| Campo | Onde | Status |
|---|---|---|
| Nome do estúdio | `<title>`, logo, rodapé | placeholder |
| Nomes e CAU das duas | seção "Quem somos" | placeholder |
| 3 projetos com foto, bairro, m², ano, escopo | cards | placeholder |
| Números da barra de provas | faixa abaixo do hero | placeholder |
| Avaliações reais do Google | seção "Avaliações" | vazio de propósito |
| WhatsApp | constante `WHATSAPP` no `<script>` | vazio de propósito |

Sem esses dados, o site é estrutura — não é prova. Não preencher com número ou depoimento inventado.

## Publicar

**Decisão de 04/12/2026 (atualizada):** publicação no GitHub Pages, no repositório `landing-pages`, pasta `arquitetas-fortaleza/`.

- Índice: https://yurilimadev.github.io/landing-pages/
- Página: https://yurilimadev.github.io/landing-pages/arquitetas-fortaleza/

A faixa "DEMONSTRAÇÃO" e o `noindex` continuam ligados: a página é uma proposta, não o site oficial.

Para ver sem publicar (túnel local, nada exposto):

```bash
# no VPS
cd ~/prospeccao/demos/arquitetas-fortaleza
python3 -m http.server 8080 --bind 127.0.0.1
```

```bash
# no notebook
ssh -L 8080:127.0.0.1:8080 peixe@179.236.70.205
```

Abra `http://localhost:8080`.

Não servir em `0.0.0.0` num VPS com IP público sem TLS.

## Antes de mostrar para elas

1. Trocar os placeholders.
2. Preencher o WhatsApp (senão o formulário avisa que é demonstração).
3. Remover a faixa de demonstração **somente** se for publicado no domínio delas e com autorização.
4. Não usar foto de projeto de terceiro, nem avaliação de outro escritório.

## Acessibilidade e peso

- Sem JavaScript obrigatório para ler: só o envio depende dele.
- Contraste AA nos textos principais.
- Página única, sem rastreamento, sem cookie.
