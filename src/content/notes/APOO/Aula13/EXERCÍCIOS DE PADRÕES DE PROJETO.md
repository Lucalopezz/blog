# EXERCÍCIOS DE PADRÕES DE PROJETO

Sete exercícios curtos em Java, um por padrão da [[APOO/Aula13/RESUMO PARA A PROVA 2|prova 2]]. Tente reproduzir a saída antes de abrir a solução. Para rodar uma solução, salve o bloco em `Main.java` e execute `java Main.java` com um JDK 21 ou mais recente.

## 1. Singleton — contador de visitas

Dois pontos do programa registram visitas na mesma aplicação. Implemente `ContadorVisitas` com **Singleton**, um método `registrar()` e outro chamado `total()`. Obtenha o contador duas vezes pelo método `getInstance()`, registre uma visita por referência e imprima o total.

```text
2
```

```mermaid
classDiagram
    class ContadorVisitas {
        -INSTANCIA: ContadorVisitas$
        -visitas: int
        -ContadorVisitas()
        +getInstance()$ ContadorVisitas
        +registrar() void
        +total() int
    }
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         ContadorVisitas a = ContadorVisitas.getInstance();
>         ContadorVisitas b = ContadorVisitas.getInstance();
>         a.registrar();
>         b.registrar();
>         System.out.println(a.total());
>     }
> }
>
> final class ContadorVisitas {
>     private static final ContadorVisitas INSTANCIA = new ContadorVisitas();
>     private int visitas;
>
>     private ContadorVisitas() {}
>
>     public static ContadorVisitas getInstance() {
>         return INSTANCIA;
>     }
>
>     public void registrar() {
>         visitas++;
>     }
>
>     public int total() {
>         return visitas;
>     }
> }
> ```
>
> As duas referências incrementam o mesmo contador. O exercício registra visitas em uma única thread.

## 2. Facade — preparar a sala

Para começar uma apresentação, é preciso ligar o projetor e baixar a tela, nessa ordem. Crie as classes `Projetor` e `Tela` e exponha uma única operação `prepararApresentacao()` em uma **Facade**. No `main`, chame só a fachada.

```text
Projetor ligado
Tela baixada
```

```mermaid
classDiagram
    class SalaFacade {
        -projetor: Projetor
        -tela: Tela
        +prepararApresentacao() void
    }
    class Projetor {
        +ligar() void
    }
    class Tela {
        +baixar() void
    }
    SalaFacade --> Projetor
    SalaFacade --> Tela
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         new SalaFacade().prepararApresentacao();
>     }
> }
>
> class SalaFacade {
>     private final Projetor projetor = new Projetor();
>     private final Tela tela = new Tela();
>
>     public void prepararApresentacao() {
>         projetor.ligar();
>         tela.baixar();
>     }
> }
>
> class Projetor {
>     public void ligar() {
>         System.out.println("Projetor ligado");
>     }
> }
>
> class Tela {
>     public void baixar() {
>         System.out.println("Tela baixada");
>     }
> }
> ```
>
> A fachada reúne as duas chamadas na ordem de uso.

## 3. Factory Method — enviar um aviso

Um programa envia o mesmo aviso por e-mail ou SMS. Crie uma classe base `Notificador` com o método `enviar(mensagem)`. Use **Factory Method** para que cada subclasse escolha o objeto `Canal` usado pelo fluxo de envio. Envie `Olá` uma vez por cada canal.

```text
E-mail: Olá
SMS: Olá
```

