# Diagramas de Sequência e de Classes de Projeto — Assinar Plano de Refeições

**Projeto:** Minha Refeição — Serviço de Assinatura de Marmitas
**Cenário de Uso:** Assinar Plano de Refeições
**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

Os diagramas abaixo correspondem ao Fluxo Principal e aos Fluxos Alternativos (FA1, FA2, FA3) do cenário de uso e às telas do protótipo (Telas 1 a 11).

**Distribuição de responsabilidades (Fronteira → Controle → Entidade):**

- **Fronteira:** `ViewAssinatura` (interface do Assinante, Telas 1 a 11), `GatewayOperadora` (comunicação com a Operadora de Cartão) e `ServicoSMS` (comunicação com o envio de SMS).
- **Controle:** `AssinaturaController`, um por caso de uso. Recebe os estímulos da tela e delega o trabalho às entidades.
- **Entidade:** `Assinante`, `Assinatura`, `PlanoAssinatura`, `Pedido`, `ItemPedido`, `Prato`, `EnderecoEntrega`, `Pagamento`, `CartaoCredito`, `PreferenciaAlimentar` e as coleções `CatalogoAssinantes`, `CatalogoPlanos` e `Cardapio`.

O Assinante só interage com a `ViewAssinatura`; a tela só se comunica com o `AssinaturaController`; o controlador nunca altera dados diretamente, apenas delega para a entidade que possui a informação.

---

## 1. Estímulos do Ator (eventos de sistema)

Cada ação do Assinante chega primeiro à fronteira `ViewAssinatura`, que a repassa ao `AssinaturaController`.

| # | Passos do cenário | Tela do protótipo | Estímulo do Ator | Mensagem da Fronteira ao Controlador | Resposta do sistema |
|---|---|---|---|---|---|
| 1 | 1-2 | Tela 1 | Informa o celular | `informarCelular(celular: String): void` | Envia código por SMS |
| 2 | 3-4 | Tela 2 | Informa o código recebido | `informarCodigo(codigo: String): boolean` | Valida o código e lista os planos |
| 3 | 5-6 | Tela 3 | Seleciona o plano | `selecionarPlano(idPlano: int): void` | Cria a assinatura com o plano escolhido |
| 4 | 7-9 | Tela 4 | Informa as preferências alimentares | `informarPreferencias(preferencias: String[]): void` | Armazena preferências e lista pratos principais filtrados |
| 5 | 10-12 | Tela 5 | Seleciona os pratos principais | `selecionarPratos(idsPratos: int[]): void` | Adiciona ao pedido e lista acompanhamentos e sobremesas |
| 6 | 13-18 | Tela 6 | Seleciona acompanhamentos e sobremesas | `selecionarAcompanhamentos(ids: int[]): void` e `selecionarSobremesas(ids: int[]): void` | Adiciona ao pedido |
| 7 | 19 | Tela 7 | Consulta o resumo do pedido | `consultarResumoPedido(): ItemPedido[]` | Apresenta a composição do pedido |
| 8 | 20-22 | Tela 8 | Informa o endereço de entrega | `informarEndereco(rua, numero, complemento, cidade, cep): void` | Armazena endereço, muda status para Aguardando Pagamento e apresenta o valor total |
| 9 | 23-32 | Telas 9-11 | Informa os dados do cartão | `informarDadosPagamento(numero, validade, nomeImpresso, cvv): boolean` | Autoriza pagamento, ativa assinatura, gera protocolo e confirma |
| — | FA3 | Tela 9 | Desiste da assinatura | `cancelarAssinatura(): void` | Encerra o processo sem ativar o plano |

---

## 2. Diagramas de Sequência

> Notação: setas cheias (`->>`) são mensagens síncronas; setas tracejadas (`-->>`) são retornos; setas tracejadas com `«create»` representam a criação de um objeto durante a interação. A numeração automática corresponde à expressão de sequência das mensagens.

