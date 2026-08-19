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