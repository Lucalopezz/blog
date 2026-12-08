# EXERCÍCIOS DE REFATORAÇÃO

Exercícios práticos no formato da prova de Refatoração da [[APOO/Aula12/Refatoração, dívida técnica e code smells|Aula 12]] (identificação de *code smells* em tabela + refatoração sistemática com commits atômicos). Tente preencher a tabela e propor as refatorações antes de abrir a resposta base.

---

## Catálogo de consulta (Open-Book)

### Code Smells

#### Bloaters
- **Long Method:** método longo demais, com múltiplas responsabilidades ou níveis de abstração.
- **Large Class:** classe com muitos atributos, métodos ou responsabilidades misturadas.
- **Primitive Obsession:** uso de primitivos (`int`, `String`, números mágicos) em vez de pequenos objetos ou constantes simbólicas.
- **Long Parameter List:** método que recebe muitos parâmetros, dificultando leitura e evolução.
- **Data Clumps:** grupos de variáveis que aparecem juntos repetidamente em diferentes partes do código.

#### Object-Orientation Abusers
- **Alternative Classes with Different Interfaces:** duas classes que desempenham funções idênticas, mas têm nomes de métodos diferentes.
- **Refused Bequest:** subclasse que usa apenas alguns dos métodos e propriedades herdados da superclasse.
- **Switch Statements:** operadores `switch` complexos ou sequências repetitivas de `if/else` baseadas em tipo/estado.
- **Temporary Field:** campos temporários ou variáveis que recebem valores apenas em determinadas circunstâncias.

#### Change Preventers
- **Divergent Change:** necessidade de alterar muitos métodos não relacionados ao fazer mudanças em uma classe.
- **Parallel Inheritance Hierarchies:** sempre que se cria uma subclasse para uma classe, é necessário criar uma subclasse para outra.
- **Shotgun Surgery:** qualquer modificação exige várias pequenas alterações espalhadas em diferentes classes.

#### Dispensables
- **Comments:** comentários usados para explicar código confuso em vez de tornar o próprio código claro.
- **Duplicate Code:** trechos idênticos ou quase idênticos repetidos em mais de um lugar.
- **Data Class:** classe que possui apenas campos e getters/setters, sem comportamento próprio.
- **Dead Code:** variável, parâmetro, campo, método ou classe que não é mais usado.
- **Lazy Class:** classe que não faz o suficiente para justificar sua existência.
- **Speculative Generality:** classe, método, campo ou parâmetro criado para antecipar necessidades futuras que não existem.

#### Couplers
- **Feature Envy:** método que acessa os dados de outro objeto mais do que os próprios dados.
- **Inappropriate Intimacy:** classe que utiliza campos e métodos internos de outra classe.
- **Message Chains:** chamadas encadeadas no formato `a.b().c().d()`.
- **Middle Man:** classe que apenas delega trabalho para outra classe.

---

### Técnicas de Refatoração

#### Composing Methods
- **Extract Method** / **Inline Method**
- **Extract Variable** / **Inline Temp**
- **Replace Temp with Query:** extrair o cálculo de uma variável temporária para um método de consulta.
- **Split Temporary Variable:** usar variáveis temporárias distintas para valores com propósitos diferentes.
- **Remove Assignments to Parameters:** criar variável local em vez de reatribuir parâmetro.
- **Replace Method with Method Object:** transformar método complexo em uma classe própria.
- **Substitute Algorithm:** trocar um algoritmo por outro equivalente mais claro.

#### Moving Features between Objects
- **Move Method** / **Move Field**
- **Extract Class** / **Inline Class**
- **Hide Delegate** / **Remove Middle Man**
- **Introduce Local Extension**

#### Organizing Data
- **Change Value to Reference** / **Change Reference to Value**
- **Duplicate Observed Data**
- **Self Encapsulate Field**
- **Replace Data Value with Object** / **Replace Array with Object**
- **Change Unidirectional Association to Bidirectional** / **Change Bidirectional Association to Unidirectional**
- **Encapsulate Field** / **Encapsulate Collection**
- **Replace Magic Number with Symbolic Constant**
- **Replace Type Code with Class** / **Subclasses** / **State/Strategy**
- **Replace Subclass with Fields**

#### Simplifying Conditional Expressions
- **Consolidate Conditional Expression**
- **Consolidate Duplicate Conditional Fragments**
- **Decompose Conditional**
- **Replace Conditional with Polymorphism**
- **Remove Control Flag**
- **Replace Nested Conditional with Guard Clauses**
- **Introduce Null Object**

#### Simplifying Method Calls
- **Add Parameter** / **Remove Parameter** / **Rename Method**
- **Separate Query from Modifier**
- **Parameterize Method**
- **Introduce Parameter Object** / **Preserve Whole Object**
- **Remove Setting Method**
- **Replace Parameter with Explicit Methods** / **Replace Parameter with Method Call**
- **Hide Method**
- **Replace Constructor with Factory Method**
- **Replace Error Code with Exception**

#### Dealing with Generalization
- **Pull Up Field** / **Pull Up Method** / **Pull Up Constructor Body**
- **Push Down Field** / **Push Down Method**

---

## Exercício 1 — Bot de CTruco (`RefactorMePleaseBot`)

