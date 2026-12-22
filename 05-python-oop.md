# 05 — Python: Programação Orientada a Objetos

📚 **Cursos:** Python POO — Curso em Vídeo (Guanabara) · Python: aplicando a Orientação a Objetos — Alura  
🔗 **Fontes:** youtube.com/@CursoemVideo · alura.com.br  
✅ **Status:** Concluído  
📅 **Período:** Outubro–Dezembro/2026

---

## Classes e objetos

- **Classe** é o molde (a forma de biscoito); **objeto** (instância) é o que sai dele e com o que se trabalha. Cada objeto tem o seu próprio estado.
- `self` é a referência à **instância específica** que chamou o método. O Python o passa sozinho: `p.desconto(10)` equivale a `Produto.desconto(p, 10)`.
- `__init__` **inicializa** o objeto. Antes dele, o Python já criou o objeto vazio.

```python
class Produto:
    def __init__(self, nome: str, preco: float):
        if preco < 0:
            raise ValueError("O preço não pode ser negativo.")
        self.nome = nome
        self.preco = preco
```


### Atributo de instância x atributo de classe

| | Onde fica | Quem acessa |
|---|---|---|
| Instância | `self.x` dentro do `__init__` | só a instância (cada uma tem o seu valor) |
| Classe | direto no corpo da classe | a classe e todas as instâncias (um valor compartilhado) |

- Bom uso de atributo de classe: um valor comum a todos (ex.: salário mínimo de referência numa classe `Funcionario`).
- Armadilha: `p1.taxa = 5` **não** altera a classe. Cria um atributo novo só em `p1`, que passa a mascarar o da classe. Para mudar para todos, altere pela classe (`Produto.taxa = 5`). Confira com `vars(p1)`.
- Lista ou dicionário guardado na classe é compartilhado entre todas as instâncias.

---

## Encapsulamento

- É o **princípio**: esconder o estado interno e expor uma interface controlada, para ninguém deixar o objeto num estado inválido. `_`, `__` e `property` são as ferramentas do Python para aplicá-lo.
- `_nome` — convenção de "uso interno". Não bloqueia nada.
- `__nome` — o Python faz *name mangling* e renomeia por dentro para `_Classe__nome`. Evita colisão de nomes em herança; **não é segurança** e ainda dá para acessar.

```python
class Produto:
    def __init__(self, nome: str, preco: float):
        self.nome = nome
        self.preco = preco          # passa pelo setter, a regra fica em um lugar só

    @property
    def preco(self) -> float:
        return self._preco

    @preco.setter
    def preco(self, valor: float) -> None:
        if valor < 0:
            raise ValueError("O preço não pode ser negativo.")
        self._preco = valor
```

- Quem usa continua escrevendo `p.preco = 50`; a validação acontece por baixo.

---

## Tipos de método

| Tipo | Recebe | Para que serve |
|---|---|---|
| Instância | `self` | mexe no estado de uma instância |
| `@classmethod` | `cls` | construtor alternativo ou estado da classe |
| `@staticmethod` | nada | função que pertence ao contexto da classe, sem usar `self` nem `cls` |

```python
@classmethod
def criar_produto(cls, dados: dict) -> "Produto":
    return cls(dados["nome"], dados["preco"])   # cls, não Produto: a subclasse recebe o tipo certo
```

- Devolver `Produto(...)` em vez de `cls(...)` faz uma subclasse receber um `Produto`, não o tipo dela.
- `dados["chave"]` falha na hora se a chave faltar; `dados.get("chave")` devolve `None` em silêncio.
- `@staticmethod` faz sentido quando a função só tem utilidade dentro daquele contexto (ex.: calcular a alíquota de uma `Empresa`). Fora dela perderia o contexto.

---

## Herança

- Vale quando existe uma relação **"é um"** (Pix é um Pagamento), não só atributos em comum.
- A subclasse precisa chamar `super().__init__(...)`. Sem isso, os atributos da mãe nunca são criados.

```python
class ProdutoEletronico(Produto):
    def __init__(self, nome: str, preco: float, garantia: int):
        super().__init__(nome, preco)
        if garantia < 0:
            raise ValueError("O período de garantia não pode ser negativo.")
        self.garantia = garantia

    def descricao(self) -> str:
        return super().descricao() + f", Garantia: {self.garantia} meses"
```

