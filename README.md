# Curso de SOLID da Alura

Anotações sobre o curso de SOLID em PHP da Alura.

SOLID é um conjunto de cinco princípios de design orientado a objetos que tornam o código mais fácil de manter, estender e testar. O acrônimo representa: **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation e **D**ependency Inversion.

## Conceitos

### Coesão

Coesão é um princípio onde as classes devem ter uma única responsabilidade, tudo dentro dela deve servir ao mesmo propósito. Por exemplo, uma classe `Pessoa` deve representar apenas os dados e comportamentos de uma pessoa e não misturar responsabilidades como persistência no banco de dados ou geração de relatórios.

**Exemplo incorreto:**
```php
<?php

class Pessoa {
  public string $name = '';

  public ?int $idade = null;

  public ?string $telefone = null;

  /**
   * Esse método torna a classe não coesa, pois persistência não é responsabilidade de Pessoa
   */
  public function salvar(): void {
    // Salvando seus dados no banco com PDO
  }
}

```

### Encapsulamento

O encapsulamento é um dos pilares da Orientação a Objeto. A finalidade do encapsulamento, como o próprio nome diz, é encapsular (envolver) uma ação em um único lugar. Por exemplo, se temos um método responsável por retornar uma nota, não é responsabilidade da classe que está usando esse método saber quais valores, qual a regra ou como é feito o método encapsulado deve apenas retornar o resultado. Um bom exemplo disso é o botão de play: tanto em controles, vídeos e rádios eles têm a mesma função (iniciar uma música/vídeo), os programadores encapsularam toda a lógica de dar play em um único botão, e nós apenas sabemos que ele dá play, nada mais.

**Exemplo incorreto:**
```php
<?php

class ContaBancaria {
  public float $saldo = 0;
}

$conta = new ContaBancaria();
$conta->saldo = -500; // Estado inválido, qualquer um pode alterar o saldo diretamente
```

**Exemplo correto:**
```php
<?php

class ContaBancaria {
  private float $saldo;

  public function __construct(float $saldoInicial) {
    $this->saldo = $saldoInicial;
  }

  public function depositar(float $valor): void {
    if ($valor <= 0) {
      throw new InvalidArgumentException('O valor do depósito deve ser positivo.');
    }
    $this->saldo += $valor;
  }

  public function sacar(float $valor): void {
    if ($valor > $this->saldo) {
      throw new RuntimeException('Saldo insuficiente.');
    }
    $this->saldo -= $valor;
  }

  public function getSaldo(): float {
    return $this->saldo;
  }
}
```

### Acoplamento

Acoplamento é o grau de dependência entre classes. Quando uma classe conhece detalhes internos de outra ou a instancia diretamente, dizemos que há **alto acoplamento** — qualquer mudança em uma pode quebrar a outra. O objetivo é ter **baixo acoplamento**, onde as classes se comunicam por meio de abstrações (interfaces), sem depender de implementações concretas.

**Exemplo incorreto (alto acoplamento):**
```php
<?php

class MySQLConnection {
  public function query(string $sql): array {
    // executa query no MySQL
  }
}

class UsuarioRepository {
  private MySQLConnection $conexao;

  public function __construct() {
    $this->conexao = new MySQLConnection(); // acoplado à implementação concreta
  }

  public function buscarTodos(): array {
    return $this->conexao->query('SELECT * FROM usuarios');
  }
}
```

**Exemplo correto (baixo acoplamento):**
```php
<?php

interface DatabaseConnection {
  public function query(string $sql): array;
}

class MySQLConnection implements DatabaseConnection {
  public function query(string $sql): array {
    // executa query no MySQL
  }
}

class UsuarioRepository {
  public function __construct(
    private DatabaseConnection $conexao // depende da abstração, não da implementação
  ) {}

  public function buscarTodos(): array {
    return $this->conexao->query('SELECT * FROM usuarios');
  }
}
```

## Princípios SOLID

### S — Single Responsibility Principle (SRP)