*(Baseado na questão oficial do repositório `lucas-ifsp/CTruco`, módulo `bot-impl`)*

Colegas desenvolveram o bot `RefactorMePleaseBot.java`. Ele funciona e os testes passam, mas o design possui problemas que geram dívida técnica.

```java
package com.local.aah.refactor.me;                      // 1
                                                        // 2
import com.bueno.spi.model.CardRank;                    // 3
import com.bueno.spi.model.CardToPlay;                  // 4
import com.bueno.spi.model.GameIntel;                   // 5
import com.bueno.spi.model.TrucoCard;                   // 6
import com.bueno.spi.service.BotServiceProvider;        // 7
                                                        // 8
import java.util.Comparator;                            // 9
import java.util.List;                                  // 10
                                                        // 11
public class RefactorMePleaseBot implements BotServiceProvider { // 12
                                                        // 13
    @Override                                           // 14
    public boolean getMaoDeOnzeResponse(GameIntel intel) { // 15
        List<TrucoCard> hand = intel.getCards();        // 16
        TrucoCard vira = intel.getVira();               // 17
        int opponentScore = intel.getOpponentScore();   // 18
                                                        // 19
        if (opponentScore == 11) {                      // 20
            return true;                                // 21
        }                                               // 22
        int handPowerRank = getPowerRankFirstRound(hand, vira); // 23
                                                        // 24
        return handPowerRank >= 3;                      // 25
    }                                                   // 26
                                                        // 27
    @Override                                           // 28
    public boolean decideIfRaises(GameIntel intel) {    // 29
        final int elevenHandPoints = 11;                // 30
        final int maxHandPoints = 12;                   // 31
        List<GameIntel.RoundResult> rounds = intel.getRoundResults(); // 32
        TrucoCard vira = intel.getVira();               // 33
        List<TrucoCard> hand = intel.getCards();        // 34
                                                        // 35
        if (intel.getScore() == elevenHandPoints ||     // 36
                intel.getOpponentScore() == elevenHandPoints || // 37
                intel.getHandPoints() == maxHandPoints) { // 38
            return false;                               // 39
        }                                               // 40
                                                        // 41
        if (rounds.isEmpty()) {                         // 42
            int handPowerRank = getPowerRankFirstRound(hand, vira); // 43
                                                        // 44
            return (handPowerRank == 4 || handPowerRank == 3); // 45
        }                                               // 46
                                                        // 47
        if (rounds.get(0).equals(GameIntel.RoundResult.WON)) { // 48
            int handPowerRank = getPowerRankSecondRound(hand, vira); // 49
            return (handPowerRank < 3);                 // 50
        }                                               // 51
                                                        // 52
        if (rounds.get(0).equals(GameIntel.RoundResult.DREW)) { // 53
            int handPowerRank = getPowerRankSecondRound(hand, vira); // 54
            return (handPowerRank > 3);                 // 55
        }                                               // 56
                                                        // 57
        if (rounds.get(0).equals(GameIntel.RoundResult.LOST)) { // 58
            if (hasCopasAndZap(hand, vira)) {           // 59
                return true;                            // 60
            }                                           // 61
                                                        // 62
            int handPowerRank = getPowerRankSecondRound(hand, vira); // 63
            return (handPowerRank >= 3);                // 64
        }                                               // 65
                                                        // 66
        return false;                                   // 67
    }                                                   // 68
                                                        // 69
    @Override                                           // 70
    public CardToPlay chooseCard(GameIntel intel) {     // 71
        if (isFirstRound(intel)) {                      // 72
            return chooseCardFirstRound(intel);         // 73
        } else {                                        // 74
            return chooseCardSubsequentRound(intel);    // 75
        }                                               // 76
    }                                                   // 77
                                                        // 78
    private boolean isFirstRound(GameIntel intel) {     // 79
        return intel.getRoundResults().isEmpty();       // 80
    }                                                   // 81
                                                        // 82
    private CardToPlay chooseCardFirstRound(GameIntel intel) { // 83
        List<TrucoCard> hand = intel.getCards();        // 84
        TrucoCard vira = intel.getVira();               // 85
                                                        // 86
        if (hasCopasAndZap(hand, vira)) {               // 87
            return CardToPlay.of(getWeakestCardInHand(intel, vira)); // 88
        }                                               // 89
                                                        // 90
        if (intel.getOpponentCard().isPresent()) {      // 91
            TrucoCard opponentCard = intel.getOpponentCard().get(); // 92
            TrucoCard strongestCardInHand = getStrongestCardInHand(intel, vira); // 93
            TrucoCard weakestCardInHand = getWeakestCardInHand(intel, vira); // 94
                                                        // 95
            if (strongestCardInHand.compareValueTo(opponentCard, vira) > 0) { // 96
                if (opponentCard.relativeValue(vira) < 8) { // 97
                    return CardToPlay.of(weakestCapableOfWin(opponentCard, vira, hand)); // 98
                }                                       // 99
                return CardToPlay.of(strongestCardInHand); // 100
            } else {                                    // 101
                return CardToPlay.of(weakestCardInHand); // 102
            }                                           // 103
        }                                               // 104
        return CardToPlay.of(getStrongestCardInHand(intel, vira)); // 105
    }                                                   // 106
                                                        // 107
    private CardToPlay chooseCardSubsequentRound(GameIntel intel) { // 108
        List<GameIntel.RoundResult> rounds = intel.getRoundResults(); // 109
        TrucoCard vira = intel.getVira();               // 110
        List<TrucoCard> hand = intel.getCards();        // 111
                                                        // 112
        if (opponentCardIsHiddenOrZap(intel)) {         // 113
            return CardToPlay.of(getWeakestCardInHand(intel, vira)); // 114
        }                                               // 115
                                                        // 116
        if (rounds.get(0).equals(GameIntel.RoundResult.DREW) || rounds.get(0).equals(GameIntel.RoundResult.LOST)) { // 117
            return CardToPlay.of(getStrongestCardInHand(intel, vira)); // 118
        }                                               // 119
                                                        // 120
        if (rounds.get(0).equals(GameIntel.RoundResult.WON)) { // 121
            TrucoCard strongestCardInHand = getStrongestCardInHand(intel, vira); // 122
            TrucoCard weakestCardInHand = getWeakestCardInHand(intel, vira); // 123
                                                        // 124
            if (strongestCardInHand.isZap(vira) && rounds.size() == 1) { // 125
                return CardToPlay.of(weakestCardInHand); // 126
            }                                           // 127
        }                                               // 128
                                                        // 129
        return CardToPlay.of(hand.get(0));              // 130
    }                                                   // 131
                                                        // 132
    private boolean opponentCardIsHiddenOrZap(GameIntel intel) { // 133
        if (intel.getOpponentCard().isPresent()) {      // 134
            TrucoCard opponentCard = intel.getOpponentCard().get(); // 135
            TrucoCard vira = intel.getVira();           // 136
            return opponentCard.getRank().equals(CardRank.HIDDEN) || opponentCard.isZap(vira); // 137
        }                                               // 138
        return false;                                   // 139
    }                                                   // 140
                                                        // 141
    @Override                                           // 142
    public int getRaiseResponse(GameIntel intel) {      // 143
        boolean isFirstRound = intel.getRoundResults().isEmpty(); // 144
        List<GameIntel.RoundResult> rounds = intel.getRoundResults(); // 145
        List<TrucoCard> hand = intel.getCards();        // 146
        TrucoCard vira = intel.getVira();               // 147
                                                        // 148
        int handPowerRank = getPowerRankFirstRound(hand, vira); // 149
                                                        // 150
        if (isPair(intel)) return 0;                    // 151
                                                        // 152
        if (!isFirstRound) {                            // 153
            if (rounds.get(0).equals(GameIntel.RoundResult.WON)) { // 154
                handPowerRank = getPowerRankSecondRound(hand, vira); // 155
                return switch (handPowerRank) {         // 156
                    case 4 -> 1;                        // 157
                    case 3 -> 0;                        // 158
                    default -> -1;                      // 159
                };                                      // 160
            }                                           // 161
            return -1;                                  // 162
        }                                               // 163
                                                        // 164
        return switch (handPowerRank) {                 // 165
            case 4 -> 1;                                // 166
            case 3 -> 0;                                // 167
            default -> -1;                              // 168
        };                                              // 169
    }                                                   // 170
                                                        // 171
    private TrucoCard getStrongestCardInHand(GameIntel intel, TrucoCard vira) { // 172
        List<TrucoCard> cards = intel.getCards();       // 173
                                                        // 174
        return cards.stream()                           // 175
                .max(Comparator.comparingInt(card -> card.relativeValue(vira))).get(); // 176
    }                                                   // 177
                                                        // 178
    private TrucoCard getWeakestCardInHand(GameIntel intel, TrucoCard vira) { // 179
        List<TrucoCard> cards = intel.getCards();       // 180
                                                        // 181
        return cards.stream().min(Comparator.comparingInt(card -> card.relativeValue(vira))).get(); // 182
    }                                                   // 183
                                                        // 184
    private int getHandPower(List<TrucoCard> hand, TrucoCard vira) { // 185
        int power = 0;                                  // 186
        for (TrucoCard card : hand) {                   // 187
            power += card.relativeValue(vira);          // 188
        }                                               // 189
        return power;                                   // 190
    }                                                   // 191
                                                        // 192
    public int getPowerRankFirstRound(List<TrucoCard> hand, TrucoCard vira) { // 193
        int power = getHandPower(hand, vira);           // 194
                                                        // 195
        if (power >= 28 && power <= 36) {               // 196
            return 4;                                   // 197
        } else if (power >= 20 && power <= 27) {        // 198
            return 3;                                   // 199
        } else if (power >= 13 && power <= 19) {        // 200
            return 2;                                   // 201
        } else {                                        // 202
            return 1;                                   // 203
        }                                               // 204
    }                                                   // 205
                                                        // 206
    public int getPowerRankSecondRound(List<TrucoCard> hand, TrucoCard vira) { // 207
        int power = getHandPower(hand, vira);           // 208
                                                        // 209
        if (power >= 21 && power <= 25) {               // 210
            return 4;                                   // 211
        } else if (power >= 16 && power <= 20) {        // 212
            return 3;                                   // 213
        } else if (power >= 11 && power <= 15) {        // 214
            return 2;                                   // 215
        } else {                                        // 216
            return 1;                                   // 217
        }                                               // 218
    }                                                   // 219
                                                        // 220
    private boolean isPair(GameIntel intel) {           // 221
        long pairCount = intel.getCards().stream()      // 222
                .filter(card -> card.isManilha(intel.getVira())) // 223
                .count();                               // 224
                                                        // 225
        return pairCount == 2;                          // 226
    }                                                   // 227
                                                        // 228
    public boolean hasCopasAndZap(List<TrucoCard> hand, TrucoCard vira) { // 229
        boolean hasCopas = false;                       // 230
        boolean hasZap = false;                         // 231
                                                        // 232
        for (TrucoCard card : hand) {                   // 233
            if (card.isCopas(vira)) {                   // 234
                hasCopas = true;                        // 235
            } else if (card.isZap(vira)) {              // 236
                hasZap = true;                          // 237
            }                                           // 238
                                                        // 239
            if (hasCopas && hasZap) {                   // 240
                break;                                  // 241
            }                                           // 242
        }                                               // 243
                                                        // 244
        return hasCopas && hasZap;                      // 245
    }                                                   // 246
                                                        // 247
    public TrucoCard weakestCapableOfWin(TrucoCard opponentCard, TrucoCard vira, List<TrucoCard> hand) { // 248
        TrucoCard weakestCard = null;                   // 249
                                                        // 250
        for (TrucoCard card : hand) {                   // 251
            if (weakestCard == null || card.compareValueTo(opponentCard, vira) > 0) { // 252
                if (weakestCard == null || card.compareValueTo(weakestCard, vira) < 0) { // 253
                    weakestCard = card;                 // 254
                }                                       // 255
            }                                           // 256
        }                                               // 257
        return weakestCard;                             // 258
    }                                                   // 259
}                                                       // 260
```

