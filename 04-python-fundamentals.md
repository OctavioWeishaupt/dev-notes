# 04 — Python: Fundamentos

📚 **Cursos:** Python — Curso em Vídeo (Guanabara, Mundos 1 a 3) · Python: crie a sua primeira aplicação — Alura  
🔗 **Fontes:** youtube.com/@CursoemVideo · alura.com.br  
✅ **Status:** Concluído  
📅 **Período:** Setembro–Outubro/2026

---

## Entrada, saída e operadores

```python
nome = input("Nome: ")          # input sempre devolve str
idade = int(input("Idade: "))   # converter quando precisar de número
print("Olá,", nome)
```

| Operador | O que faz | Exemplo |
|---|---|---|
| `+` `-` `*` | soma, subtração, multiplicação | `2 + 3` → `5` |
| `/` | divisão (sempre float) | `7 / 2` → `3.5` |
| `//` | divisão inteira | `7 // 2` → `3` |
| `%` | resto | `7 % 2` → `1` |
| `**` | potência | `2 ** 3` → `8` |

- `=` **atribui** um valor (`x = 5`). `==` **compara** e devolve `True` ou `False`.
- Comparação: `==` `!=` `>` `<` `>=` `<=` · Lógicos: `and` `or` `not` · Pertinência: `in`

---

## Variáveis e tipos

- **Primitivos:** `int`, `float`, `str`, `bool`
- **Compostos:** `tuple`, `list`, `dict`
- `type(valor)` mostra o tipo. Conversão é explícita: `int()`, `float()`, `str()`.

---

## Estruturas de controle

```python
if nota >= 7:
    print("Aprovado")
elif nota >= 5:
    print("Recuperação")
else:
    print("Reprovado")

match opcao:                # Python 3.10+
    case 1:
        print("Somar")
    case _:                 # caso padrão
        print("Opção inválida")
```

---

## Estruturas de repetição

```python
for i in range(2, 10, 2):   # início, fim (exclusivo), passo → 2, 4, 6, 8
    print(i)

while condicao:
    ...
```

- `break` — sai do laço.
- `continue` — pula para a próxima volta.
- `for` quando se sabe o que percorrer · `while` quando depende de uma condição.

---

## Strings

```python
t = "Python"
f"Olá, {t}!"        # interpolação
f"{3.14159:.2f}"    # 3.14 — duas casas decimais
t[0:3]              # 'Pyt'  — fatiamento (fim exclusivo)
t[::-1]             # 'nohtyP'
```

- Métodos comuns: `upper()`, `lower()`, `strip()`, `split()`, `replace()`, `find()`, `len()`.
- Strings são imutáveis: os métodos devolvem uma nova string.

**Cores no terminal (padrão ANSI):**

```python
print("\033[31mTexto vermelho\033[m")   # \033[ código m ... \033[m reseta
```

---

## Tuplas, listas e dicionários

| Tipo | Sintaxe | Mutável |
|---|---|---|
| Tupla | `(1, 2, 3)` | Não |
| Lista | `[1, 2, 3]` | Sim |
| Dicionário | `{"nome": "Ana"}` | Sim |

```python
lista = [3, 1, 2]
lista.append(4)
lista.sort()

d = {"nome": "Ana"}
d["idade"] = 21
for chave, valor in d.items():
    print(chave, valor)
```

**Cuidado com cópia de lista:**

```python
a = [1, 2, 3]
b = a            # NÃO copia: os dois nomes apontam para a mesma lista
c = a.copy()     # cópia de verdade (ou a[:])
```

---

## Funções

```python
def somar(a, b=0):               # b é opcional (valor padrão)
    """Soma dois números."""      # docstring
    return a + b                 # com retorno

def saudar(nome):                # sem retorno (devolve None)
    print(f"Olá, {nome}")

def somar_tudo(*args):           # recebe qualquer quantidade de parâmetros (tupla)
    return sum(args)
```

- **Escopo:** variável criada dentro da função é local; a de fora é global.

---

## Módulos e pacotes

- **Módulo:** arquivo `.py` · **Pacote:** pasta com módulos · **Biblioteca:** código pronto, do Python ou de terceiros.

```python
import math
from random import randint
from meu_modulo import minha_funcao     # módulo próprio
```

- Usados: `math`, `random`, `datetime`.
- Modularizar = separar o programa em funções e arquivos, cada um com uma responsabilidade.

---

## Tratamento de erros

```python
try:
    n = int(input("Número: "))
except ValueError:
    print("Isso não é um número.")
else:
    print("Deu certo:", n)        # só roda se não houve erro
finally:
    print("Sempre executa")
```

---

## Arquivos

```python
with open("dados.txt", "w", encoding="utf-8") as f:   # w = escrever (apaga o anterior)
    f.write("linha 1\n")

with open("dados.txt", "a", encoding="utf-8") as f:   # a = acrescentar
    f.write("linha 2\n")

with open("dados.txt", "r", encoding="utf-8") as f:   # r = ler
    conteudo = f.read()
```

- `with` fecha o arquivo sozinho, mesmo se der erro.

---

## Conceito central

> Fundamentos são as peças. O que importa é saber combiná-las para resolver um problema — a sintaxe exata se consulta.

---

## O que ainda consolida só com prática

- Usar `continue` com naturalidade na hora de montar uma solução
- JSON — aprende junto com SQL e APIs
- `venv`, `pip` e `requirements.txt` — estudo dedicado antes do 2º projeto ou do FastAPI