### 2.1 Fluxo Principal — Parte 1: Validação do assinante (passos 1-4)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant CA as :CatalogoAssinantes
        participant AN as :Assinante
        participant CP as :CatalogoPlanos
    end
    box Fronteira externa
        participant SMS as :ServicoSMS
    end

    A->>V: informarCelular(celular: String)
    V->>C: informarCelular(celular: String): void
    C->>CA: buscarOuCriar(celular: String): Assinante
    opt [celular ainda não cadastrado]
        CA-->>AN: «create» Assinante(celular)
    end
    CA-->>C: assinante
    C->>SMS: enviarCodigo(celular: String): void
    C-->>V: código enviado
    V-->>A: exibe Tela 2 (digitar código)

    A->>V: informarCodigo(codigo: String)
    V->>C: informarCodigo(codigo: String): boolean
    C->>SMS: validarCodigo(celular: String, codigo: String): boolean
    SMS-->>C: true
    C->>CP: listarDisponiveis(): PlanoAssinatura[]
    CP-->>C: planos
    C-->>V: true, planos
    V-->>A: exibe Tela 3 (planos: quantidade, periodicidade, valor)
```

### 2.2 Fluxo Principal — Parte 2: Plano e preferências (passos 5-9)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant CP as :CatalogoPlanos
        participant AN as :Assinante
        participant PF as :PreferenciaAlimentar
        participant AS as :Assinatura
        participant P as :Pedido
        participant CD as :Cardapio
    end

    A->>V: selecionarPlano(idPlano: int)
    V->>C: selecionarPlano(idPlano: int): void
    C->>CP: buscarPorId(idPlano: int): PlanoAssinatura
    CP-->>C: plano
    C->>AN: contratar(plano: PlanoAssinatura): Assinatura
    AN-->>AS: «create» Assinatura(plano)
    AS-->>P: «create» Pedido()
    AN-->>C: assinatura
    C-->>V: plano registrado
    V-->>A: exibe Tela 4 (preferências alimentares)

    A->>V: informarPreferencias(preferencias: String[])
    V->>C: informarPreferencias(preferencias: String[]): void
    C->>AN: definirPreferencias(preferencias: String[]): void
    loop para cada preferência informada
        AN-->>PF: «create» PreferenciaAlimentar(tipo)
    end
    C->>AN: getPreferencias(): PreferenciaAlimentar[]
    AN-->>C: preferencias
    C->>CD: listarPratos(categoria: PRINCIPAL, preferencias): Prato[]
    CD-->>C: pratosPrincipais
    C-->>V: pratosPrincipais
    V-->>A: exibe Tela 5 (pratos principais)
```

### 2.3 Fluxo Principal — Parte 3: Montagem do pedido (passos 10-19)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant CD as :Cardapio
        participant AN as :Assinante
        participant AS as :Assinatura
        participant P as :Pedido
        participant IP as :ItemPedido
    end

    A->>V: selecionarPratos(idsPratos: int[])
    V->>C: selecionarPratos(idsPratos: int[]): void
    C->>CD: buscarPratos(ids: int[]): Prato[]
    CD-->>C: pratos
    C->>AS: adicionarRefeicoes(pratos: Prato[]): void
    loop para cada prato selecionado
        AS->>P: adicionarItem(prato: Prato): void
        alt [prato ainda não está no pedido]
            P-->>IP: «create» ItemPedido(prato, 1)
        else [prato já está no pedido]
            P->>IP: incrementarQuantidade(): void
        end
    end
    C->>AN: getPreferencias(): PreferenciaAlimentar[]
    AN-->>C: preferencias
    C->>CD: listarPratos(categoria: ACOMPANHAMENTO, preferencias): Prato[]
    CD-->>C: acompanhamentos
    C->>CD: listarPratos(categoria: SOBREMESA, preferencias): Prato[]
    CD-->>C: sobremesas
    C-->>V: acompanhamentos, sobremesas
    V-->>A: exibe Tela 6 (acompanhamentos e sobremesas)

    A->>V: selecionarAcompanhamentos(ids: int[])
    V->>C: selecionarAcompanhamentos(ids: int[]): void
    C->>CD: buscarPratos(ids: int[]): Prato[]
    CD-->>C: acompanhamentos
    C->>AS: adicionarRefeicoes(pratos: Prato[]): void
    Note over AS,IP: mesma sequência de adicionarItem mostrada acima

    A->>V: selecionarSobremesas(ids: int[])
    V->>C: selecionarSobremesas(ids: int[]): void
    C->>CD: buscarPratos(ids: int[]): Prato[]
    CD-->>C: sobremesas
    C->>AS: adicionarRefeicoes(pratos: Prato[]): void
    Note over AS,IP: mesma sequência de adicionarItem mostrada acima

    A->>V: consultarResumoPedido()
    V->>C: consultarResumoPedido(): ItemPedido[]
    C->>AS: getComposicaoPedido(): ItemPedido[]
    AS->>P: getComposicao(): ItemPedido[]
    P-->>AS: itens
    AS-->>C: itens
    C-->>V: itens
    V-->>A: exibe Tela 7 (composição completa do pedido)
