# 🐾 Bichinho Virtual

Simulador de animal de estimação virtual para o terminal, feito em **Kotlin**. Você dá um nome ao pet, cuida dele por turnos e tenta levá-lo até os **50 anos** sem deixá-lo morrer de fome, desmaiar de cansaço ou ficar triste demais.

## Como o jogo funciona

O pet começa com estes valores:

| Atributo | Valor inicial | Significado |
|---|---|---|
| Fome | 50 | Quanto maior, mais fome |
| Felicidade | 50 | Quanto maior, mais feliz |
| Cansaço | 0 | Quanto maior, mais cansado |
| Idade | 0 | Aumenta 1 a cada turno |

A cada turno você escolhe uma ação no menu. Depois de qualquer ação válida (inclusive verificar o status), o tempo passa e o pet muda sozinho:

| O que acontece com o tempo | Efeito |
|---|---|
| Fome | +3 |
| Felicidade | -3 |
| Cansaço | +10 |
| Idade | +1 |

### Ações

| Opção | Ação | Efeito |
|---|---|---|
| 1 | Alimentar | Fome -10 |
| 2 | Brincar | Felicidade +10 e Cansaço +10 |
| 3 | Verificar status | Mostra idade, felicidade, fome e cansaço |
| 4 | Descansar | Cansaço -10 (nunca fica abaixo de 0) |
| 5 | Deixar o tempo passar | Não faz nada além de deixar o tempo correr |
| 6 | Sair | Encerra o simulador |

Se você digitar algo que não é número, o menu é mostrado de novo. Se digitar um número fora de 1 a 6, aparece "Opção inválida" e o tempo **não** passa.

### Fim de jogo

Você **perde** quando, ao fim de um turno:

- a fome chega a **100** ou mais (morreu de fome);
- o cansaço chega a **100** ou mais (desmaiou de cansaço);
- a felicidade chega a **0** ou menos (ficou triste demais e fugiu).

Você **vence** quando o pet chega a **50 anos**.

## Como executar

Requisito: [Kotlin](https://kotlinlang.org/docs/command-line.html) instalado (ou o IntelliJ IDEA).

### Pela linha de comando

```bash
kotlinc src/Main.kt -include-runtime -d bichinho.jar
java -jar bichinho.jar
```

### Pelo IntelliJ IDEA

1. Abra a pasta do projeto.
2. Abra `src/Main.kt`.
3. Clique no botão de executar ao lado da função `main`.

## Exemplo de uso

```text
Bem-vindo(a) ao Simulador de Animal de Estimação Virtual!
Digite o nome do seu novo Pet: Rex
Rex nasceu! Cuide bem dele até atingir a idade de 50 anos
---Escolha uma ação---
1. Alimentar Rex
2. Brincar com Rex
3. Verificar o status de Rex
4. Descansar Rex
5. Deixar o tempo passar
6. Sair
Sua escolha: 1
Rex comeu uma refeição deliciosa! A fome diminuiu.
```

Se você não digitar nenhum nome, o pet se chama "Gabriel bezerra".

## Estrutura do código

- `class Pet`: guarda o estado do pet e os métodos `alimentar`, `brincar`, `descansar`, `verificarStatus`, `passarTempo`, `verificarDerrota` e `verificarVitoria`.
- `fun main()`: lê o nome, mostra o menu em um laço e chama o método da ação escolhida. Depois de cada ação, chama `passarTempo()` e verifica derrota ou vitória.

## Dica

Como o cansaço sobe 10 por turno, só o tempo já leva o pet a 100 de cansaço em 10 turnos. Será preciso descansar com frequência e dividir os turnos entre alimentar, brincar e descansar para chegar aos 50 anos.
