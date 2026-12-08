# POSSÍVEIS EXERCÍCIOS PARA A PROVA 2

Lista de treino no estilo dos exercícios propostos pelo professor ao final das aulas da [[APOO/Aula13/RESUMO PARA A PROVA 2|Prova 2]] (Padrões de Projeto, Diagrama de Estados/State e Refatoração). Tente resolver no papel ou em Java antes de abrir o gabarito.

---

## 1. Factory Method — geração de documentos fiscais

*(Estilo do exercício de relatórios/MyLog da [[APOO/Aula10/Padrões de projeto|Aula 10]])*

Um sistema precisa gerar e salvar documentos em diferentes formatos (**PDF** e **XML**). O fluxo de emissão é sempre o mesmo:

1. Criar o formatador adequado.
2. Formatar o conteúdo recebido.
3. Imprimir a confirmação `"Documento salvo: <conteúdo formatado>"`.

**Pede-se:**

1. Identifique quem é o **Produto**, os **Produtos Concretos**, a **Criadora** e as **Criadoras Concretas**.
2. Implemente em Java usando **Factory Method** (sem `if`/`switch` para escolher o formato).
3. Explique o que precisaria ser criado para adicionar o formato **JSON** sem alterar o método de emissão da classe base.

```mermaid
classDiagram
    class EmissorDocumento {
        +emitir(conteudo: String) void
    }
    class FormatadorDocumento {
        +formatar(conteudo: String) String
    }
    EmissorDocumento ..> FormatadorDocumento : varia entre PDF e XML
```

> [!tip]- Gabarito e solução em Java
>
> **Papéis no padrão:**
> - **Produto:** `FormatadorDocumento`
> - **Produtos concretos:** `FormatadorPdf`, `FormatadorXml`
> - **Criadora:** `EmissorDocumento` (define o fluxo em `emitir(String conteudo)` e declara `criarFormatador()`)
> - **Criadoras concretas:** `EmissorPdf`, `EmissorXml`
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         EmissorDocumento emissorPdf = new EmissorPdf();
>         EmissorDocumento emissorXml = new EmissorXml();
>
>         emissorPdf.emitir("NF-102");
>         emissorXml.emitir("NF-102");
>     }
> }
>
> interface FormatadorDocumento {
>     String formatar(String conteudo);
> }
>
> class FormatadorPdf implements FormatadorDocumento {
>     @Override
>     public String formatar(String conteudo) {
>         return "[PDF] " + conteudo;
>     }
> }
>
> class FormatadorXml implements FormatadorDocumento {
>     @Override
>     public String formatar(String conteudo) {
>         return "<doc>" + conteudo + "</doc>";
>     }
> }
>
> abstract class EmissorDocumento {
>     protected abstract FormatadorDocumento criarFormatador();
>
>     public void emitir(String conteudo) {
>         FormatadorDocumento formatador = criarFormatador();
>         String saida = formatador.formatar(conteudo);
>         System.out.println("Documento salvo: " + saida);
>     }
> }
>
> class EmissorPdf extends EmissorDocumento {
>     @Override
>     protected FormatadorDocumento criarFormatador() {
>         return new FormatadorPdf();
>     }
> }
>
> class EmissorXml extends EmissorDocumento {
>     @Override
>     protected FormatadorDocumento criarFormatador() {
>         return new FormatadorXml();
>     }
> }
> ```
>
> **Para adicionar JSON:** cria-se `FormatadorJson implements FormatadorDocumento` e `EmissorJson extends EmissorDocumento` retornando `new FormatadorJson()`. O método `EmissorDocumento.emitir(...)` não é alterado (**OCP**).

---

## 2. Diagrama de Estados + Padrão State — ciclo de vida de um pedido

*(Estilo dos exercícios de Mario Bros e Jogo de Dados da [[APOO/Aula11/Diagrama de Estados e Padrão State|Aula 11]])*

Um pedido de loja virtual passa pelos estados **AguardandoPagamento**, **Pago** e **Cancelado**, obedecendo às regras:

- O pedido começa em **AguardandoPagamento**.
- Em **AguardandoPagamento**:
  - evento `pagar()` → vai para **Pago** e imprime `"Pagamento confirmado"`.
  - evento `cancelar()` → vai para **Cancelado** e imprime `"Pedido cancelado"`.
- Em **Pago**:
  - evento `pagar()` → mantém em **Pago** e imprime `"Pedido já está pago"`.
  - evento `cancelar()` → vai para **Cancelado** e imprime `"Estorno realizado e pedido cancelado"`.
- Em **Cancelado**:
  - `pagar()` ou `cancelar()` → mantém em **Cancelado** e imprime `"Operação inválida: pedido cancelado"`.

**Pede-se:**

1. Modele as transições em um diagrama de estados.
2. Implemente o cenário em Java usando o padrão **State** (sem `if`/`switch` no `Pedido` testando o estado atual).

```mermaid
classDiagram
    class Pedido {
        +pagar() void
        +cancelar() void
    }
    note for Pedido "Estados possíveis:<br/>AguardandoPagamento -> Pago -> Cancelado"