**Parte 1:** Preencha a tabela apontando **ao menos 5 tipos diferentes de *code smells*** com base nas linhas acima.
**Parte 2:** Liste a sequência de refatorações atômicas (com mensagens de commit) e apresente o código refatorado preservando o comportamento.

```mermaid
classDiagram
    class BotServiceProvider {
        <<interface>>
        +getMaoDeOnzeResponse(intel: GameIntel) boolean
        +decideIfRaises(intel: GameIntel) boolean
        +chooseCard(intel: GameIntel) CardToPlay
        +getRaiseResponse(intel: GameIntel) int
    }
    class RefactorMePleaseBot {
        +getPowerRankFirstRound(hand, vira) int
        +getPowerRankSecondRound(hand, vira) int
        +hasCopasAndZap(hand, vira) boolean
        +weakestCapableOfWin(opponentCard, vira, hand) TrucoCard
    }
    class GameIntel
    class TrucoCard
    BotServiceProvider <|.. RefactorMePleaseBot
    RefactorMePleaseBot ..> GameIntel
    RefactorMePleaseBot ..> TrucoCard
```

> [!tip]- Gabarito e solução base
>
> ### Parte 1 — Tabela de Code Smells
>
> | Linha Inicial | Linha Final | Nome do Code Smell | Justificativa |
> | --- | --- | --- | --- |
> | 29 | 68 | Long Method | `decideIfRaises` concentra validações de pontuação e toda a lógica de decisão para 1ª rodada e 2ª rodada (vitória, empate, derrota) em um único método. |
> | 42 | 65 | Switch Statements | Sequência de `if`s verificando `rounds.get(0).equals(...)` para decidir o comportamento conforme o resultado da rodada anterior. |
> | 156 | 169 | Duplicate Code | O bloco `switch (handPowerRank)` que mapeia `4 -> 1`, `3 -> 0`, `default -> -1` está duplicado em `getRaiseResponse`. |
> | 193 | 219 | Duplicate Code | `getPowerRankFirstRound` e `getPowerRankSecondRound` repetem a mesma estrutura de faixas `if/else`, variando apenas os limites numéricos. |
> | 20 | 25 | Primitive Obsession | Uso de números mágicos sem constante simbólica (`11`, `3`, `4`, `8`, `28..36`, `1`, `0`, `-1`) para representar pontuação de mão de onze, faixas de força e respostas de truco. |
> | 172 | 183 | Feature Envy / Data Clumps | `getStrongestCardInHand` e `getWeakestCardInHand` recebem `intel` e `vira` apenas para extrair `intel.getCards()`, quando `vira` já vem dentro de `intel`. Além disso, `intel.getRoundResults()` e `intel.getCards()` são extraídos repetidamente em vários métodos. |
> | 144 | 145 | Duplicate Code / Message Chains | `intel.getRoundResults()` é chamado duas vezes seguidas (`isFirstRound` e `rounds`); também há acesso encadeado frequente como `intel.getOpponentCard().get()`. |
> | 17 | 18 | Temporary Field (variável local descartável) | `vira`, `opponentScore` e `pairCount` (linha 221) são armazenadas em variáveis locais usadas apenas uma vez logo em seguida. |
>
> ### Parte 2 — Sequência de commits atômicos e código refatorado
>
> **Exemplos de commits atômicos:**
> 1. `refactor: apply Replace Magic Number with Symbolic Constant in RefactorMePleaseBot`
> 2. `refactor: apply Inline Temp in getMaoDeOnzeResponse and isPair`
> 3. `refactor: apply Extract Method for raise response mapping in getRaiseResponse`
> 4. `refactor: apply Extract Method for round raise decisions in decideIfRaises`
> 5. `refactor: apply Parameterize Method for power rank calculation`
> 6. `refactor: apply Extract Class for HandEvaluator in bot package`
>
> ```java
> package com.local.aah.refactor.me;
>
> import com.bueno.spi.model.CardRank;
> import com.bueno.spi.model.CardToPlay;
> import com.bueno.spi.model.GameIntel;
> import com.bueno.spi.model.TrucoCard;
> import com.bueno.spi.service.BotServiceProvider;
>
> import java.util.Comparator;
> import java.util.List;
>
> public class RefactorMePleaseBot implements BotServiceProvider {
>     private static final int MAO_DE_ONZE_SCORE = 11;
>     private static final int MAX_HAND_POINTS = 12;
>     private static final int RANK_STRONG = 4;
>     private static final int RANK_GOOD = 3;
>     private static final int RANK_MEDIUM = 2;
>     private static final int RANK_WEAK = 1;
>     private static final int OPPONENT_STRONG_CARD_THRESHOLD = 8;
>     private static final int ACCEPT_RAISE = 0;
>     private static final int RE_RAISE = 1;
>     private static final int FOLD = -1;
>
>     private final HandEvaluator handEvaluator = new HandEvaluator();
>
>     @Override
>     public boolean getMaoDeOnzeResponse(GameIntel intel) {
>         if (intel.getOpponentScore() == MAO_DE_ONZE_SCORE) {
>             return true;
>         }
>         return handEvaluator.powerRankFirstRound(intel.getCards(), intel.getVira()) >= RANK_GOOD;
>     }
>
>     @Override
>     public boolean decideIfRaises(GameIntel intel) {
>         if (cannotRaise(intel)) {
>             return false;
>         }
>         if (isFirstRound(intel)) {
>             int rank = handEvaluator.powerRankFirstRound(intel.getCards(), intel.getVira());
>             return rank == RANK_STRONG || rank == RANK_GOOD;
>         }
>         return decideRaiseAfterFirstRound(intel);
>     }
>
>     private boolean cannotRaise(GameIntel intel) {
>         return intel.getScore() == MAO_DE_ONZE_SCORE
>                 || intel.getOpponentScore() == MAO_DE_ONZE_SCORE
>                 || intel.getHandPoints() == MAX_HAND_POINTS;
>     }
>
>     private boolean decideRaiseAfterFirstRound(GameIntel intel) {
>         GameIntel.RoundResult firstRound = intel.getRoundResults().get(0);
>         List<TrucoCard> hand = intel.getCards();
>         TrucoCard vira = intel.getVira();
>         int secondRoundRank = handEvaluator.powerRankSecondRound(hand, vira);
>
>         return switch (firstRound) {
>             case WON -> secondRoundRank < RANK_GOOD;
>             case DREW -> secondRoundRank > RANK_GOOD;
>             case LOST -> handEvaluator.hasCopasAndZap(hand, vira) || secondRoundRank >= RANK_GOOD;
>         };
>     }
>
>     @Override
>     public CardToPlay chooseCard(GameIntel intel) {
>         if (isFirstRound(intel)) {
>             return chooseCardFirstRound(intel);
>         }
>         return chooseCardSubsequentRound(intel);
>     }
>
>     private boolean isFirstRound(GameIntel intel) {
>         return intel.getRoundResults().isEmpty();
>     }
>
>     private CardToPlay chooseCardFirstRound(GameIntel intel) {
>         List<TrucoCard> hand = intel.getCards();
>         TrucoCard vira = intel.getVira();
>
>         if (handEvaluator.hasCopasAndZap(hand, vira)) {
>             return CardToPlay.of(handEvaluator.weakestCard(hand, vira));
>         }
>         if (intel.getOpponentCard().isEmpty()) {
>             return CardToPlay.of(handEvaluator.strongestCard(hand, vira));
>         }
>
>         TrucoCard opponentCard = intel.getOpponentCard().get();
>         TrucoCard strongest = handEvaluator.strongestCard(hand, vira);
>         if (strongest.compareValueTo(opponentCard, vira) <= 0) {
>             return CardToPlay.of(handEvaluator.weakestCard(hand, vira));
>         }
>         if (opponentCard.relativeValue(vira) < OPPONENT_STRONG_CARD_THRESHOLD) {
>             return CardToPlay.of(handEvaluator.weakestCapableOfWin(opponentCard, vira, hand));
>         }
>         return CardToPlay.of(strongest);
>     }
>
>     private CardToPlay chooseCardSubsequentRound(GameIntel intel) {
>         List<GameIntel.RoundResult> rounds = intel.getRoundResults();
>         TrucoCard vira = intel.getVira();
>         List<TrucoCard> hand = intel.getCards();
>
>         if (opponentCardIsHiddenOrZap(intel)) {
>             return CardToPlay.of(handEvaluator.weakestCard(hand, vira));
>         }
>         GameIntel.RoundResult firstRound = rounds.get(0);
>         if (firstRound == GameIntel.RoundResult.DREW || firstRound == GameIntel.RoundResult.LOST) {
>             return CardToPlay.of(handEvaluator.strongestCard(hand, vira));
>         }
>         if (firstRound == GameIntel.RoundResult.WON
>                 && handEvaluator.strongestCard(hand, vira).isZap(vira)
>                 && rounds.size() == 1) {
>             return CardToPlay.of(handEvaluator.weakestCard(hand, vira));
>         }
>         return CardToPlay.of(hand.get(0));
>     }
>
>     private boolean opponentCardIsHiddenOrZap(GameIntel intel) {
>         if (intel.getOpponentCard().isEmpty()) {
>             return false;
>         }
>         TrucoCard opponentCard = intel.getOpponentCard().get();
>         return opponentCard.getRank().equals(CardRank.HIDDEN)
>                 || opponentCard.isZap(intel.getVira());
>     }
>
>     @Override
>     public int getRaiseResponse(GameIntel intel) {
>         if (handEvaluator.hasManilhaPair(intel.getCards(), intel.getVira())) {
>             return ACCEPT_RAISE;
>         }
>         List<GameIntel.RoundResult> rounds = intel.getRoundResults();
>         if (rounds.isEmpty()) {
>             int rank = handEvaluator.powerRankFirstRound(intel.getCards(), intel.getVira());
>             return mapRankToRaiseResponse(rank);
>         }
>         if (rounds.get(0) == GameIntel.RoundResult.WON) {
>             int rank = handEvaluator.powerRankSecondRound(intel.getCards(), intel.getVira());
>             return mapRankToRaiseResponse(rank);
>         }
>         return FOLD;
>     }
>
>     private int mapRankToRaiseResponse(int handPowerRank) {
>         return switch (handPowerRank) {
>             case RANK_STRONG -> RE_RAISE;
>             case RANK_GOOD -> ACCEPT_RAISE;
>             default -> FOLD;
>         };
>     }
> }
>
> class HandEvaluator {
>     TrucoCard strongestCard(List<TrucoCard> cards, TrucoCard vira) {
>         TrucoCard best = cards.get(0);
>         for (TrucoCard card : cards) {
>             if (card.relativeValue(vira) > best.relativeValue(vira)) {
>                 best = card;
>             }
>         }
>         return best;
>     }
>
>     TrucoCard weakestCard(List<TrucoCard> cards, TrucoCard vira) {
>         TrucoCard weakest = cards.get(0);
>         for (TrucoCard card : cards) {
>             if (card.relativeValue(vira) < weakest.relativeValue(vira)) {
>                 weakest = card;
>             }
>         }
>         return weakest;
>     }
>
>     int handPower(List<TrucoCard> hand, TrucoCard vira) {
>         int power = 0;
>         for (TrucoCard card : hand) {
>             power += card.relativeValue(vira);
>         }
>         return power;
>     }
>
>     int powerRankFirstRound(List<TrucoCard> hand, TrucoCard vira) {
>         return classifyPower(handPower(hand, vira), 28, 20, 13);
>     }
>
>     int powerRankSecondRound(List<TrucoCard> hand, TrucoCard vira) {
>         return classifyPower(handPower(hand, vira), 21, 16, 11);
>     }
>
>     private int classifyPower(int power, int strongMin, int goodMin, int mediumMin) {
>         if (power >= strongMin) return 4;
>         if (power >= goodMin) return 3;
>         if (power >= mediumMin) return 2;
>         return 1;
>     }
>
>     boolean hasManilhaPair(List<TrucoCard> hand, TrucoCard vira) {
>         int count = 0;
>         for (TrucoCard card : hand) {
>             if (card.isManilha(vira)) {
>                 count++;
>             }
>         }
>         return count == 2;
>     }
>
>     boolean hasCopasAndZap(List<TrucoCard> hand, TrucoCard vira) {
>         boolean hasCopas = false;
>         boolean hasZap = false;
>         for (TrucoCard card : hand) {
>             if (card.isCopas(vira)) hasCopas = true;
>             else if (card.isZap(vira)) hasZap = true;
>             if (hasCopas && hasZap) return true;
>         }
>         return false;
>     }
>
>     TrucoCard weakestCapableOfWin(TrucoCard opponentCard, TrucoCard vira, List<TrucoCard> hand) {
>         TrucoCard weakestCard = null;
>         for (TrucoCard card : hand) {
>             if (card.compareValueTo(opponentCard, vira) > 0) {
>                 if (weakestCard == null || card.compareValueTo(weakestCard, vira) < 0) {
>                     weakestCard = card;
>                 }
>             }
>         }
>         return weakestCard;
>     }
> }
> ```
>
> *Observação:* em `weakestCapableOfWin`, o código original tinha um bug sutil (`if (weakestCard == null || ...)` no `if` externo sempre deixava a primeira carta entrar mesmo se perdesse para `opponentCard`). Na refatoração real do CTruco, vale sempre conferir os testes unitários antes de alterar qualquer condição!

