# Exercício Final — Videoteca

## Contexto

Foi desenvolvida uma aplicação Java para gerir uma videoteca via consola. A aplicação já tem a estrutura base implementada, mas está incompleta. O teu trabalho é completar o código nos locais assinalados com comentários.

## Estrutura do projeto

O projeto é composto por três classes:

| Classe | Responsabilidade |
|---|---|
| `Filme` | Representa um filme com título e ano |
| `Videoteca` | Gere a coleção de filmes |
| `Main` | Apresenta o menu e interage com o utilizador |

---

## Tarefas

### 1. Classe `Filme`

- Adiciona o atributo `ano` (inteiro) à classe
- Atualiza o construtor para receber também o `ano`
- Completa o método `setFilme()` para alterar tanto o título como o ano
- Completa o método `toString()` para apresentar o título e o ano do filme

### 2. Classe `Videoteca`

- Corrige o método `listarFilmes()` para:
  - Mostrar o nome real da videoteca (em vez do texto substituível)
  - Testar primeiro se existem filmes antes de os listar; se não houver, apresentar uma mensagem adequada
- Completa o método `adicionarFilme()` para adicionar o filme ao ArrayList
- Completa o método `apagarFilme()` para remover o filme pelo seu número
- Atualiza o método `editarFilme()` para também receber e alterar o ano

### 3. Classe `Main`

- Na opção **Adicionar filme**: pede também o ano ao utilizador e passa-o ao construtor de `Filme`
- Na opção **Apagar filme**: substitui a condição `if (1 == 1)` pela verificação correta de se existem filmes
- Na opção **Editar filme**: substitui a condição `if (1 == 1)` pela verificação correta, pede também o novo ano e passa-o ao método `editarFilme()`

---

## Exemplo de execução esperada

```
1. Apresentar biblioteca
2. Adicionar filme
3. Apagar filme
4. Editar filme
0. Sair
Opcao: 2
Titulo: Dune
Ano: 2021

Opcao: 1
=== Os meus filmes ===
1. Título: Dune | Ano: 2021
======
```

---

## Critérios de avaliação

- Atributo `ano` corretamente declarado, inicializado e acessível
- Construtor e setter da classe `Filme` atualizados
- `toString()` apresenta título e ano
- `listarFilmes()` trata corretamente a lista vazia
- `adicionarFilme()` e `apagarFilme()` funcionam corretamente
- Menu funciona de ponta a ponta sem erros