```

> [!tip]- Gabarito e solução em Java
>
> ```mermaid
> stateDiagram-v2
>     [*] --> AguardandoPagamento
>     AguardandoPagamento --> Pago : pagar / Pagamento confirmado
>     AguardandoPagamento --> Cancelado : cancelar / Pedido cancelado
>     Pago --> Pago : pagar / Pedido já está pago
>     Pago --> Cancelado : cancelar / Estorno realizado e pedido cancelado
>     Cancelado --> Cancelado : pagar ou cancelar / Operação inválida
> ```
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Pedido pedido = new Pedido();
>         pedido.pagar();
>         pedido.pagar();
>         pedido.cancelar();
>         pedido.pagar();
>     }
> }
>
> interface EstadoPedido {
>     void pagar(Pedido pedido);
>     void cancelar(Pedido pedido);
> }
>
> class Pedido {
>     private EstadoPedido estado = new AguardandoPagamento();
>
>     public void definirEstado(EstadoPedido novoEstado) {
>         this.estado = novoEstado;
>     }
>
>     public void pagar() {
>         estado.pagar(this);
>     }
>
>     public void cancelar() {
>         estado.cancelar(this);
>     }
> }
>
> class AguardandoPagamento implements EstadoPedido {
>     @Override
>     public void pagar(Pedido pedido) {
>         System.out.println("Pagamento confirmado");
>         pedido.definirEstado(new Pago());
>     }
>
>     @Override
>     public void cancelar(Pedido pedido) {
>         System.out.println("Pedido cancelado");
>         pedido.definirEstado(new Cancelado());
>     }
> }
>
> class Pago implements EstadoPedido {
>     @Override
>     public void pagar(Pedido pedido) {
>         System.out.println("Pedido já está pago");
>     }
>
>     @Override
>     public void cancelar(Pedido pedido) {
>         System.out.println("Estorno realizado e pedido cancelado");
>         pedido.definirEstado(new Cancelado());
>     }
> }
>
> class Cancelado implements EstadoPedido {
>     @Override
>     public void pagar(Pedido pedido) {
>         System.out.println("Operação inválida: pedido cancelado");
>     }
>
>     @Override
>     public void cancelar(Pedido pedido) {
>         System.out.println("Operação inválida: pedido cancelado");
>     }
> }
> ```

---

## 3. Facade + Singleton — checkout de matrícula

*(Estilo dos exemplos de fachada bancária e Singleton da [[APOO/Aula10/Padrões de projeto|Aula 10]])*

Para matricular um aluno em uma disciplina, o cliente hoje precisa chamar manualmente três classes na ordem exata:
1. `ValidadorPreRequisitos.validar(aluno, disciplina)`
2. `Financeiro.gerarCobranca(aluno)`
3. `RegistroAcademico.confirmar(aluno, disciplina)`

Além disso, todas as operações do sistema devem registrar mensagens em um único objeto `AuditorLog` compartilhado por toda a aplicação.

**Pede-se:**

1. Crie uma **Facade** (`MatriculaFacade`) com um único método `matricular(String aluno, String disciplina)`.
2. Implemente `AuditorLog` como **Singleton** e faça a fachada registrar `"Matrícula concluída: <aluno> em <disciplina>"`.