---

## Exercício 2 — Locação de ferramentas (estilo Slide 22 da Aula 12)

O código abaixo calcula o resumo de aluguel de ferramentas (**PADRAO**, **LANCAMENTO** e **REMANUFATURADA**) e gera um texto plano. Um novo cliente pediu exportação em **HTML**.

```java
public class LocacaoResumo {                              // 1
    public String gerarResumo(String cliente,             // 2
                              String tipoFerramenta,      // 3
                              int dias,                   // 4
                              double valorBase) {         // 5
        double total = 0;                                 // 6
        int pontos = 0;                                   // 7
        String obs = "";                                  // 8
                                                          // 9
        if (tipoFerramenta.equals("PADRAO")) {            // 10
            total = valorBase * dias;                     // 11
            if (dias > 3) {                               // 12
                total = total - (valorBase * 0.1);        // 13
            }                                             // 14
            pontos = 1;                                   // 15
        } else if (tipoFerramenta.equals("LANCAMENTO")) { // 16
            total = valorBase * dias * 1.5;               // 17
            if (dias > 2) {                               // 18
                pontos = 2;                               // 19
            } else {                                      // 20
                pontos = 1;                               // 21
            }                                             // 22
        } else if (tipoFerramenta.equals("REMANUFATURADA")) { // 23
            total = valorBase * dias * 0.8;               // 24
            pontos = 1;                                   // 25
        }                                                 // 26
                                                          // 27
        // monta texto                                    // 28
        String r = "Cliente: " + cliente + "\n";          // 29
        r += "Tipo: " + tipoFerramenta + "\n";            // 30
        r += "Total: " + total + "\n";                    // 31
        r += "Pontos: " + pontos;                         // 32
        return r;                                         // 33
    }                                                     // 34
}                                                         // 35
```

