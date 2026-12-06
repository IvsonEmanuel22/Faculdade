# Herança em Java

Exemplo de **herança** com uma classe pai `Animal` e duas classes filhas, `Cachorro` e `Ave`.

## Conceitos praticados

- **Herança** com `extends`
- **Construtor da classe filha** chamando `super(...)` para inicializar o que vem da classe pai
- **Métodos herdados** (`comer()`) e **métodos específicos** (`latir()`, `voar()`)
- Acesso a atributos herdados (`nome`)

## Estrutura

```
Animal            → nome, comer()
├── Cachorro      → raca, latir()
└── Ave           → especie, voar()
```

## Como executar

```powershell
javac -encoding UTF-8 -d out Main.java
java -cp out Main
```

Saída esperada:

```
Nome do cachorro: Rex
Raça do cachorro: Labrador
Rex está comendo.
Rex está latindo: Au au!
Nome da ave: Nagel
Especie da ave: Cacatua
Nagel está comendo.
Nagel está voando!
```