```mermaid
classDiagram
    class Canal {
        <<interface>>
        +enviar(mensagem: String) void
    }
    class CanalEmail {
        +enviar(mensagem: String) void
    }
    class CanalSms {
        +enviar(mensagem: String) void
    }
    class Notificador {
        <<abstract>>
        #criarCanal()* Canal
        +enviar(mensagem: String) void
    }
    class NotificadorEmail {
        #criarCanal() Canal
    }
    class NotificadorSms {
        #criarCanal() Canal
    }
    Canal <|.. CanalEmail
    Canal <|.. CanalSms
    Notificador <|-- NotificadorEmail
    Notificador <|-- NotificadorSms
    Notificador ..> Canal
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Notificador email = new NotificadorEmail();
>         Notificador sms = new NotificadorSms();
>
>         email.enviar("Olá");
>         sms.enviar("Olá");
>     }
> }
>
> interface Canal {
>     void enviar(String mensagem);
> }
>
> class CanalEmail implements Canal {
>     @Override
>     public void enviar(String mensagem) {
>         System.out.println("E-mail: " + mensagem);
>     }
> }
>
> class CanalSms implements Canal {
>     @Override
>     public void enviar(String mensagem) {
>         System.out.println("SMS: " + mensagem);
>     }
> }
>
> abstract class Notificador {
>     protected abstract Canal criarCanal();
>
>     public void enviar(String mensagem) {
>         Canal canal = criarCanal();
>         canal.enviar(mensagem);
>     }
> }
>
> class NotificadorEmail extends Notificador {
>     @Override
>     protected Canal criarCanal() {
>         return new CanalEmail();
>     }
> }
>
> class NotificadorSms extends Notificador {
>     @Override
>     protected Canal criarCanal() {
>         return new CanalSms();
>     }
> }
> ```
>
> `Canal` é a abstração do produto (`CanalEmail` e `CanalSms` são os produtos concretos). `Notificador` é a criadora: `enviar(mensagem)` define o fluxo comum usando a interface `Canal`, enquanto `criarCanal()` é o *factory method* sobrescrito por `NotificadorEmail` e `NotificadorSms` para decidir qual produto instanciar.

## 4. State — botão de reprodução

Um player começa pausado. Ao apertar o botão, ele começa a tocar. Ao apertar de novo, ele pausa. Implemente **State** com um objeto para cada estado. O player deve delegar o clique ao estado atual. Teste três cliques.

```text
Tocando
Pausado
Tocando
```

```mermaid
classDiagram
    class Player {
        -estado: EstadoPlayer
        +clicar() void
    }
    class EstadoPlayer {
        <<interface>>
        +clicar() EstadoPlayer
    }
    class Pausado {
        +clicar() EstadoPlayer
    }
    class Tocando {
        +clicar() EstadoPlayer
    }
    Player o--> EstadoPlayer
    EstadoPlayer <|.. Pausado
    EstadoPlayer <|.. Tocando
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Player player = new Player();
>         player.clicar();
>         player.clicar();
>         player.clicar();
>     }
> }
>
> class Player {
>     private EstadoPlayer estado = new Pausado();
>
>     public void clicar() {
>         estado = estado.clicar();
>     }
> }
>
> interface EstadoPlayer {
>     EstadoPlayer clicar();
> }
>
> class Pausado implements EstadoPlayer {
>     @Override
>     public EstadoPlayer clicar() {
>         System.out.println("Tocando");
>         return new Tocando();
>     }
> }
>
> class Tocando implements EstadoPlayer {
>     @Override
>     public EstadoPlayer clicar() {
>         System.out.println("Pausado");
>         return new Pausado();
>     }
> }
> ```
>
> Cada estado executa a ação do clique e devolve o estado que o player guarda para a próxima chamada.

## 5. Observer — alerta de reposição

Ana e Rui querem saber quando um teclado voltar ao estoque. Implemente **Observer** para que a loja aceite inscrições e avise todos os interessados em `repor(produto)`. Inscreva os dois clientes e reponha `Teclado`.

```text
Ana recebeu aviso: Teclado
Rui recebeu aviso: Teclado
```

```mermaid
classDiagram
    class Loja {
        -clientes: List~Cliente~
        +inscrever(cliente: Cliente) void
        +repor(produto: String) void
    }
    class Cliente {
        <<interface>>
        +avisar(produto: String) void
    }
    class ClienteAviso {
        -nome: String
        +avisar(produto: String) void
    }
    Loja o--> Cliente
    Cliente <|.. ClienteAviso
```

> [!tip]- Solução
>
> ```java
> import java.util.ArrayList;
> import java.util.List;
>
> public class Main {
>     public static void main(String[] args) {
>         Loja loja = new Loja();
>         loja.inscrever(new ClienteAviso("Ana"));
>         loja.inscrever(new ClienteAviso("Rui"));
>         loja.repor("Teclado");
>     }
> }
>
> interface Cliente {
>     void avisar(String produto);
> }
>
> class ClienteAviso implements Cliente {
>     private final String nome;
>
>     public ClienteAviso(String nome) {
>         this.nome = nome;
>     }
>
>     @Override
>     public void avisar(String produto) {
>         System.out.println(nome + " recebeu aviso: " + produto);
>     }
> }
>
> class Loja {
>     private final List<Cliente> clientes = new ArrayList<>();
>
>     public void inscrever(Cliente cliente) {
>         clientes.add(cliente);
>     }
>
>     public void repor(String produto) {
>         for (Cliente cliente : clientes) {
>             cliente.avisar(produto);
>         }
>     }
> }
> ```
>
> `Loja` publica o evento e chama o método dos clientes inscritos. Cada inscrição fornece a própria reação.