```mermaid
classDiagram
    class Cliente
    class ValidadorPreRequisitos {
        +validar(aluno: String, disciplina: String) void
    }
    class Financeiro {
        +gerarCobranca(aluno: String) void
    }
    class RegistroAcademico {
        +confirmar(aluno: String, disciplina: String) void
    }
    class AuditorLog {
        +registrar(evento: String) void
    }
    Cliente ..> ValidadorPreRequisitos : 1
    Cliente ..> Financeiro : 2
    Cliente ..> RegistroAcademico : 3
    Cliente ..> AuditorLog : instância única
```

> [!tip]- Gabarito e solução em Java
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         MatriculaFacade facade = new MatriculaFacade();
>         facade.matricular("Ana", "APOO");
>     }
> }
>
> final class AuditorLog {
>     private static final AuditorLog INSTANCIA = new AuditorLog();
>
>     private AuditorLog() {}
>
>     public static AuditorLog getInstance() {
>         return INSTANCIA;
>     }
>
>     public void registrar(String evento) {
>         System.out.println("[LOG] " + evento);
>     }
> }
>
> class ValidadorPreRequisitos {
>     public void validar(String aluno, String disciplina) {
>         System.out.println("Pré-requisitos validados para " + aluno + " em " + disciplina);
>     }
> }
>
> class Financeiro {
>     public void gerarCobranca(String aluno) {
>         System.out.println("Cobrança gerada para " + aluno);
>     }
> }
>
> class RegistroAcademico {
>     public void confirmar(String aluno, String disciplina) {
>         System.out.println("Matrícula confirmada: " + aluno + " -> " + disciplina);
>     }
> }
>
> class MatriculaFacade {
>     private final ValidadorPreRequisitos validador = new ValidadorPreRequisitos();
>     private final Financeiro financeiro = new Financeiro();
>     private final RegistroAcademico registro = new RegistroAcademico();
>
>     public void matricular(String aluno, String disciplina) {
>         validador.validar(aluno, disciplina);
>         financeiro.gerarCobranca(aluno);
>         registro.confirmar(aluno, disciplina);
>         AuditorLog.getInstance().registrar("Matrícula concluída: " + aluno + " em " + disciplina);
>     }
> }
> ```

---

## 4. Chain of Responsibility vs. Decorator (seminários)

Considere os dois cenários abaixo:

- **Cenário A:** Um pedido de reembolso passa por níveis de aprovação em sequência: até R$ 200 o **Atendente** aprova; até R$ 1.000 o **Gerente** aprova; acima disso vai para a **Diretoria**.
- **Cenário B:** Um ingresso de cinema tem preço base de R$ 30,00, e o cliente pode combinar opcionalmente **Óculos 3D** (+R$ 8,00) e **Combo Pipoca** (+R$ 22,00) em tempo de execução.

**Pede-se:**

1. Qual padrão se aplica melhor ao **Cenário A** e qual se aplica ao **Cenário B**? Justifique.
2. Implemente o **Cenário A** em Java usando o padrão escolhido.

```mermaid
classDiagram
    class PedidoReembolso {
        +valor: double
    }
    class Atendente {
        +limite = 200
    }
    class Gerente {
        +limite = 1000
    }
    class Diretoria {
        +semLimite
    }
    PedidoReembolso ..> Atendente
    Atendente ..> Gerente
    Gerente ..> Diretoria