Uma classe deve ter apenas um motivo para mudar, ou seja, uma única responsabilidade. Se uma classe precisa ser alterada por dois motivos diferentes (ex: mudança de regra de negócio e mudança de banco de dados), ela tem mais de uma responsabilidade e fere o SRP.

**Exemplo incorreto:**
```php
<?php

class Pedido {
  private array $itens;

  public function calcularTotal(): float {
    return array_sum(array_column($this->itens, 'preco'));
  }

  public function enviarEmailConfirmacao(): void {
    // envia e-mail — responsabilidade de comunicação
  }

  public function salvar(): void {
    // persiste no banco — responsabilidade de persistência
  }
}
```

**Exemplo correto:**
```php
<?php

class Pedido {
  public function __construct(
    private array $itens
  ) {}

  public function calcularTotal(): float {
    return array_sum(array_column($this->itens, 'preco'));
  }
}

class EmailService {
  public function enviarConfirmacao(Pedido $pedido): void {
    // envia e-mail de confirmação do pedido
  }
}

class PedidoRepository {
  public function __construct(
    private DatabaseConnection $conexao
  ) {}

  public function salvar(Pedido $pedido): void {
    // persiste o pedido no banco
  }
}
```

Agora cada classe tem apenas um motivo para mudar:
- `Pedido` muda se a regra de cálculo mudar.
- `EmailService` muda se a forma de enviar e-mail mudar.
- `PedidoRepository` muda se a forma de persistir mudar.

### O — Open/Closed Principle (OCP)

Uma classe deve estar **aberta para extensão**, mas **fechada para modificação**. Ou seja, ao adicionar um novo comportamento, você cria código novo em vez de alterar o código que já funciona — evitando introduzir bugs em partes já testadas e estáveis do sistema. Isso é alcançado com abstrações (interfaces/classes abstratas) e polimorfismo.

**Exemplo incorreto:**
```php
<?php

class CalculadoraDesconto {
  public function calcular(string $tipoCliente, float $valor): float {
    if ($tipoCliente === 'vip') {
      return $valor * 0.80; // 20% de desconto
    } elseif ($tipoCliente === 'fidelidade') {
      return $valor * 0.90; // 10% de desconto
    }

    return $valor; // sem desconto
    // Para adicionar um novo tipo, é preciso modificar esta classe
  }
}
```

**Exemplo correto:**
```php
<?php

interface Desconto {
  public function aplicar(float $valor): float;
}

class DescontoVip implements Desconto {
  public function aplicar(float $valor): float {
    return $valor * 0.80; // 20% de desconto
  }
}

class DescontoFidelidade implements Desconto {
  public function aplicar(float $valor): float {
    return $valor * 0.90; // 10% de desconto
  }
}

class SemDesconto implements Desconto {
  public function aplicar(float $valor): float {
    return $valor;
  }
}

class CalculadoraDesconto {
  public function __construct(
    private Desconto $desconto
  ) {}

  public function calcular(float $valor): float {
    return $this->desconto->aplicar($valor);
  }
}
```

Agora para adicionar um novo tipo de desconto (ex: `DescontoEstudante`), basta criar uma nova classe que implementa `Desconto` — sem modificar `CalculadoraDesconto` ou qualquer outro código existente.

### L — Liskov Substitution Principle (LSP)

Se uma classe `S` é subtipo de `T`, então objetos do tipo `T` devem poder ser substituídos por objetos do tipo `S` sem quebrar o comportamento esperado do programa. Em outras palavras: **uma subclasse deve honrar o contrato da classe pai** — não apenas a assinatura dos métodos, mas também o comportamento e as pré/pós-condições.

O exemplo clássico é o par **Quadrado/Retângulo**. Matematicamente todo quadrado é um retângulo, então parece natural fazer `Quadrado extends Retangulo`. Mas isso viola o LSP:

**Exemplo incorreto:**
```php
<?php

class Retangulo {
  protected float $largura;
  protected float $altura;

  public function setLargura(float $largura): void {
    $this->largura = $largura;
  }

  public function setAltura(float $altura): void {
    $this->altura = $altura;
  }

  public function calcularArea(): float {
    return $this->largura * $this->altura;
  }
}

class Quadrado extends Retangulo {
  // Quadrado sobrescreve os setters para manter todos os lados iguais
  public function setLargura(float $largura): void {
    $this->largura = $largura;
    $this->altura = $largura;
  }

  public function setAltura(float $altura): void {
    $this->altura = $altura;
    $this->largura = $altura;
  }
}

// Código que espera um Retangulo...
function imprimirArea(Retangulo $forma): void {
  $forma->setLargura(5);
  $forma->setAltura(3);
  echo $forma->calcularArea(); // Espera 15, mas com Quadrado imprime 9
}

imprimirArea(new Retangulo()); // 15 
imprimirArea(new Quadrado());  // 9 — comportamento inesperado
```

O problema: `Quadrado` altera o comportamento dos setters da classe pai — ao definir a altura, também muda a largura. Quem usa um `Retangulo` não espera esse efeito colateral, então `Quadrado` **não pode substituir** `Retangulo` com segurança.

**Exemplo correto:**
```php
<?php

interface Forma {
  public function calcularArea(): float;
}

class Retangulo implements Forma {
  public function __construct(
    private float $largura,
    private float $altura
  ) {}

  public function calcularArea(): float {
    return $this->largura * $this->altura;
  }
}

class Quadrado implements Forma {
  public function __construct(
    private float $lado
  ) {}

  public function calcularArea(): float {
    return $this->lado * $this->lado;
  }
}

function imprimirArea(Forma $forma): void {
  echo $forma->calcularArea();
}

imprimirArea(new Retangulo(5, 3)); // 15
imprimirArea(new Quadrado(4));     // 16
```

Agora `Retangulo` e `Quadrado` são tipos independentes que respeitam o mesmo contrato (`Forma`). Qualquer `Forma` pode ser passada para `imprimirArea` sem surpresas, o LSP é respeitado.

### I — Interface Segregation Principle (ISP)

Nenhuma classe deve ser forçada a implementar métodos que ela não usa. Em vez de uma interface grande e genérica, prefira várias interfaces menores e específicas para cada necessidade.

O exemplo clássico é a **impressora multifuncional**: uma interface única com `imprimir`, `escanear` e `enviarFax` faz sentido para o equipamento completo, mas uma impressora simples não escaneia nem envia fax — e não deveria ser obrigada a implementar esses métodos.

**Exemplo incorreto:**
```php
<?php

interface Impressora {
  public function imprimir(string $documento): void;
  public function escanear(string $documento): string;
  public function enviarFax(string $documento, string $numero): void;
}

// Impressora simples é forçada a implementar métodos que não fazem sentido para ela
class ImpressoraSimples implements Impressora {
  public function imprimir(string $documento): void {
    // imprime normalmente
  }

  public function escanear(string $documento): string {
    throw new RuntimeException('Esta impressora não escaneia.'); // implementação forçada e inútil
  }

  public function enviarFax(string $documento, string $numero): void {
    throw new RuntimeException('Esta impressora não envia fax.'); // idem
  }
}
```

**Exemplo correto:**
```php
<?php

interface Imprimivel {
  public function imprimir(string $documento): void;
}

interface Escaneavel {
  public function escanear(string $documento): string;
}

interface Faxavel {
  public function enviarFax(string $documento, string $numero): void;
}

// Impressora simples implementa apenas o que sabe fazer
class ImpressoraSimples implements Imprimivel {
  public function imprimir(string $documento): void {
    // imprime normalmente
  }
}

// Impressora multifuncional implementa tudo que é capaz de fazer
class ImpressoraMultifuncional implements Imprimivel, Escaneavel, Faxavel {
  public function imprimir(string $documento): void {
    // imprime
  }

  public function escanear(string $documento): string {
    // escaneia e retorna o conteúdo
  }

  public function enviarFax(string $documento, string $numero): void {
    // envia fax
  }
}
```

