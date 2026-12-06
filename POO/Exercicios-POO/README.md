# Exercícios de POO em Java

Exercícios feitos nas aulas de Programação Orientada a Objetos. Cada classe modela um objeto do dia a dia, com atributos e métodos que retornam `boolean` para indicar o resultado da ação.

## Classes

| Classe | Métodos | Ideia |
|---|---|---|
| `Cachorro` | `latir()`, `dormir()` | Atributos `raca` e `idade` no construtor |
| `Moto` | `acelerar()`, `frear()` | Ações de movimento |
| `Celular` | `ligar()`, `desligar()` | Estado de ligado e desligado |
| `Notebook` | `ligar()`, `carregando()` | Ações de energia |
| `Cadeira` | `estaDisponivel()` | Verificação de disponibilidade |
| `Main` | — | Cria os objetos e chama os métodos |

## Conceitos praticados

- Classes e instanciação com `new`
- Atributos e métodos
- Uso de `this` no construtor
- Relação entre classes

## Como executar

A partir desta pasta:

```powershell
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```
