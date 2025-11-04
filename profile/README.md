# Workshop: Introdução aos Smart Contracts com Soroban (Stellar)

Bem-vindo ao repositório oficial do nosso workshop!

## 🚀 Sobre este Repositório

Este repositório serve como o principal material de apoio e fonte de consulta para o workshop. O objetivo é fornecer os códigos-fonte que usamos como exemplos práticos para aprender os fundamentos do desenvolvimento de smart contracts na rede Stellar com a plataforma Soroban.

## 📂 O que você encontrará aqui

O principal valor deste repositório está nos arquivos de código-fonte (`.rs`) dos contratos que analisamos, além de exercícios práticos de Rust.

### Exemplos de Contratos Comentados

Cada exemplo de contrato foi **extensivamente comentado, linha por linha**, para servir como um guia de estudo. Os comentários explicam não apenas *o que* cada linha faz, mas *por que* ela é necessária e os conceitos fundamentais por trás (como gerenciamento de memória, estado, macros, tipos de dados, etc.).

* **`HelloContract`**: O clássico "Hello, World!". Perfeito para entender a estrutura básica do contrato, macros (`#[contract]`), como receber argumentos (`String`) e como retornar valores (`Vec`).
* **`IncrementContract`**: Um contrato de contador simples. Focado em **gerenciamento de estado**, ensinando como salvar (`set`), ler (`get`), e persistir (`instance`, `extend_ttl`) dados na blockchain.


### Exercícios de Rust

Além dos contratos, você encontrará uma pasta com exercícios básicos da linguagem Rust. Como Soroban utiliza Rust, dominar seus conceitos fundamentais (como `structs`, `impl`, `const`, `let mut`, tipos de dados) é essencial para se tornar um bom desenvolvedor de smart contracts.

## 💡 Como Usar este Repositório

1.  **Navegue pelos arquivos `.rs`** para ler os códigos dos contratos e todos os comentários detalhados.
2.  **Acesse a pasta de exercícios** para praticar sua lógica em Rust.
3.  **Copie e Cole** o código dos contratos em sua IDE de preferência para compilar, fazer o deploy e testar.

### Ambiente de Teste Rápido (Recomendado)

Para uma experiência rápida e sem necessidade de instalação, recomendamos usar a IDE online [Stellar Playground](https://stellarplay.app/):

1.  Copie o código de um dos arquivos de contrato deste repositório.
2.  Cole no editor do Stellar Playground.
3.  Clique em **Compile** e depois em **Deploy**.
4.  Interaja com as funções do seu contrato no painel à direita.

## 📚 Bibliografia e Próximos Passos

Para continuar sua jornada de aprendizado, consulte o arquivo de bibliografia (`BIBLIOGRAFIA.md`) neste repositório. Lá você encontrará os links oficiais para a documentação do Soroban, guias de estudo de Rust e links para a comunidade.

Bons estudos e boa codificação!