```

> [!tip]- Gabarito e solução em Java
>
> - **Cenário A → Chain of Responsibility:** cada elo da cadeia verifica se consegue tratar a solicitação; se não puder, encaminha para o próximo elo (`proximo`).
> - **Cenário B → Decorator:** permite empilhar responsabilidades/custos adicionais sobre um objeto base dinamicamente, evitando criar subclasses para cada combinação (`IngressoCom3D`, `IngressoComPipoca`, `IngressoCom3DEPipoca`, etc.).
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Aprovador atendente = new Atendente();
>         Aprovador gerente = new Gerente();
>         Aprovador diretoria = new Diretoria();
>
>         atendente.definirProximo(gerente);
>         gerente.definirProximo(diretoria);
>
>         atendente.aprovar(150);
>         atendente.aprovar(750);
>         atendente.aprovar(2500);
>     }
> }
>
> abstract class Aprovador {
>     protected Aprovador proximo;
>
>     public void definirProximo(Aprovador proximo) {
>         this.proximo = proximo;
>     }
>
>     public abstract void aprovar(double valor);
> }
>
> class Atendente extends Aprovador {
>     @Override
>     public void aprovar(double valor) {
>         if (valor <= 200) {
>             System.out.println("Atendente aprovou R$ " + valor);
>         } else if (proximo != null) {
>             proximo.aprovar(valor);
>         }
>     }
> }
>
> class Gerente extends Aprovador {
>     @Override
>     public void aprovar(double valor) {
>         if (valor <= 1000) {
>             System.out.println("Gerente aprovou R$ " + valor);
>         } else if (proximo != null) {
>             proximo.aprovar(valor);
>         }
>     }
> }
>
> class Diretoria extends Aprovador {
>     @Override
>     public void aprovar(double valor) {
>         System.out.println("Diretoria aprovou R$ " + valor);
>     }
> }
> ```

---

## 5. Observer — alertas de monitoramento de servidor

*(Seminário de Observer — [[APOO/Aula13/RESUMO PARA A PROVA 2|Resumo da Prova 2]])*

Um sistema monitora o uso de CPU de um servidor (`ServidorMonitorado`). Sempre que `atualizarCarga(int usoCpu)` registra um valor acima de `80%`, todos os interessados cadastrados devem ser notificados:

- O **painel de status** exibe: `"Painel: CPU em <usoCpu>%"`.
- O **serviço de alerta por e-mail** exibe: `"E-mail enviado: alerta de CPU em <usoCpu>%"`.
- Deve ser possível **inscrever** e **remover** interessados em tempo de execução sem alterar a classe `ServidorMonitorado`.

**Pede-se:**

1. Identifique quem é o **Subject** (sujeito/publicador) e quem são os **Observers** (observadores).
2. Implemente o cenário em Java usando o padrão **Observer** (testando uma notificação com os dois inscritos, removendo o e-mail e notificando novamente).

```mermaid
classDiagram
    class ServidorMonitorado {
        +atualizarCarga(usoCpu: int) void
    }
    class PainelStatus
    class AlertaEmail
    ServidorMonitorado ..> PainelStatus : avisa se CPU > 80%
    ServidorMonitorado ..> AlertaEmail : avisa se CPU > 80%
```

> [!tip]- Gabarito e solução em Java
>
> - **Subject:** `ServidorMonitorado` (mantém a lista de assinantes e dispara as notificações).
> - **Observer:** interface `ObservadorServidor`; **ConcreteObservers:** `PainelStatus` e `AlertaEmail`.
>
> ```java
> import java.util.ArrayList;
> import java.util.List;
>
> public class Main {
>     public static void main(String[] args) {
>         ServidorMonitorado servidor = new ServidorMonitorado();
>         ObservadorServidor painel = new PainelStatus();
>         ObservadorServidor email = new AlertaEmail();
>
>         servidor.inscrever(painel);
>         servidor.inscrever(email);
>
>         servidor.atualizarCarga(65); // não dispara alerta
>         servidor.atualizarCarga(92); // notifica painel e e-mail
>
>         servidor.remover(email);
>         servidor.atualizarCarga(88); // notifica apenas painel
>     }
> }
>
> interface ObservadorServidor {
>     void notificar(int usoCpu);
> }
>
> class PainelStatus implements ObservadorServidor {
>     @Override
>     public void notificar(int usoCpu) {
>         System.out.println("Painel: CPU em " + usoCpu + "%");
>     }
> }
>
> class AlertaEmail implements ObservadorServidor {
>     @Override
>     public void notificar(int usoCpu) {
>         System.out.println("E-mail enviado: alerta de CPU em " + usoCpu + "%");
>     }
> }
>
> class ServidorMonitorado {
>     private final List<ObservadorServidor> observadores = new ArrayList<>();
>
>     public void inscrever(ObservadorServidor observador) {
>         observadores.add(observador);
>     }
>
>     public void remover(ObservadorServidor observador) {
>         observadores.remove(observador);
>     }
>
>     public void atualizarCarga(int usoCpu) {
>         if (usoCpu > 80) {
>             for (ObservadorServidor observador : observadores) {
>                 observador.notificar(usoCpu);
>             }
>         }
>     }
> }
> ```