Cada classe implementa exatamente o que precisa. Quem depende de `Imprimivel` não sabe nem precisa saber se o objeto também escaneia ou não — e nunca vai se deparar com um método que lança exceção por não ser suportado.

### D — Dependency Inversion Principle (DIP)

Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de **abstrações**. E abstrações não devem depender de detalhes — os detalhes é que devem depender das abstrações.

A analogia clássica é a **tomada elétrica**: em vez de soldar o fio do seu aparelho diretamente na fiação da parede (acoplamento concreto), você usa uma tomada — um contrato padronizado. Qualquer aparelho com o plugue certo funciona em qualquer tomada compatível, sem precisar conhecer os detalhes da instalação elétrica.

**Exemplo incorreto:**
```php
<?php

// Módulo de baixo nível
class MySQLNotificacaoRepository {
  public function salvar(string $mensagem): void {
    // persiste notificação no MySQL
  }
}

// Módulo de alto nível dependendo diretamente da implementação concreta (fio soldado na parede)
class NotificacaoService {
  private MySQLNotificacaoRepository $repository;

  public function __construct() {
    $this->repository = new MySQLNotificacaoRepository();
  }

  public function notificar(string $mensagem): void {
    $this->repository->salvar($mensagem);
  }
}
```

O problema: se quisermos trocar MySQL por outro banco, ou usar um repositório em memória nos testes, precisamos abrir e modificar `NotificacaoService`.

**Exemplo correto:**
```php
<?php

// Abstração (a "tomada")
interface NotificacaoRepository {
  public function salvar(string $mensagem): void;
}

// Implementações concretas (os "aparelhos com plugue")
class MySQLNotificacaoRepository implements NotificacaoRepository {
  public function salvar(string $mensagem): void {
    // persiste notificação no MySQL
  }
}

class RedisNotificacaoRepository implements NotificacaoRepository {
  public function salvar(string $mensagem): void {
    // persiste notificação no Redis
  }
}

// Módulo de alto nível depende da abstração, não da implementação
class NotificacaoService {
  public function __construct(
    private NotificacaoRepository $repository // "encaixa o plugue na tomada"
  ) {}

  public function notificar(string $mensagem): void {
    $this->repository->salvar($mensagem);
  }
}

// A dependência concreta é decidida fora da classe (no ponto de composição)
$service = new NotificacaoService(new MySQLNotificacaoRepository());
$service = new NotificacaoService(new RedisNotificacaoRepository()); // troca sem tocar no Service
```

Agora `NotificacaoService` não sabe nem se importa qual banco está por trás. Basta que a implementação honre o contrato `NotificacaoRepository`. Isso torna o código:
- **Testável**: nos testes, injeta-se um repositório em memória sem tocar no banco.
- **Flexível**: trocar a implementação é só passar outro objeto na construção.
- **Estável**: o módulo de alto nível nunca muda por causa de detalhes de infraestrutura.

## Ferramentas

### PHP Depend

Analisa o código e gera métricas de acoplamento, coesão e instabilidade.

```bash
composer require --dev pdepend/pdepend
./vendor/bin/pdepend --summary-xml=summary.xml src/
```

Principais métricas geradas:

| Métrica | Descrição |
|---|---|
| **Ce** (Efferent Coupling) | Quantas classes externas esta classe depende |
| **Ca** (Afferent Coupling) | Quantas classes dependem desta |
| **Instabilidade** | `Ce / (Ce + Ca)` — próximo de 1 indica classe instável |

### Deptrac

Impõe regras de dependência entre camadas da aplicação. Útil para garantir que, por exemplo, Controllers não dependam diretamente de Repositories.

```bash
composer require --dev qossmic/deptrac
./vendor/bin/deptrac analyse
```

### PHPMetrics

Gera um relatório HTML visual com gráficos de acoplamento, coesão e complexidade ciclomática.

```bash
composer require --dev phpmetrics/phpmetrics
./vendor/bin/phpmetrics --report-html=report/ src/
```