```

### 2.4 Fluxo Principal — Parte 4: Endereço, pagamento e confirmação (passos 20-32)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant EE as :EnderecoEntrega
        participant CC as :CartaoCredito
        participant AS as :Assinatura
        participant PL as :PlanoAssinatura
        participant PG as :Pagamento
        participant P as :Pedido
    end
    participant GP as :GeradorProtocolo
    box Fronteira externa
        participant GW as :GatewayOperadora
    end
    actor OP as Operadora de Cartão

    A->>V: informarEndereco(rua, numero, complemento, cidade, cep)
    V->>C: informarEndereco(rua: String, numero: String, complemento: String, cidade: String, cep: String): void
    C-->>EE: «create» EnderecoEntrega(rua, numero, complemento, cidade, cep)
    C->>AS: definirEndereco(endereco: EnderecoEntrega): void
    AS->>AS: alterarStatus(AGUARDANDO_PAGAMENTO)
    C->>AS: calcularValorTotal(): double
    AS->>PL: getValor(): double
    PL-->>AS: valor
    AS-->>C: valorTotal
    C-->>V: valorTotal
    V-->>A: exibe Tela 9 (valor total e dados do cartão)

    A->>V: informarDadosPagamento(numero, validade, nomeImpresso, cvv)
    V->>C: informarDadosPagamento(numero: String, validade: String, nomeImpresso: String, cvv: String): boolean
    C-->>CC: «create» CartaoCredito(numero, validade, nomeImpresso)
    C->>AS: pagar(cartao: CartaoCredito, cvv: String): boolean
    AS-->>PG: «create» Pagamento(valorTotal, cartao)
    AS->>PG: autorizar(cvv: String): boolean
    PG->>GW: autorizar(cartao: CartaoCredito, cvv: String, valor: double): boolean
    GW->>OP: solicitarAutorizacao(dadosCartao, valor)
    OP-->>GW: aprovado
    GW-->>PG: true
    PG->>PG: registrar(): void
    PG-->>AS: true
    AS->>AS: ativar(): void
    Note over AS: ativar() altera o status para ATIVA
    AS->>P: aprovar(): void
    Note over P: status do pedido passa para APROVADO
    AS-->>C: true
    C->>GP: gerar(): String
    GP-->>C: numeroProtocolo
    C->>AS: definirProtocolo(numero: String): void
    C->>AS: getResumoConfirmacao(): ResumoAssinatura
    AS-->>C: resumo (plano, refeições, periodicidade, endereço, previsão, protocolo)
    C-->>V: true, resumo
    V-->>A: exibe confirmação (Telas 10 e 11)
```

### 2.5 FA1 — Código de confirmação inválido (passos 3 e 4)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Fronteira externa
        participant SMS as :ServicoSMS
    end

    A->>V: informarCodigo(codigo: String)
    V->>C: informarCodigo(codigo: String): boolean
    C->>SMS: validarCodigo(celular: String, codigo: String): boolean
    SMS-->>C: false
    C->>C: registrarTentativaInvalida(): void

    loop [código inválido e tentativas menor que 3]
        C-->>V: false
        V-->>A: informa que o código não é válido
        A->>V: informarCodigo(codigo: String)
        V->>C: informarCodigo(codigo: String): boolean
        C->>SMS: validarCodigo(celular: String, codigo: String): boolean
        SMS-->>C: valido
        opt [código inválido]
            C->>C: registrarTentativaInvalida(): void
        end
    end

    alt [código válido]
        C-->>V: true
        V-->>A: segue para o passo 5 (Tela 3)
    else [três tentativas inválidas]
        C->>SMS: invalidarCodigo(celular: String): void
        C-->>V: false
        V-->>A: encerra a validação e solicita novo código
    end