**Parte 1:** Aponte **5 code smells** diferentes presentes no código.
**Parte 2:** Refatore o código separando cálculo de preço/pontos e formatação, e explique como a saída **HTML** deve entrar depois (em commit separado).

```mermaid
classDiagram
    class LocacaoResumo {
        +gerarResumo(cliente, tipoFerramenta, dias, valorBase) String
    }
    note for LocacaoResumo "Hoje concentra regras de PADRAO, LANCAMENTO,<br/>REMANUFATURADA e formatação em um único método"
```

> [!tip]- Gabarito e solução base
>
> ### Parte 1 — Tabela de Code Smells
>
> | Linha Inicial | Linha Final | Nome do Code Smell | Justificativa |
> | --- | --- | --- | --- |
> | 2 | 34 | Long Method | `gerarResumo` mistura cálculo de preço, cálculo de pontos de fidelidade e formatação de texto. |
> | 10 | 26 | Switch Statements | Cadeia `if/else if` baseada na string `tipoFerramenta`, exigindo editar o método para cada nova categoria. |
> | 3 | 3 | Primitive Obsession | `tipoFerramenta` é representada como `String` em vez de polimorfismo/objetos de categoria, além de números mágicos (`1.5`, `0.8`, `0.1`, `3`, `2`). |
> | 8 | 8 | Dead Code | A variável `obs` é declarada e nunca utilizada. |
> | 28 | 28 | Comments | Comentário `// monta texto` compensando a falta de extração de um método com nome claro (`formatarTexto`). |
>
> ### Parte 2 — Código refatorado (sem misturar com a nova feature HTML)
>
> **Sequência sugerida de commits:**
> 1. `refactor: apply Remove Dead Code for unused obs in LocacaoResumo`
> 2. `refactor: apply Extract Method for formatarTexto in LocacaoResumo`
> 3. `refactor: apply Replace Conditional with Polymorphism for CategoriaFerramenta`
> 4. *(Depois, em commit de funcionalidade)* `feat: add HTML summary formatter`
>
> ```java
> interface CategoriaFerramenta {
>     String nome();
>     double calcularTotal(int dias, double valorBase);
>     int calcularPontos(int dias);
> }
>
> class FerramentaPadrao implements CategoriaFerramenta {
>     @Override
>     public String nome() { return "PADRAO"; }
>
>     @Override
>     public double calcularTotal(int dias, double valorBase) {
>         double total = valorBase * dias;
>         return dias > 3 ? total - (valorBase * 0.1) : total;
>     }
>
>     @Override
>     public int calcularPontos(int dias) { return 1; }
> }
>
> class FerramentaLancamento implements CategoriaFerramenta {
>     @Override
>     public String nome() { return "LANCAMENTO"; }
>
>     @Override
>     public double calcularTotal(int dias, double valorBase) {
>         return valorBase * dias * 1.5;
>     }
>
>     @Override
>     public int calcularPontos(int dias) {
>         return dias > 2 ? 2 : 1;
>     }
> }
>
> class FerramentaRemanufaturada implements CategoriaFerramenta {
>     @Override
>     public String nome() { return "REMANUFATURADA"; }
>
>     @Override
>     public double calcularTotal(int dias, double valorBase) {
>         return valorBase * dias * 0.8;
>     }
>
>     @Override
>     public int calcularPontos(int dias) { return 1; }
> }
>
> public class LocacaoResumo {
>     public String gerarResumo(String cliente, CategoriaFerramenta categoria, int dias, double valorBase) {
>         double total = categoria.calcularTotal(dias, valorBase);
>         int pontos = categoria.calcularPontos(dias);
>         return formatarTexto(cliente, categoria.nome(), total, pontos);
>     }
>
>     private String formatarTexto(String cliente, String tipo, double total, int pontos) {
>         return "Cliente: " + cliente + "\n"
>                 + "Tipo: " + tipo + "\n"
>                 + "Total: " + total + "\n"
>                 + "Pontos: " + pontos;
>     }
> }
> ```
>
> **Por que HTML entra em commit separado?** Porque todas as etapas acima preservam o comportamento externo (texto plano) e são validadas pelos testes existentes; já a exportação HTML é uma funcionalidade nova que altera/estende o comportamento externo.

