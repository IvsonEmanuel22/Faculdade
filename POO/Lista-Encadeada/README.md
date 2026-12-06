# Lista Encadeada e Conceitos LIFO / FIFO

Implementação de um **nó genérico** (`No<T>`), a peça básica de uma lista encadeada, e um texto explicando as estruturas **pilha (LIFO)** e **fila (FIFO)**.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`No.java`](No.java) | Classe genérica com `elemento` e referência para o `proximo` nó |
| [`LIFO-FIFO.md`](LIFO-FIFO.md) | Explicação das duas estruturas, com exemplos do dia a dia |

## Conceitos praticados

- **Generics** (`No<T>`): o mesmo nó serve para qualquer tipo de dado
- **Encapsulamento**: atributos `private` com `get` e `set`
- **Construtores sobrecarregados**: nó isolado ou nó já ligado a outro
- `toString()` sobrescrito para depuração

## Como compilar

```powershell
javac -encoding UTF-8 -d out No.java
```