```

### 2.6 FA2 — Quantidade de refeições incompatível com o plano (passos 10 a 18)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant CD as :Cardapio
        participant AS as :Assinatura
        participant PL as :PlanoAssinatura
        participant P as :Pedido
    end

    A->>V: selecionarPratos(idsPratos: int[])
    V->>C: selecionarPratos(idsPratos: int[]): void
    C->>CD: buscarPratos(ids: int[]): Prato[]
    CD-->>C: pratos
    C->>AS: adicionarRefeicoes(pratos: Prato[]): void
    AS->>PL: getQuantidadeRefeicoes(): int
    PL-->>AS: limite
    AS->>P: getQuantidadeTotal(): int
    P-->>AS: quantidadeAtual

    alt [quantidadeAtual + pratos selecionados maior que limite]
        AS-->>C: QuantidadeExcedidaException(limite)
        C-->>V: limite do plano
        V-->>A: informa o limite de refeições e solicita ajuste da seleção
        Note over A,V: o Assinante ajusta a seleção e o fluxo recomeça em selecionarPratos (passo 10)
    else [dentro do limite]
        loop para cada prato selecionado
            AS->>P: adicionarItem(prato: Prato): void
        end
        Note over C,P: segue o fluxo principal
    end
```

### 2.7 FA3 — Pagamento não autorizado (passos 26 e 27)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant V as :ViewAssinatura
    end
    box Controle
        participant C as :AssinaturaController
    end
    box Entidade
        participant CC as :CartaoCredito
        participant AS as :Assinatura
        participant PG as :Pagamento
    end
    box Fronteira externa
        participant GW as :GatewayOperadora
    end
    actor OP as Operadora de Cartão

    A->>V: informarDadosPagamento(numero, validade, nomeImpresso, cvv)
    V->>C: informarDadosPagamento(numero: String, validade: String, nomeImpresso: String, cvv: String): boolean
    C-->>CC: «create» CartaoCredito(numero, validade, nomeImpresso)
    C->>AS: pagar(cartao: CartaoCredito, cvv: String): boolean
    AS-->>PG: «create» Pagamento(valorTotal, cartao)
    AS->>PG: autorizar(cvv: String): boolean
    PG->>GW: autorizar(cartao: CartaoCredito, cvv: String, valor: double): boolean
    GW->>OP: solicitarAutorizacao(dadosCartao, valor)
    OP-->>GW: recusado
    GW-->>PG: false
    PG-->>AS: false
    Note over AS: status permanece AGUARDANDO_PAGAMENTO
    AS-->>C: false
    C-->>V: false
    V-->>A: informa que o pagamento não foi aprovado

    loop [pagamento recusado e Assinante tenta novamente ou informa outro cartão]
        A->>V: informarDadosPagamento(numero, validade, nomeImpresso, cvv)
        V->>C: informarDadosPagamento(numero: String, validade: String, nomeImpresso: String, cvv: String): boolean
        C->>AS: pagar(cartao: CartaoCredito, cvv: String): boolean
        Note over AS,OP: repete a autorização acima, com um novo Pagamento
        AS-->>C: aprovado
    end

    alt [pagamento aprovado]
        Note over C,AS: retorna ao passo 28 do fluxo principal (ativação e protocolo)
    else [Assinante desiste]
        A->>V: cancelarAssinatura()
        V->>C: cancelarAssinatura(): void
        C->>AS: encerrarSemAtivacao(): void
        AS->>AS: alterarStatus(ENCERRADA)
        C-->>V: assinatura encerrada
        V-->>A: informa que o processo foi encerrado sem ativação do plano
    end