---

## Exercício 3 — Processador de descontos e envio (condicionais aninhadas e *Feature Envy*)

Analise a classe abaixo:

```java
public class CheckoutService {                            // 1
    public double finalizar(PedidoInfo pedido,            // 2
                            boolean vip,                  // 3
                            String cupom) {               // 4
        if (pedido != null) {                             // 5
            if (pedido.getItens().size() > 0) {           // 6
                double valor = 0;                         // 7
                for (ItemInfo item : pedido.getItens()) { // 8
                    valor += item.getPreco() * item.getQuantidade(); // 9
                }                                         // 10
                if (vip) {                                // 11
                    valor = valor * 0.90;                 // 12
                }                                         // 13
                if (cupom != null && cupom.equals("DESC10")) { // 14
                    valor = valor * 0.90;                 // 15
                }                                         // 16
                if (valor < 100) {                        // 17
                    valor = valor + 20;                   // 18
                }                                         // 19
                return valor;                             // 20
            } else {                                      // 21
                throw new IllegalStateException("Sem itens"); // 22
            }                                             // 23
        } else {                                          // 24
            throw new IllegalArgumentException("Pedido nulo"); // 25
        }                                                 // 26
    }                                                     // 27
}                                                         // 28
```

**Parte 1:** Preencha a tabela identificando pelo menos **4 code smells**.
**Parte 2:** Refatore aplicando *Guard Clauses*, *Move Method* (ou *Extract Method*), *Replace Magic Number with Symbolic Constant* e *Split Temporary Variable* / *Replace Temp with Query*.

