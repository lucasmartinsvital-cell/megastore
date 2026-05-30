# Sistema de Busca Otimizado para Catálogo de Produtos - MegaStore

## Descrição

Este projeto implementa um sistema de busca otimizado para o catálogo de produtos da MegaStore, utilizando a linguagem Rust e a estrutura de dados HashMap.

O objetivo é permitir buscas rápidas por nome, marca e categoria, simulando uma solução para um e-commerce com grande quantidade de produtos.

## Funcionalidades

- Cadastro de produtos no catálogo
- Indexação de produtos por nome
- Indexação de produtos por marca
- Indexação de produtos por categoria
- Busca rápida utilizando HashMap
- Menu interativo no terminal
- Testes automatizados

## Tecnologias Utilizadas

- Rust
- Cargo
- HashMap
- Testes com cargo test

## Estrutura do Projeto

```text
megastore-search-completo/
├── Cargo.toml
├── README.md
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── product.rs
│   ├── catalog.rs
│   └── search.rs
└── tests/
    └── integration_test.rs
```

## Como Executar

Entre na pasta do projeto e execute:

```bash
cargo run
```

## Como Rodar os Testes

```bash
cargo test
```

## Exemplos de Busca

No menu do sistema, você pode buscar por:

- Nome: Notebook
- Marca: Dell
- Categoria: Eletronicos

## Arquitetura

O sistema foi dividido em módulos:

- `product.rs`: representa os dados de um produto
- `catalog.rs`: armazena a lista de produtos
- `search.rs`: implementa o motor de busca com HashMap
- `main.rs`: executa o menu interativo
- `lib.rs`: permite reutilizar os módulos nos testes

## Estruturas de Dados

A principal estrutura usada é o `HashMap`, que permite acesso rápido aos produtos indexados.

A complexidade média de busca em uma tabela hash é O(1), tornando a solução eficiente para catálogos grandes.

## Desempenho e Escalabilidade

Como os produtos são indexados por chaves textuais, o sistema evita percorrer toda a lista de produtos a cada consulta.

Isso melhora o tempo de resposta e torna o projeto mais escalável.

## Conclusão

O sistema proposto melhora a experiência de busca da MegaStore, reduzindo lentidão, aumentando precisão e facilitando a localização de produtos pelos clientes.

## Licença

MIT