## 6. Chain of Responsibility — encaminhar chamados

Uma central tem dois atendentes. O primeiro resolve chamados de `senha`, e o segundo resolve chamados de `internet`. Use **Chain of Responsibility** para encaminhar cada chamado até alguém que possa resolvê-lo. Envie `senha`, `internet` e `impressora`, sempre pelo primeiro atendente.

```text
Resolvido por Ana
Resolvido por Rui
Sem responsável
```

```mermaid
classDiagram
    class Atendente {
        -nome: String
        -assunto: String
        -proximo: Atendente
        +atender(chamado: String) void
    }
    Atendente --> Atendente : proximo
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Atendente rui = new Atendente("Rui", "internet", null);
>         Atendente ana = new Atendente("Ana", "senha", rui);
>         ana.atender("senha");
>         ana.atender("internet");
>         ana.atender("impressora");
>     }
> }
>
> class Atendente {
>     private final String nome;
>     private final String assunto;
>     private final Atendente proximo;
>
>     public Atendente(String nome, String assunto, Atendente proximo) {
>         this.nome = nome;
>         this.assunto = assunto;
>         this.proximo = proximo;
>     }
>
>     public void atender(String chamado) {
>         if (assunto.equals(chamado)) {
>             System.out.println("Resolvido por " + nome);
>         } else if (proximo != null) {
>             proximo.atender(chamado);
>         } else {
>             System.out.println("Sem responsável");
>         }
>     }
> }
> ```
>
> Cada atendente recebe no construtor o próximo da cadeia. Ana encaminha `internet` para Rui. `impressora` chega ao fim da cadeia sem atendimento.

## 7. Decorator — texto entre colchetes

Um componente fornece o texto `Olá`. Crie um **Decorator** que envolva o componente e coloque o resultado entre colchetes. Use a mesma interface nos dois objetos. Imprima o texto original, com um decorador e com dois decoradores empilhados.

```text
Olá
[Olá]
[[Olá]]
```

```mermaid
classDiagram
    class Texto {
        <<interface>>
        +renderizar() String
    }
    class TextoSimples {
        -conteudo: String
        +renderizar() String
    }
    class TextoDecorator {
        <<abstract>>
        #texto: Texto
    }
    class ComColchetes {
        +renderizar() String
    }
    Texto <|.. TextoSimples
    Texto <|.. TextoDecorator
    TextoDecorator o--> Texto
    TextoDecorator <|-- ComColchetes
```

> [!tip]- Solução
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Texto original = new TextoSimples("Olá");
>         Texto emColchetes = new ComColchetes(original);
>         Texto duasCamadas = new ComColchetes(emColchetes);
>         System.out.println(original.renderizar());
>         System.out.println(emColchetes.renderizar());
>         System.out.println(duasCamadas.renderizar());
>     }
> }
>
> interface Texto {
>     String renderizar();
> }
>
> class TextoSimples implements Texto {
>     private final String conteudo;
>
>     public TextoSimples(String conteudo) {
>         this.conteudo = conteudo;
>     }
>
>     @Override
>     public String renderizar() {
>         return conteudo;
>     }
> }
>
> abstract class TextoDecorator implements Texto {
>     protected final Texto texto;
>
>     protected TextoDecorator(Texto texto) {
>         this.texto = texto;
>     }
> }
>
> class ComColchetes extends TextoDecorator {
>     public ComColchetes(Texto texto) {
>         super(texto);
>     }
>
>     @Override
>     public String renderizar() {
>         return "[" + texto.renderizar() + "]";
>     }
> }
> ```
>
> `TextoDecorator` guarda a referência para o `Texto` envolvido, e cada decorador concreto (`ComColchetes`) chama `renderizar()` nele e acrescenta seu próprio par de colchetes.
