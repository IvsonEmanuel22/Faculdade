# 📚 Exercícios da Graduação — ADS

Coleção de exercícios e atividades desenvolvidos durante a graduação em **Análise e Desenvolvimento de Sistemas (UNINASSAU)**, organizada por disciplina.

## 🗂️ Conteúdo

| Disciplina | Pasta | O que tem | Tecnologias |
|---|---|---|---|
| Programação Orientada a Objetos | [`POO/`](POO/) | Classes, objetos, herança, listas encadeadas | Java |
| Desenvolvimento Web | [`Aula DevWeb/`](<Aula DevWeb/>) | Páginas, interatividade no DOM e um mini site institucional | HTML, CSS, JavaScript |
| Flutter | [`Flutter-Aula/`](Flutter-Aula/) | Exemplos de permissões de câmera e sensores | Dart, Flutter |

### ☕ POO — exemplos principais

- **[Exercicios-POO](POO/Exercicios-POO/)**: modelagem de objetos do dia a dia (cachorro, moto, celular, notebook, cadeira), com métodos e atributos.
- **[Heranca-Java](POO/Heranca-Java/)**: hierarquia `Animal → Cachorro / Ave`, com `super` e construtores.
- **[Lista-Encadeada](POO/Lista-Encadeada/)**: nó genérico (`No<T>`) usado para estruturas como pilha e fila (LIFO e FIFO).

### 🌐 Desenvolvimento Web — exemplos principais

- **Aula6**: contador com botões `+` e `-` manipulando o DOM.
- **Aula7**: lista de tarefas salva no `localStorage`, para os itens continuarem depois de recarregar a página.
- **aula5**: caixa eletrônico simples (depositar, consultar, sacar) com laço de repetição.
- **Unes-Universidade**: site institucional de três páginas (início, quem somos, contato).

## ▶️ Como executar

**Java** (JDK 17 ou superior), a partir da raiz do projeto:

```powershell
javac -encoding UTF-8 -d out POO/Heranca-Java/Main.java
java -cp out Main
```

**Web:** basta abrir os arquivos `.html` no navegador. Não precisa instalar nada.

**Flutter:** requer o SDK do Flutter. Dentro da pasta `Flutter-Aula/`, rode `flutter pub get` e depois `flutter run`.

## 🎓 Formação

**Análise e Desenvolvimento de Sistemas** — UNINASSAU · *concluído, diploma em andamento*

## 👨‍💻 Autor

**Ivson Emanuel** · [LinkedIn](https://www.linkedin.com/in/ivson-emanuel-b3157a409/) · [GitHub](https://github.com/IvsonEmanuel22)