```mermaid
classDiagram
    class CheckoutService {
        +finalizar(pedido: PedidoInfo, vip: boolean, cupom: String) double
    }
    class PedidoInfo {
        +getItens() List~ItemInfo~
    }
    class ItemInfo {
        +getPreco() double
        +getQuantidade() int
    }
    CheckoutService ..> PedidoInfo
    PedidoInfo o--> ItemInfo
```

> [!tip]- Gabarito e solução base
>
> ### Parte 1 — Tabela de Code Smells
>
> | Linha Inicial | Linha Final | Nome do Code Smell | Justificativa |
> | --- | --- | --- | --- |
> | 5 | 26 | Switch Statements / Aninhamento excessivo | Condicionais aninhadas (`if` dentro de `if`) empurram o fluxo principal para a direita e escondem as pré-condições. |
> | 7 | 19 | Split Temporary Variable (uso indevido) / Long Method | A variável `valor` muda de significado ao longo do método (subtotal → valor com desconto → total com frete). |
> | 8 | 10 | Feature Envy | `CheckoutService` percorre `pedido.getItens()` e calcula o subtotal acessando dados internos de `PedidoInfo` e `ItemInfo`, em vez de pedir `pedido.calcularSubtotal()`. |
> | 12 | 18 | Primitive Obsession | Números mágicos (`0.90`, `100`, `20`) e cupom como `String` fixa `"DESC10"`. |
>
> ### Parte 2 — Código refatorado
>
> ```java
> public class CheckoutService {
>     private static final double FATOR_DESCONTO_PADRAO = 0.90;
>     private static final double VALOR_FRETE_GRATIS = 100.0;
>     private static final double TAXA_FRETE = 20.0;
>     private static final String CUPOM_DESCONTO_10 = "DESC10";
>
>     public double finalizar(PedidoInfo pedido, boolean vip, String cupom) {
>         if (pedido == null) {
>             throw new IllegalArgumentException("Pedido nulo");
>         }
>         if (pedido.estaVazio()) {
>             throw new IllegalStateException("Sem itens");
>         }
>
>         double subtotal = pedido.calcularSubtotal();
>         double valorComDescontos = aplicarDescontos(subtotal, vip, cupom);
>         return valorComDescontos + calcularFrete(valorComDescontos);
>     }
>
>     private double aplicarDescontos(double subtotal, boolean vip, String cupom) {
>         double total = subtotal;
>         if (vip) {
>             total *= FATOR_DESCONTO_PADRAO;
>         }
>         if (CUPOM_DESCONTO_10.equals(cupom)) {
>             total *= FATOR_DESCONTO_PADRAO;
>         }
>         return total;
>     }
>
>     private double calcularFrete(double valor) {
>         return valor < VALOR_FRETE_GRATIS ? TAXA_FRETE : 0.0;
>     }
> }
> ```
