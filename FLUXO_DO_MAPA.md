# Fluxo do Mapa de Competências

Este diagrama resume a navegação do mapa principal e do explorador alternativo, além dos fluxos de edição e envio de opinião.

## Visão geral

```mermaid
flowchart TD
    A[Pessoa acessa o mapa] --> B{Escolhe a experiência}
    B -->|Mapa principal| C[Início: visão geral e categorias]
    B -->|Explorador alternativo| X[Visão geral com busca e filtros]

    C --> D{Categoria}
    D -->|Competências| E[Seleciona eixo]
    E --> F[Seleciona competência]
    F --> G[Detalhe: capacidades, equipes e relações]
    G -->|Setor relacionado| H[Detalhe do setor]
    G -->|Editar card| I[Formulário de edição]
    G -->|Dar opinião| J[Formulário de feedback]
    D -->|Matérias-primas| K[Catálogo de matérias-primas]
    K --> L[Detalhe da matéria-prima]
    L -->|Explorar caminhos de P&D| M[Seleciona categoria ou etapa do caminho]
    M -->|Competência relacionada| G
    M -->|Matéria relacionada| L
    L -->|Editar / opinião| I
    D -->|Setores de aplicação| N[Catálogo de setores]
    N --> H
    H -->|Caminhos de P&D| O[Explora etapas e conexões]
    O -->|Competência relacionada| G
    O -->|Matéria-prima relacionada| L
    H -->|Editar / opinião| I

    X --> P{Explora}
    P -->|Escolhe categoria| Q[Filtra competências, matérias-primas ou setores]
    P -->|Busca texto| R[Resultados correspondentes]
    Q --> S[Seleciona card]
    R --> S
    S -->|Abrir no mapa| T[Detalhe na experiência principal]
    S -->|Editar| I
    S -->|Dar opinião| J

    I --> U{Validação e envio}
    U -->|Senha, nome ou campos inválidos| I
    U -->|Válido| V[Salva alteração e histórico do card]
    V --> W[Dados atualizados no mapa]
    J --> Y{Opinião válida?}
    Y -->|Não| J
    Y -->|Sim| Z[Registra feedback]
    C --> QR[Gerar QR Code / abrir link]
    C --> CT[Consultar contatos]
```

## Sequência resumida

1. A página inicial carrega os dados do mapa e oferece acesso a competências, matérias-primas e setores.
2. A pessoa navega pelos catálogos, abre um item e segue as relações disponíveis para outras competências, setores ou matérias-primas.
3. No explorador alternativo, também é possível buscar texto ou filtrar por categoria e eixo; os cards direcionam aos detalhes do mapa principal.
4. A edição de cards pede identificação, palavra de segurança e os campos do item. Quando salva, a aplicação registra a alteração e seu histórico.
5. A opinião sobre um item é validada e registrada como feedback.

## Referências no projeto

- Rotas e entradas: `config/urls.py` e `SITEMAP.md`.
- Navegação e detalhes do mapa: `mapa/static/mapa/js/app.js`.
- Busca, filtros e cards alternativos: `mapa/static/mapa/js/alternative_ux.js`.
- Carregamento dos dados, edição e feedback: `mapa/views.py`.