---

## 6. Decorator — ingresso de cinema com adicionais

*(Seminário de Decorator — [[APOO/Aula13/RESUMO PARA A PROVA 2|Resumo da Prova 2]])*

Um ingresso de cinema padrão custa **R$ 30,00** e tem descrição `"Ingresso padrão"`. O cliente pode combinar opcionais dinamicamente, sem criar uma subclasse para cada combinação:

- **Óculos 3D:** soma `R$ 8,00` e acrescenta `", Óculos 3D"` à descrição.
- **Combo Pipoca:** soma `R$ 22,00` e acrescenta `", Combo Pipoca"` à descrição.

**Pede-se:**

1. Implemente em Java usando o padrão **Decorator** completo (com a classe abstrata intermediária `IngressoDecorator`, seguindo o modelo do `CafeDecorator` do resumo).
2. No `main`, monte um ingresso padrão com **Óculos 3D** e **Combo Pipoca**, e imprima a descrição final e o preço total (`60.0`).

```mermaid
classDiagram
    class Ingresso {
        +getDescricao() String
        +getPreco() double
    }
    note for Ingresso "Base: Ingresso padrão (R$ 30,00)<br/>Adicionais combináveis: Óculos 3D (+R$ 8,00), Combo Pipoca (+R$ 22,00)"
```

> [!tip]- Gabarito e solução em Java
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         Ingresso ingresso = new ComboPipoca(new Oculos3D(new IngressoPadrao()));
>
>         System.out.println(ingresso.getDescricao());
>         System.out.println(ingresso.getPreco());
>     }
> }
>
> interface Ingresso {
>     String getDescricao();
>     double getPreco();
> }
>
> class IngressoPadrao implements Ingresso {
>     @Override
>     public String getDescricao() {
>         return "Ingresso padrão";
>     }
>
>     @Override
>     public double getPreco() {
>         return 30.0;
>     }
> }
>
> abstract class IngressoDecorator implements Ingresso {
>     protected final Ingresso ingresso;
>
>     protected IngressoDecorator(Ingresso ingresso) {
>         this.ingresso = ingresso;
>     }
> }
>
> class Oculos3D extends IngressoDecorator {
>     public Oculos3D(Ingresso ingresso) {
>         super(ingresso);
>     }
>
>     @Override
>     public String getDescricao() {
>         return ingresso.getDescricao() + ", Óculos 3D";
>     }
>
>     @Override
>     public double getPreco() {
>         return ingresso.getPreco() + 8.0;
>     }
> }
>
> class ComboPipoca extends IngressoDecorator {
>     public ComboPipoca(Ingresso ingresso) {
>         super(ingresso);
>     }
>
>     @Override
>     public String getDescricao() {
>         return ingresso.getDescricao() + ", Combo Pipoca";
>     }
>
>     @Override
>     public double getPreco() {
>         return ingresso.getPreco() + 22.0;
>     }
> }
> ```

---

## 7. Chain of Responsibility — validação em etapas de cadastro

*(Seminário de Chain of Responsibility — [[APOO/Aula13/RESUMO PARA A PROVA 2|Resumo da Prova 2]])*

Antes de concluir um cadastro de usuário (`UsuarioCadastro` com `email`, `senha` e `idade`), o sistema precisa passar por três validações em sequência:

1. **ValidadorEmail:** verifica se o e-mail contém `"@"`. Se falhar, imprime `"Erro: e-mail inválido"` e interrompe.
2. **ValidadorSenha:** verifica se a senha tem pelo menos 6 caracteres. Se falhar, imprime `"Erro: senha curta"` e interrompe.
3. **ValidadorIdade:** verifica se a idade é maior ou igual a 18. Se falhar, imprime `"Erro: menor de idade"` e interrompe.

Se passar por todas as etapas da cadeia, o sistema imprime `"Cadastro válido!"`.

**Pede-se:**

1. Implemente em Java usando **Chain of Responsibility** (de modo que novas validações possam ser encadeadas sem alterar os validadores existentes).
2. No `main`, teste um cadastro com senha curta e um cadastro válido.

```mermaid
classDiagram
    class UsuarioCadastro {
        +email: String
        +senha: String
        +idade: int
    }
    class ValidadorEmail
    class ValidadorSenha
    class ValidadorIdade
    UsuarioCadastro ..> ValidadorEmail : 1º
    ValidadorEmail ..> ValidadorSenha : 2º
    ValidadorSenha ..> ValidadorIdade : 3º