```

---

## 3. Classes de Projeto novas identificadas a partir dos diagramas de sequência

Além das classes de domínio (Assinante, Assinatura, Pedido, ItemPedido, Prato, PlanoAssinatura, EnderecoEntrega, Pagamento, CartaoCredito, PreferenciaAlimentar), a análise das mensagens gerou as seguintes classes de projeto:

| Classe de projeto | Estereótipo | Por que surgiu nos diagramas |
|---|---|---|
| `ViewAssinatura` | Fronteira | Recebe os estímulos do Assinante nas Telas 1 a 11 e os repassa ao controlador (uma fronteira por ator). |
| `GatewayOperadora` | Fronteira | Encapsula a comunicação com o ator secundário Operadora de Cartão de Crédito (passos 25-27). |
| `ServicoSMS` | Fronteira | Encapsula o envio e a validação do código por SMS (passos 2 e 4). |
| `AssinaturaController` | Controlador | Coordena o caso de uso: recebe as mensagens da fronteira e delega às entidades (GRASP Controller). |
| `CatalogoAssinantes` | Collection | Busca o assinante pelo celular ou cria um novo. |
| `CatalogoPlanos` | Collection | Lista os planos disponíveis e busca plano por id. |
| `Cardapio` | Collection | Lista pratos por categoria e preferências e converte ids em objetos `Prato`. |
| `GeradorProtocolo` | Serviço | Gera o número de protocolo (passo 30). |
| `ResumoAssinatura` | Objeto de transferência | Agrupa os dados da mensagem de confirmação (plano, refeições, periodicidade, endereço, previsão, protocolo). |
| `StatusAssinatura` | Enumeração | `AGUARDANDO_PAGAMENTO`, `ATIVA`, `ENCERRADA`. |
| `StatusPedido` | Enumeração | `EM_MONTAGEM`, `APROVADO` (passo 29: pedido aprovado após o pagamento). |
| `CategoriaPrato` | Enumeração | `PRINCIPAL`, `ACOMPANHAMENTO`, `SOBREMESA`. |
| `QuantidadeExcedidaException` | Exceção | Sinaliza o FA2. |

---

## 4. Diagrama de Classes de Projeto

Os métodos de cada classe são exatamente as mensagens que ela recebe nos diagramas de sequência. Os relacionamentos foram derivados das mensagens:

- **Associação:** o objeto mantém referência a outro e envia mensagens a ele.
- **Composição:** o objeto cria a parte e controla seu ciclo de vida (`«create»` dentro dele).
- **Agregação:** coleções que guardam objetos, e partes recebidas prontas de fora.
- **Dependência:** o objeto apenas cria, usa ou lança outro, sem guardar referência.

```mermaid
classDiagram
    direction TB

    class ViewAssinatura {
        <<fronteira>>
        +informarCelular(String celular) void
        +informarCodigo(String codigo) void
        +selecionarPlano(int idPlano) void
        +informarPreferencias(String[] preferencias) void
        +selecionarPratos(int[] idsPratos) void
        +selecionarAcompanhamentos(int[] ids) void
        +selecionarSobremesas(int[] ids) void
        +consultarResumoPedido() void
        +informarEndereco(String rua, String numero, String complemento, String cidade, String cep) void
        +informarDadosPagamento(String numero, String validade, String nomeImpresso, String cvv) void
        +cancelarAssinatura() void
    }

    class AssinaturaController {
        <<controlador>>
        -celular : String
        -tentativasCodigo : int
        -assinante : Assinante
        -assinaturaAtual : Assinatura
        +informarCelular(String celular) void
        +informarCodigo(String codigo) boolean
        +selecionarPlano(int idPlano) void
        +informarPreferencias(String[] preferencias) void
        +selecionarPratos(int[] idsPratos) void
        +selecionarAcompanhamentos(int[] ids) void
        +selecionarSobremesas(int[] ids) void
        +consultarResumoPedido() ItemPedido[]
        +informarEndereco(String rua, String numero, String complemento, String cidade, String cep) void
        +informarDadosPagamento(String numero, String validade, String nomeImpresso, String cvv) boolean
        +cancelarAssinatura() void
        -registrarTentativaInvalida() void
    }

    class CatalogoAssinantes {
        <<collection>>
        -assinantes : Assinante[]
        +buscarOuCriar(String celular) Assinante
    }

    class CatalogoPlanos {
        <<collection>>
        -planos : PlanoAssinatura[]
        +listarDisponiveis() PlanoAssinatura[]
        +buscarPorId(int idPlano) PlanoAssinatura
    }

    class Cardapio {
        <<collection>>
        -semanaVigencia : Date
        -pratos : Prato[]
        +listarPratos(CategoriaPrato categoria, PreferenciaAlimentar[] preferencias) Prato[]
        +buscarPratos(int[] ids) Prato[]
    }

    class ServicoSMS {
        <<fronteira>>
        +enviarCodigo(String celular) void
        +validarCodigo(String celular, String codigo) boolean
        +invalidarCodigo(String celular) void
    }

    class GatewayOperadora {
        <<fronteira>>
        +autorizar(CartaoCredito cartao, String cvv, double valor) boolean
    }

    class GeradorProtocolo {
        <<servico>>
        +gerar() String
    }

    class Assinante {
        -celular : String
        -nome : String
        +Assinante(String celular)
        +contratar(PlanoAssinatura plano) Assinatura
        +definirPreferencias(String[] preferencias) void
        +getPreferencias() PreferenciaAlimentar[]
    }

    class PreferenciaAlimentar {
        -tipo : String
        +PreferenciaAlimentar(String tipo)
    }

    class PlanoAssinatura {
        -tipo : String
        -quantidadeRefeicoes : int
        -periodicidade : String
        -valor : double
        +getQuantidadeRefeicoes() int
        +getValor() double
    }

    class Assinatura {
        -status : StatusAssinatura
        -numeroProtocolo : String
        -dataContratacao : Date
        -previsaoPrimeiraEntrega : Date
        +Assinatura(PlanoAssinatura plano)
        +adicionarRefeicoes(Prato[] pratos) void
        +getComposicaoPedido() ItemPedido[]
        +definirEndereco(EnderecoEntrega endereco) void
        +calcularValorTotal() double
        +pagar(CartaoCredito cartao, String cvv) boolean
        +definirProtocolo(String numero) void
        +getResumoConfirmacao() ResumoAssinatura
        +encerrarSemAtivacao() void
        -alterarStatus(StatusAssinatura status) void
        -ativar() void
    }

    class Pedido {
        -status : StatusPedido
        -dataCriacao : Date
        +Pedido()
        +adicionarItem(Prato prato) void
        +getComposicao() ItemPedido[]
        +getQuantidadeTotal() int
        +aprovar() void
    }

    class StatusPedido {
        <<enumeration>>
        EM_MONTAGEM
        APROVADO
    }

    class ItemPedido {
        -quantidade : int
        +ItemPedido(Prato prato, int quantidade)
        +incrementarQuantidade() void
    }

    class Prato {
        -id : int
        -nome : String
        -categoria : CategoriaPrato
        -descricao : String
    }

    class EnderecoEntrega {
        -rua : String
        -numero : String
        -complemento : String
        -cidade : String
        -cep : String
        +EnderecoEntrega(String rua, String numero, String complemento, String cidade, String cep)
    }

    class Pagamento {
        -valor : double
        -status : String
        -dataPagamento : Date
        +Pagamento(double valor, CartaoCredito cartao)
        +autorizar(String cvv) boolean
        -registrar() void
    }

    class CartaoCredito {
        -numero : String
        -validade : String
        -nomeImpresso : String
        +CartaoCredito(String numero, String validade, String nomeImpresso)
    }

    class ResumoAssinatura {
        <<dto>>
        -plano : String
        -refeicoes : ItemPedido[]
        -periodicidade : String
        -endereco : String
        -previsaoEntrega : Date
        -protocolo : String
    }

    class StatusAssinatura {
        <<enumeration>>
        AGUARDANDO_PAGAMENTO
        ATIVA
        ENCERRADA
    }

    class CategoriaPrato {
        <<enumeration>>
        PRINCIPAL
        ACOMPANHAMENTO
        SOBREMESA
    }

    class QuantidadeExcedidaException {
        <<exception>>
        -limite : int
    }

    ViewAssinatura --> AssinaturaController : repassa estímulos
    AssinaturaController --> CatalogoAssinantes : busca assinante
    AssinaturaController --> CatalogoPlanos : busca planos
    AssinaturaController --> Cardapio : busca pratos
    AssinaturaController --> ServicoSMS : valida celular
    AssinaturaController --> GeradorProtocolo : gera protocolo
    AssinaturaController "1" --> "0..1" Assinante : assinante atual
    AssinaturaController "1" --> "0..1" Assinatura : assinatura atual
    AssinaturaController ..> EnderecoEntrega : cria
    AssinaturaController ..> CartaoCredito : cria

    CatalogoAssinantes "1" o-- "0..*" Assinante : guarda
    CatalogoPlanos "1" o-- "1..*" PlanoAssinatura : guarda
    Cardapio "1" o-- "1..*" Prato : disponibiliza

    Assinante "1" *-- "0..*" PreferenciaAlimentar : possui
    Assinante "1" *-- "0..*" Assinatura : contrata
    Assinatura "0..*" --> "1" PlanoAssinatura : refere-se a
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" o-- "0..1" EnderecoEntrega : entrega em
    Assinatura "1" *-- "0..*" Pagamento : tentativas de pagamento
    Assinatura --> StatusAssinatura
    Assinatura ..> ResumoAssinatura : cria
    Assinatura ..> QuantidadeExcedidaException : lança
    Pedido "1" *-- "1..*" ItemPedido : contém
    Pedido --> StatusPedido
    ItemPedido "0..*" --> "1" Prato : refere-se a
    Prato --> CategoriaPrato
    Pagamento "0..*" --> "1" CartaoCredito : realizado com
    Pagamento --> GatewayOperadora : solicita autorização
