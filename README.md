# 🌿 Struxy Botanic

Site institucional com catálogo digital para a **Struxy Botanic**, marca de essências, perfumes e produtos de aromaterapia. O projeto foi desenvolvido como **Projeto de Extensão Comunitária (Curricularização)** do curso de **Informática para Negócios** da **Fatec São José do Rio Preto**, no 1º semestre de 2026.

O site apresenta a marca, organiza o catálogo em duas linhas (tradicional e exclusiva) e permite que o cliente envie um pedido personalizado, que é montado automaticamente e encaminhado ao WhatsApp da proprietária.

---

## 📌 Índice

- [Visão geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Como rodar o projeto](#-como-rodar-o-projeto)
- [Fluxo de pedido](#-fluxo-de-pedido)
- [Acessibilidade e responsividade](#-acessibilidade-e-responsividade)
- [Equipe](#-equipe)
- [Contexto acadêmico](#-contexto-acadêmico)
- [Documentos empresariais](#-documentos-empresariais)
- [Licença](#-licença)

---

## 🌱 Visão geral

A **Struxy Botanic** é uma marca em estágio inicial, criada pela empreendedora **Fernanda Fernandes**. Por ainda não possuir ponto comercial físico, a presença digital é essencial para divulgar os produtos e aproximar a marca dos clientes.

O site foi construído com foco em:

- **Simplicidade** — páginas leves, sem dependências pesadas de back-end;
- **Organização** — catálogo separado por linhas de produto;
- **Contato direto** — o pedido é finalizado via WhatsApp, sem intermediários;
- **Personalização** — o formulário coleta preferências (aromas, intensidade, ocasião) para criação de fragrâncias sob medida.

---

## ✨ Funcionalidades

### Página inicial (`index.html`)
- Apresentação da marca com imagem de fundo (hero).
- **Pirâmide olfativa** explicativa (notas de topo, coração e fundo).
- Seção **"Nossas linhas"** com os cartões da linha tradicional e exclusiva.
- Seção **"Como funciona"** com passo a passo numerado via CSS counters.
- **Formulário de pedido** com:
  - Validação de campos obrigatórios (nome, WhatsApp, quantidade, aromas, ocasião e observações);
  - Máscara automática do telefone no formato `(XX) XXXXX-XXXX`;
  - Agrupamento de aromas em *chips* (checkboxes estilizados);
  - Montagem automática da mensagem e abertura do WhatsApp;
  - Notificação (*toast*) para erros e bloqueio de pop-ups.

### Catálogo (`catalogo.html`)
- Grade de produtos dividida em **linha tradicional** e **linha exclusiva**.
- **Filtros** por categoria (*Todos*, *Tradicional*, *Exclusiva*) com atualização de estado acessível (`aria-pressed`).
- Cada produto possui botão **"Pedir este produto"**, que envia `produto` e `linha` via URL para o formulário da página inicial.

### Nossa história (`historia.html`)
- Texto institucional da marca.
- Linha do tempo (**Nossa trajetória**) em três etapas.
- Seção de **valores** (Cuidado, Exclusividade, Proximidade).
- Chamada final com botões para pedido e catálogo.

### Comportamentos globais (`script.js`)
- Inserção automática do **ano atual** no rodapé.
- Filtros do catálogo.
- Pré-preenchimento do formulário via parâmetros de URL (`?produto=...&linha=...`).
- Validação, montagem da mensagem e abertura do WhatsApp.

---

## 🛠 Tecnologias

| Camada | Tecnologia |
|---|---|
| Estrutura | HTML5 semântico |
| Estilo | CSS3 (variáveis, grid, flexbox, media queries) |
| Framework CSS | Bootstrap 5.3 (via CDN, com neutralização de estilos) |
| Tipografia | Google Fonts — *Cormorant Garamond* e *Jost* |
| Comportamento | JavaScript puro (DOM API, eventos, `URLSearchParams`) |
| Integração | WhatsApp via `https://wa.me/` |
| Hospedagem | VPS Linux (Debian) com domínio `struxybotanic.shop` |

> O projeto **não utiliza back-end**, banco de dados ou framework JavaScript. Toda a lógica roda no navegador.

---

## 📁 Estrutura do projeto