```

> [!tip]- Gabarito e solução em Java
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         ValidadorCadastro cadeia = new ValidadorEmail();
>         ValidadorCadastro senha = new ValidadorSenha();
>         ValidadorCadastro idade = new ValidadorIdade();
>
>         cadeia.definirProximo(senha);
>         senha.definirProximo(idade);
>
>         cadeia.validar(new UsuarioCadastro("ana@email.com", "123", 20));
>         cadeia.validar(new UsuarioCadastro("ana@email.com", "segredo", 20));
>     }
> }
>
> class UsuarioCadastro {
>     private final String email;
>     private final String senha;
>     private final int idade;
>
>     public UsuarioCadastro(String email, String senha, int idade) {
>         this.email = email;
>         this.senha = senha;
>         this.idade = idade;
>     }
>
>     public String getEmail() { return email; }
>     public String getSenha() { return senha; }
>     public int getIdade() { return idade; }
> }
>
> abstract class ValidadorCadastro {
>     protected ValidadorCadastro proximo;
>
>     public void definirProximo(ValidadorCadastro proximo) {
>         this.proximo = proximo;
>     }
>
>     protected void chamarProximo(UsuarioCadastro usuario) {
>         if (proximo != null) {
>             proximo.validar(usuario);
>         } else {
>             System.out.println("Cadastro válido!");
>         }
>     }
>
>     public abstract void validar(UsuarioCadastro usuario);
> }
>
> class ValidadorEmail extends ValidadorCadastro {
>     @Override
>     public void validar(UsuarioCadastro usuario) {
>         if (usuario.getEmail() == null || !usuario.getEmail().contains("@")) {
>             System.out.println("Erro: e-mail inválido");
>             return;
>         }
>         chamarProximo(usuario);
>     }
> }
>
> class ValidadorSenha extends ValidadorCadastro {
>     @Override
>     public void validar(UsuarioCadastro usuario) {
>         if (usuario.getSenha() == null || usuario.getSenha().length() < 6) {
>             System.out.println("Erro: senha curta");
>             return;
>         }
>         chamarProximo(usuario);
>     }
> }
>
> class ValidadorIdade extends ValidadorCadastro {
>     @Override
>     public void validar(UsuarioCadastro usuario) {
>         if (usuario.getIdade() < 18) {
>             System.out.println("Erro: menor de idade");
>             return;
>         }
>         chamarProximo(usuario);
>     }
> }
> ```

---

## 8. Refatoração e Code Smells

*(Estilo dos exercícios de locação de ferramentas e bot de Truco da [[APOO/Aula12/Refatoração, dívida técnica e code smells|Aula 12]])*

Analise o método abaixo:

```java
public double calcularFrete(Pedido pedido, String tipoEntrega) {
    if (pedido != null) {
        if (pedido.estaPago()) {
            if (tipoEntrega.equals("NORMAL")) {
                return pedido.peso() * 2.0 + 10.0;
            } else if (tipoEntrega.equals("EXPRESSA")) {
                return pedido.peso() * 4.5 + 25.0;
            } else if (tipoEntrega.equals("RETIRADA")) {
                return 0.0;
            } else {
                throw new IllegalArgumentException("Tipo inválido");
            }
        } else {
            throw new IllegalStateException("Pedido não pago");
        }
    } else {
        throw new IllegalArgumentException("Pedido nulo");
    }
}
```

