# RESUMO PARA A PROVA 2

Padrões de projeto descrevem formas de organizar classes e objetos para resolver problemas recorrentes. Na prova, procure explicar **qual problema o padrão resolve**, **quem faz o trabalho** e **como os objetos colaboram**. A estrutura do código dá pistas, e a intenção confirma o padrão. [Catálogo de padrões do GoF](https://www.oreilly.com/library/view/design-patterns-elements/0201633612/)

| Categoria | Padrões da prova | O que organizam |
| --- | --- | --- |
| Criacional | Singleton e Factory Method | Criação e acesso a objetos |
| Estrutural | Facade e Decorator | Composição de classes e objetos |
| Comportamental | State, Observer e Chain of Responsibility | Comportamentos e interações entre objetos |

Cada exemplo principal é independente. Para experimentar, salve o bloco Java da seção em `Main.java` e rode `java Main.java` com um JDK 21 ou mais recente.

## 1. Singleton

A aplicação precisa de uma única instância de uma classe, como o objeto que reúne as configurações que todos os módulos consultam. A própria classe controla a criação com um construtor privado e oferece acesso por `getInstance()`.

```java
public class Main {
    public static void main(String[] args) {
        Configuracao primeira = Configuracao.getInstance();
        Configuracao segunda = Configuracao.getInstance();

        System.out.println(primeira == segunda);
        System.out.println(primeira.getAmbiente());
    }
}

final class Configuracao {
    private static final Configuracao INSTANCIA = new Configuracao();

    private Configuracao() {}

    public static Configuracao getInstance() {
        return INSTANCIA;
    }

    public String getAmbiente() {
        return "desenvolvimento";
    }
}
```

```text
true
desenvolvimento
```

`==` confirma que as duas referências apontam para o mesmo objeto. A instância é criada quando a JVM inicializa a classe. A JVM sincroniza essa inicialização. Se a classe guardar dados mutáveis, as operações sobre eles podem exigir sincronização própria. [Especificação Java, §12.4.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.2)

> [!warning] Inicialização tardia
> Um `if (instancia == null)` sem sincronização permite que duas threads vejam `null` e criem objetos distintos. A [[APOO/Aula10/Padrões de projeto#2. Singleton: uma instância com acesso centralizado|seção de Singleton da Aula10]] mostra essa corrida e a versão com `volatile` e `synchronized`.

`private static` e construtor privado são pistas. O acesso global facilita o compartilhamento, mas pode esconder dependências e dificultar o isolamento de testes.

## 2. Facade (fachada)

Para finalizar uma compra, o cliente teria de conhecer estoque, pagamento, entrega e a ordem dessas operações. `CompraFacade` oferece `finalizarCompra()` e coordena os serviços do subsistema.

```java
public class Main {
    public static void main(String[] args) {
        CompraFacade compra = new CompraFacade();
        compra.finalizarCompra();
    }
}

class CompraFacade {
    private final Estoque estoque = new Estoque();
    private final Pagamento pagamento = new Pagamento();
    private final Entrega entrega = new Entrega();

    public void finalizarCompra() {
        estoque.verificar();
        pagamento.processar();
        entrega.enviar();
    }
}

class Estoque {
    public void verificar() {
        System.out.println("Estoque verificado");
    }
}

class Pagamento {
    public void processar() {
        System.out.println("Pagamento aprovado");
    }
}

class Entrega {
    public void enviar() {
        System.out.println("Produto enviado");
    }
}
```

```text
Estoque verificado
Pagamento aprovado
Produto enviado
```

O cliente ganha uma operação mais simples e as regras de cada etapa ficam no subsistema. O acesso direto às classes internas ainda é possível se elas estiverem disponíveis. Uma fachada que absorve as regras de todos os serviços pode acumular responsabilidades demais.

Veja o [[APOO/Aula10/Padrões de projeto#Exemplo dos slides: transferência bancária|exemplo de transferência bancária da Aula10]] para comparar o cliente antes e depois da fachada.

## 3. Factory Method

O fluxo de entrega é o mesmo, mas o transporte depende do tipo de logística. `Logistica` concentra o fluxo em `realizarEntrega()` e delega a escolha do produto a `criarTransporte()`, que cada criadora concreta sobrescreve.

```java
public class Main {
    public static void main(String[] args) {
        Logistica terrestre = new LogisticaTerrestre();
        Logistica maritima = new LogisticaMaritima();

        terrestre.realizarEntrega();
        maritima.realizarEntrega();
    }
}

interface Transporte {
    void entregar();
}

class Caminhao implements Transporte {
    @Override
    public void entregar() {
        System.out.println("Entrega por terra");
    }
}

class Navio implements Transporte {
    @Override
    public void entregar() {
        System.out.println("Entrega por mar");
    }
}

abstract class Logistica {
    protected abstract Transporte criarTransporte();

    public void realizarEntrega() {
        Transporte transporte = criarTransporte();
        transporte.entregar();
    }
}

class LogisticaTerrestre extends Logistica {
    @Override
    protected Transporte criarTransporte() {
        return new Caminhao();
    }
}

class LogisticaMaritima extends Logistica {
    @Override
    protected Transporte criarTransporte() {
        return new Navio();
    }
}
```

```text
Entrega por terra
Entrega por mar
```

`Transporte` é o produto abstrato. `Logistica` é a criadora e as subclasses são as criadoras concretas. Em uma **Simple Factory**, um método como `criar(tipo)` costuma concentrar a escolha em um `switch`. No **Factory Method** do GoF, a chamada é polimórfica. Para incluir um avião nesse exemplo, é possível adicionar outro produto e outra criadora preservando o código de `realizarEntrega()`.

Veja o [[APOO/Aula10/Padrões de projeto#Exemplo dos slides: relatórios CSV e Markdown|exemplo dos relatórios CSV e Markdown da Aula10]] para identificar as duas hierarquias em outro contexto.

## 4. State (estado)

O mesmo pedido responde de formas diferentes a `avancar()` conforme a etapa em que está. O `Pedido` é o contexto, guarda o estado atual e delega a operação à interface `EstadoPedido`. Cada estado decide o que fazer e, neste exemplo, devolve o próximo estado.

```mermaid
flowchart LR
    Pendente -->|avancar: pagar| Pago
    Pago -->|avancar: enviar| Enviado
    Enviado -->|avancar: continua enviado| Enviado
```

```java
public class Main {
    public static void main(String[] args) {
        Pedido pedido = new Pedido();
        pedido.avancar();
        pedido.avancar();
        pedido.avancar();
    }
}

class Pedido {
    private EstadoPedido estado = new Pendente();

    public void avancar() {
        estado = estado.avancar();
    }
}

interface EstadoPedido {
    EstadoPedido avancar();
}

class Pendente implements EstadoPedido {
    @Override
    public EstadoPedido avancar() {
        System.out.println("Pedido pago");
        return new Pago();
    }
}

class Pago implements EstadoPedido {
    @Override
    public EstadoPedido avancar() {
        System.out.println("Pedido enviado");
        return new Enviado();
    }
}

class Enviado implements EstadoPedido {
    @Override
    public EstadoPedido avancar() {
        System.out.println("Pedido já foi enviado");
        return this;
    }
}
```

```text
Pedido pago
Pedido enviado
Pedido já foi enviado
```

Um atributo `estado` é só uma pista. Procure a delegação para um objeto que implementa o comportamento daquele estado. O padrão é útil quando várias operações acumulam condicionais sobre a mesma etapa. Para poucos estados e transições simples, um `enum` com um `switch` pode bastar.

Veja o [[APOO/Aula11/Diagrama de Estados e Padrão State#Exemplo próprio em Java: uma porta|exemplo da porta na Aula11]] para praticar com mais de uma operação por estado.

## 5. Observer (seminário)

Quando um canal publica um vídeo, todos os inscritos atuais precisam ser avisados. O canal é o **sujeito** (*subject*). Ele guarda uma lista de observadores e chama `atualizar()` em cada um. Cada inscrito decide como reagir à notificação.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Canal canal = new Canal();
        Observer joao = new Inscrito("João");
        Observer maria = new Inscrito("Maria");

        canal.inscrever(joao);
        canal.inscrever(maria);
        canal.publicarVideo("Design Patterns");

        canal.desinscrever(joao);
        canal.publicarVideo("Java");
    }
}

interface Observer {
    void atualizar(String mensagem);
}

class Inscrito implements Observer {
    private final String nome;

    public Inscrito(String nome) {
        this.nome = nome;
    }

    @Override
    public void atualizar(String mensagem) {
        System.out.println(nome + ": " + mensagem);
    }
}

class Canal {
    private final List<Observer> inscritos = new ArrayList<>();

    public void inscrever(Observer inscrito) {
        inscritos.add(inscrito);
    }

    public void desinscrever(Observer inscrito) {
        inscritos.remove(inscrito);
    }

    public void publicarVideo(String titulo) {
        for (Observer inscrito : inscritos) {
            inscrito.atualizar("Novo vídeo: " + titulo);
        }
    }
}
```

```text
João: Novo vídeo: Design Patterns
Maria: Novo vídeo: Design Patterns
Maria: Novo vídeo: Java
```

A relação é **um para muitos** e as inscrições podem mudar durante a vida do canal. Aqui, as notificações são síncronas e seguem a ordem da lista. Outras implementações podem adotar outra ordem. A interface `Observer` foi criada para o exemplo.

## 6. Chain of Responsibility (seminário)

O cliente precisa solicitar a aprovação de uma despesa e deixar que a cadeia encontre alguém com autorização. Neste exemplo, cada `Aprovador` conhece seu limite e o próximo responsável. O primeiro que puder aprovar encerra o processamento.

```java
public class Main {
    public static void main(String[] args) {
        Aprovador supervisor = new Aprovador("Supervisor", 1_000);
        Aprovador gerente = new Aprovador("Gerente", 5_000);
        Aprovador diretor = new Aprovador("Diretor", 20_000);

        supervisor.setProximo(gerente);
        gerente.setProximo(diretor);

        supervisor.aprovar(500);
        supervisor.aprovar(3_000);
        supervisor.aprovar(15_000);
        supervisor.aprovar(25_000);
    }
}

class Aprovador {
    private final String cargo;
    private final int limite;
    private Aprovador proximo;

    public Aprovador(String cargo, int limite) {
        this.cargo = cargo;
        this.limite = limite;
    }

    public void setProximo(Aprovador proximo) {
        this.proximo = proximo;
    }

    public void aprovar(int valor) {
        if (valor <= limite) {
            System.out.println(cargo + " aprovou");
        } else if (proximo != null) {
            proximo.aprovar(valor);
        } else {
            System.out.println("Solicitação negada");
        }
    }
}
```

```text
Supervisor aprovou
Gerente aprovou
Diretor aprovou
Solicitação negada
```

Para **R$ 3.000**, o supervisor encaminha, o gerente aprova e o diretor fica fora desse percurso. Os valores do exercício são em reais inteiros. Os três responsáveis usam a mesma classe porque a regra é idêntica e só muda o limite. Em uma cadeia de validação, por exemplo, cada etapa pode ter uma implementação própria.

Procure uma referência para o próximo *handler* e a decisão de encaminhar ou encerrar. Pode acontecer de a solicitação chegar ao fim sem ser atendida. Em variações como filtros HTTP, vários handlers podem atuar na mesma solicitação antes de encaminhá-la.

## 7. Decorator (seminário)

A cafeteria precisa combinar leite e chocolate com o café, sem criar uma classe para cada combinação. Cada decorador implementa `Cafe`, recebe outro `Cafe` e acrescenta sua parte ao resultado. O café envolvido pode ser simples ou já decorado.

```java
import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        Cafe cafe = new Chocolate(new Leite(new CafeSimples()));

        System.out.println(cafe.getDescricao());
        System.out.println(BigDecimal.valueOf(cafe.getPrecoEmCentavos(), 2));
    }
}

interface Cafe {
    String getDescricao();
    int getPrecoEmCentavos();
}

class CafeSimples implements Cafe {
    @Override
    public String getDescricao() {
        return "Café";
    }

    @Override
    public int getPrecoEmCentavos() {
        return 500;
    }
}

abstract class CafeDecorator implements Cafe {
    protected final Cafe cafe;

    protected CafeDecorator(Cafe cafe) {
        this.cafe = cafe;
    }
}

class Leite extends CafeDecorator {
    public Leite(Cafe cafe) {
        super(cafe);
    }

    @Override
    public String getDescricao() {
        return cafe.getDescricao() + ", leite";
    }

    @Override
    public int getPrecoEmCentavos() {
        return cafe.getPrecoEmCentavos() + 200;
    }
}

class Chocolate extends CafeDecorator {
    public Chocolate(Cafe cafe) {
        super(cafe);
    }

    @Override
    public String getDescricao() {
        return cafe.getDescricao() + ", chocolate";
    }

    @Override
    public int getPrecoEmCentavos() {
        return cafe.getPrecoEmCentavos() + 300;
    }
}
```

```text
Café, leite, chocolate
10.00
```

Cliente, componente e decoradores conversam pelo mesmo contrato, `Cafe`. Inverter `Leite` e `Chocolate` mantém o total do exemplo, mas muda a descrição. Uma aplicação na biblioteca Java é `BufferedInputStream`, que envolve outro `InputStream` e acrescenta um buffer à leitura. [Documentação do `BufferedInputStream`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/BufferedInputStream.html)

## Comparação rápida

| Padrão | Pergunta que ajuda a identificar | Pista no código |
| --- | --- | --- |
| Singleton | Quem garante a instância única? | Construtor privado e `getInstance()` |
| Facade | Onde está a entrada simplificada do subsistema? | Uma operação coordena vários serviços internos |
| Factory Method | Quem escolhe o tipo concreto a criar? | Subclasses sobrescrevem o método de criação |
| State | Quem responde pela etapa atual? | O contexto delega ao objeto que representa o estado |
| Observer | Quem precisa saber que algo aconteceu? | Registro de vários observadores e chamada de atualização |
| Chain of Responsibility | Quem pode processar esta solicitação? | Cada handler pode chamar o próximo |
| Decorator | Como acrescentar uma funcionalidade ao mesmo tipo de objeto? | Um componente envolve outro do mesmo contrato e delega a ele |

- **Facade × Decorator.** A fachada oferece operações mais simples para um subsistema. O decorador acrescenta comportamento por meio do contrato que o cliente já usa.
- **Observer × Chain of Responsibility.** O Observer distribui a mesma notificação aos inscritos. A cadeia entrega a solicitação ao primeiro handler, que decide se chama o próximo.
- **State × Chain of Responsibility.** No exemplo do pedido, o próximo estado define o que acontece na próxima chamada de `avancar()`. Na cadeia de aprovação, o próximo handler pode receber a mesma solicitação na chamada atual.
- **Singleton × Factory Method.** Singleton controla a quantidade de instâncias. Factory Method determina o tipo do produto usando uma criadora concreta.

## Relação com SOLID

| Princípio | Onde aparece nos exemplos |
| --- | --- |
| **SRP** — responsabilidade única | Cada estado concentra as regras de uma etapa. A fachada coordena os serviços e cada serviço cuida das suas próprias regras. |
| **OCP** — aberto para extensão e fechado para modificação | Uma nova criadora pode acrescentar um tipo de entrega preservando o fluxo de `Logistica`. Um novo adicional pode ser implementado como mais um decorador de `Cafe`. |
| **DIP** — inversão de dependência | `Logistica` trabalha com `Transporte`, e `Canal` trabalha com `Observer`. Uma chamada direta a um Singleton concreto por toda a aplicação pode dificultar substituições. |

O efeito sobre SOLID depende de como as responsabilidades e os contratos foram definidos. Veja a [[APOO/Aula9/Princípios de Design e Projetos Flexíveis#4. SOLID: visão geral|visão geral de SOLID da Aula9]].

## Simulado para a prova

1. Um sistema precisa garantir uma única instância para as configurações. Qual padrão atende a esse requisito? A) Facade · B) Singleton · C) Factory Method · D) State.
2. Duas threads encontram `instancia == null` em um Singleton de inicialização tardia, sem sincronização. O que pode acontecer?
3. Uma classe oferece `finalizarCompra()` e chama estoque, pagamento e entrega. Qual padrão ela exemplifica e o que o cliente ganha?
4. `Logistica.realizarEntrega()` chama `criarTransporte()`. Quem escolhe o produto no exemplo de Factory Method? Como essa escolha costuma acontecer em uma Simple Factory?
5. Qual é a saída da terceira chamada a `pedido.avancar()`? Qual objeto decide essa resposta?
6. No exercício do canal, quem recebe a notificação de `Java` depois da remoção do João? Qual padrão explica isso?
7. Uma despesa de exatamente **R$ 5.000** chega ao supervisor. Quem aprova? O diretor chega a analisar a despesa?
8. Qual descrição e qual preço saem de `new Leite(new Chocolate(new CafeSimples()))`?
9. Um botão avisa todos os ouvintes registrados a cada clique. Uma requisição passa por etapas de validação e pode parar na primeira falha. Que padrão corresponde a cada caso?
10. Como acrescentar `Chantilly` por R$ 4 usando Decorator? Que princípio explica a possibilidade de ampliar as opções preservando `CafeSimples`?

> [!tip]- Gabarito comentado
> 1. **B, Singleton.** A classe controla a criação e fornece a mesma instância por `getInstance()`.
> 2. **Podem surgir duas instâncias.** As duas threads podem passar pela condição antes de qualquer uma publicar a referência.
> 3. **Facade.** O cliente tem uma operação de alto nível e deixa para a fachada a coordenação dos serviços.
> 4. **A classe criadora concreta.** No Factory Method, a implementação sobrescrita escolhe o produto. Em uma Simple Factory, a escolha normalmente está concentrada em um método que examina um parâmetro.
> 5. **`Pedido já foi enviado`.** Quem responde é o estado `Enviado`, ao qual `Pedido` delega.
> 6. **Só Maria.** No Observer, a publicação percorre a lista de inscritos naquele momento.
> 7. **O gerente aprova.** Como `5_000 <= 5_000`, a chamada termina no gerente e o diretor fica fora do percurso.
> 8. **`Café, chocolate, leite` e `10.00`.** A camada de chocolate acrescenta sua descrição primeiro. O preço continua sendo R$ 5 do café mais R$ 3 do chocolate e R$ 2 do leite.
> 9. **Observer no botão e Chain of Responsibility na requisição.** Um distribui o aviso aos inscritos, o outro decide se a solicitação seguirá para a próxima etapa.
> 10. **Crie `Chantilly` como outro `CafeDecorator`**, acrescente seu nome à descrição e some `400` ao valor em centavos. É um exemplo de **OCP**.

Para praticar a implementação, use os [[APOO/Aula13/EXERCÍCIOS DE PADRÕES DE PROJETO|exercícios de código com soluções]].