- Na sobrescrita, `super().metodo()` reaproveita o da mãe e a filha só acrescenta a parte dela. Se a mãe mudar, a filha acompanha.

---

## Polimorfismo e duck typing

- Polimorfismo é o mesmo método chamado em objetos de classes diferentes, cada um respondendo do seu jeito.
- **Duck typing:** quem sabe fazer a operação funciona, e a classe não importa. Uma classe nova entra sem mexer em quem chama.
- Uma cadeia de `isinstance(...)` é sinal de alerta: quem chama precisa conhecer todos os tipos, e cada tipo novo exige editar a função (e esquecer um gera bug silencioso).
- Python não tem sobrecarga de função por assinatura como Java. `functools.singledispatch` simula isso, e operadores como `+` são personalizados com métodos especiais (`__add__`).

---

## Classes abstratas

- `ABC` + `@abstractmethod` definem um **contrato**: toda subclasse concreta precisa implementar o método.
- Instanciar uma classe com método abstrato não implementado levanta `TypeError`.

```python
from abc import ABC, abstractmethod

class Pagamento(ABC):
    def __init__(self, valor: float):
        if valor < 0:
            raise ValueError("O valor do pagamento não pode ser negativo.")
        self.valor = valor

    @abstractmethod
    def processar_pagamento(self): ...

class Pix(Pagamento):
    def processar_pagamento(self):
        print(f"Processando pagamento via Pix: R${self.valor:.2f}")
```

- Parâmetros do construtor que não são atribuídos a `self.` se perdem. Esse tipo de falha é o que os testes pegam.

---

## Herança x composição

| | Pergunta | Exemplo |
|---|---|---|
| Herança | "é um" | Pix é um Pagamento |
| Composição | "tem um" | Carrinho tem Produtos |

**Por que se diz "prefira composição":** é o padrão, não uma proibição.
- A filha fica acoplada à implementação da mãe: mudar a mãe pode quebrar as filhas.
- A hierarquia é rígida: combinar características (ex.: com garantia **e** perecível) multiplica classes. Com composição, o objeto é montado com peças.
- Herdar do tipo errado traz métodos que não fazem sentido: `class Carrinho(list)` herda `sort` e `insert`. Um `Carrinho` que *tem* uma lista interna expõe só o que importa.

---

## Métodos especiais (dunder)

- `__init__` — inicializa. `__str__` — o que o `print` mostra; sem ele, aparece o endereço do objeto (`<Produto object at 0x...>`).
- `__eq__` — define o que é "igual". Sem ele, `==` compara a identidade (o local na memória) e dois produtos iguais dão `False`.

```python
def __eq__(self, other):
    if not isinstance(other, Produto):
        return NotImplemented
    return self.nome == other.nome and self.preco == other.preco
```

- `__add__` faz o `+` funcionar na própria classe (ex.: somar um produto ao carrinho).

---

## Conceito central

> POO é organizar o código em objetos que **guardam o próprio estado** e **expõem só uma interface pública** (encapsulamento), seguindo **contratos** (abstração). Objetos de classes diferentes respondem à mesma chamada do seu jeito (polimorfismo). Herança reaproveita comportamento quando existe um "é um"; para um "tem um", composição.

---

## Bibliotecas que apareceram no curso (uso leve)

- **rich** — saída de terminal formatada (`Console`, `Panel`, `Table`), separada da regra de negócio.
- **hashlib** — hash unidirecional (`sha256`, `.hexdigest()`); a senha nunca é guardada nem comparada em texto puro.
- **locale** — formatação de moeda e número por região (`pt_BR`); altera estado global do processo.
- **re** — validação e busca com expressões regulares (`match`, `fullmatch`, `search`, `compile`).
- **json** e **xml.etree.ElementTree** — exportação de dados; o JSON é direto, o XML exige montar a árvore nó a nó.
- **datetime** — datas e prazos como tipos próprios (`date`, `datetime`, `timedelta`), nunca texto solto.

---

## Prática

- **Calculadora CLI v2.0:** refatoração com classes, diagrama de classes em Mermaid e os mesmos testes de mesa passando.
- **Quiz CLI:** classes de domínio (`Pergunta`, `Quiz`) e, se fizer sentido, herança.
- **Controle de Vendas:** classes de domínio, `property` com validação e dinheiro em `Decimal`.
- Métodos especiais menos comuns e detalhes finos se consultam na documentação quando o projeto pedir.