**Pede-se:**

1. Cite **dois code smells** presentes no trecho.
2. Reescreva o método aplicando **cláusulas de guarda** (*Replace Nested Conditional with Guard Clauses*) e indique qual padrão/técnica resolveria a cadeia de `if/else` de `tipoEntrega` caso novos tipos surjam com frequência.
3. Por que, segundo a Aula 12, ao evoluir esse código para suportar um novo tipo de entrega (ex.: `"DRONE"`), você deve **primeiro refatorar** (com testes passando) e **só depois** adicionar a nova funcionalidade em outro commit?

```mermaid
classDiagram
    class Pedido {
        +peso() double
        +estaPago() boolean
    }
    class CalculadoraFrete {
        +calcularFrete(pedido: Pedido, tipoEntrega: String) double
    }
    CalculadoraFrete ..> Pedido
```

> [!tip]- Gabarito
>
> 1. **Code smells:**
>    - **Aninhamento excessivo / condicionais complexas** (`if` dentro de `if` dificultando a leitura).
>    - **Switch Statements** (cadeia de `if/else if` baseada em string de tipo `tipoEntrega`, que exige editar o método sempre que surge um tipo novo).
>
> 2. **Com cláusulas de guarda:**
>
> ```java
> public double calcularFrete(Pedido pedido, String tipoEntrega) {
>     if (pedido == null) throw new IllegalArgumentException("Pedido nulo");
>     if (!pedido.estaPago()) throw new IllegalStateException("Pedido não pago");
>
>     if (tipoEntrega.equals("NORMAL")) return pedido.peso() * 2.0 + 10.0;
>     if (tipoEntrega.equals("EXPRESSA")) return pedido.peso() * 4.5 + 25.0;
>     if (tipoEntrega.equals("RETIRADA")) return 0.0;
>     throw new IllegalArgumentException("Tipo inválido");
> }
> ```
>
> Para eliminar o `if/else` de `tipoEntrega` caso surjam novos tipos, aplica-se **polimorfismo** (por exemplo, padrão **Strategy** com uma interface `CalculoFrete` ou **Factory Method** se a criação do objeto de entrega variar por subclasse).
>
> 3. **Separação entre refatoração e nova funcionalidade:** refatorar altera a **estrutura interna** preservando o **comportamento externo** (os testes de regressão garantem que nada quebrou). Adicionar `"DRONE"` altera o comportamento externo. Separar os passos e os commits evita misturar erro de reestruturação com erro da funcionalidade nova.

---

## 9. Questões discursivas rápidas (estilo prova)

1. **Simple Factory × Factory Method:** Por que um método `criarCanal(String tipo)` com `switch` **não** é considerado o padrão *Factory Method* do GoF?
2. **State × Strategy:** Os dois padrões têm estrutura de classes muito parecida (composição + delegação para uma interface). Qual é a principal diferença de intenção entre eles?
3. **Observer:** Como o *Observer* reduz o acoplamento entre quem gera um evento (ex.: `Estoque`) e quem reage a ele (ex.: `EmailAlerta`, `PainelAdmin`)?

> [!tip]- Gabarito
>
> 1. Porque na **Simple Factory** a decisão está centralizada em um método com `if`/`switch` (o que tende a violar o **OCP** quando novos tipos entram). No **Factory Method**, a escolha é feita por **polimorfismo**: subclasses criadoras sobrescrevem o método de criação, mantendo a classe base fechada para modificação.
> 2. No **Strategy**, o foco é trocar o **algoritmo** (geralmente escolhido pelo cliente) sem que uma estratégia conheça ou troque para a outra. No **State**, o foco é o **comportamento dependente do estado atual** e o ciclo de vida: os próprios estados ou o contexto realizam transições de um estado para outro conforme eventos ocorrem.
> 3. O sujeito (`Subject`) não conhece as classes concretas dos observadores; ele mantém uma lista de objetos que implementam a interface `Observer` e apenas chama `atualizar(...)` quando há mudança, permitindo adicionar ou remover assinantes em tempo de execução sem alterar o `Subject`.