```

---

## 5. Mapeamento: mensagens do diagrama de sequência → classe responsável

| Mensagem recebida | Classe que a implementa | Justificativa |
|---|---|---|
| `informarCelular`, `informarCodigo`, `selecionarPlano`, `informarPreferencias`, `selecionarPratos`, `selecionarAcompanhamentos`, `selecionarSobremesas`, `consultarResumoPedido`, `informarEndereco`, `informarDadosPagamento`, `cancelarAssinatura` | `ViewAssinatura` e `AssinaturaController` | O Assinante interage com a fronteira, que repassa cada estímulo ao controlador do caso de uso. |
| `registrarTentativaInvalida` | `AssinaturaController` | O controlador acompanha as tentativas de validação do FA1. |
| `buscarOuCriar` | `CatalogoAssinantes` | A coleção conhece todos os assinantes. |
| `listarDisponiveis`, `buscarPorId` | `CatalogoPlanos` | A coleção conhece os planos. |
| `listarPratos`, `buscarPratos` | `Cardapio` | O cardápio conhece os pratos e suas categorias. |
| `enviarCodigo`, `validarCodigo`, `invalidarCodigo` | `ServicoSMS` | Responsável pela verificação por SMS. |
| `contratar`, `definirPreferencias`, `getPreferencias` | `Assinante` | O assinante contrata a assinatura (GRASP Creator) e conhece suas preferências. |
| `adicionarRefeicoes`, `getComposicaoPedido`, `definirEndereco`, `calcularValorTotal`, `pagar`, `definirProtocolo`, `getResumoConfirmacao`, `encerrarSemAtivacao`, `alterarStatus`, `ativar` | `Assinatura` | Especialista na informação (GRASP Expert): conhece plano, pedido, endereço, pagamentos e status. |
| `adicionarItem`, `getComposicao`, `getQuantidadeTotal`, `aprovar` | `Pedido` | Conhece e cria seus itens e controla o próprio status (aprovado após o pagamento). |
| `incrementarQuantidade` | `ItemPedido` | Conhece a própria quantidade. |
| `getQuantidadeRefeicoes`, `getValor` | `PlanoAssinatura` | Conhece o limite de refeições e o valor. |
| `autorizar(cvv)`, `registrar` | `Pagamento` | Solicita a própria autorização e registra o resultado. |
| `autorizar(cartao, cvv, valor)` | `GatewayOperadora` | Fronteira que se comunica com a Operadora de Cartão. |
| `gerar` | `GeradorProtocolo` | Responsável por gerar o número de protocolo. |

> Observação: o CVV é usado apenas na autorização e não é armazenado em `CartaoCredito` nem em `Pagamento`.
