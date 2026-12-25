# Modelagem UML e Interfaces em Java — iPhone

![Java](https://img.shields.io/badge/Java-POO%20%26%20UML-007396?style=flat-square&logo=openjdk&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Desafio de modelagem orientada a objetos em **Java**: representar os três papéis do iPhone original (`ReprodutorMusical`, `AparelhoTelefonico` e `NavegadorInternet`) por meio de interfaces distintas implementadas por uma única classe `iPhone`.

## Diagrama de classes

```mermaid
classDiagram
    class ReprodutorMusical {
        <<interface>>
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }
    class AparelhoTelefonico {
        <<interface>>
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }
    class NavegadorInternet {
        <<interface>>
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }
    class iPhone

    ReprodutorMusical <|.. iPhone
    AparelhoTelefonico <|.. iPhone
    NavegadorInternet <|.. iPhone
```

## Como compilar

```bash
javac *.java
```

## Licença

MIT — veja [LICENSE](LICENSE).
