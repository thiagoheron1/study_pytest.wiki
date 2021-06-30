# PyTest

---

- **Este tutorial segue este vídeo do Canal do** [Eduardo Mendes - Pytest: Uma introdução - Live de Python #167
](https://www.youtube.com/watch?v=MjQCvJmc31A)



### 1- Livros recomendados:

![](https://github.com/thiagoheron1/study_pytest/blob/main/images_wiki/Screenshot_from_2021-06-28_22-37-55.png)
![](https://github.com/thiagoheron1/study_pytest/blob/main/images_wiki/Screenshot_from_2021-06-28_22-38-20.png)

### 2 - Introdução

---

- O PyTest é um Framework em Python dedicado a testes, é uma alternativa mais "pythonica" ao unittest. Além disso, há diversos plugins, com + de 300 disponíveis.

**Nomenclatura**

- Os arquivos, métodos, funções, devem começar com test_ ou terminar com _test, inclusive o nome do diretórios de testes (test ou tests)

**Instalando**

```python
pip install pytest
```

**CLI PyTest**

```bash
# Executando testes no PyTest.
pytest 
pytest test_*.py 
pytest *_test.py

# Quiet (Oculta os logs).
pytest -q 
pytest --quiet

# Verbose (Exibe os nome dos testes executados).
pytest -v

# Flag -x: Ele para de executar quando encontra o primeiro erro (Failed Fast).
pytest -x 

# Exibe os prints (STDOUT)
pytest -s

# Consegue parar depois do erro, e te permite debugar o código naquele exato momento.
pytest --pdb

# Roda os testes que tem goiabada no nome dos métodos/funções.
pytest -k "goiabada"
```

**Tipos de Erros**

```python
. : Passou
F : Falhou
x : Falha esperada.
X : Falha esperada, mas não falhou.
s : Pulou (skiped)
```

**Tipos de Asserts**

---

```python
assert hasattr(x, "check")
```

**Resultados de Testes**

---

- O PyTest conta com uma ferramenta de report incluída para o formato **Junit** (padrão dos Frameworks de Testes).
- Existem outros padrões como JSON, etc. Mas o padrão do "mercado" para salvar testes é em XML.

```python
pytest -junitxml report.xml
```

### 3 - Marks (Marcações, argumentos e metadados)

---

- A funcionalidade de marcação pode nos ajudar a montar "tags" ou "grupos" para testes específicos. Podemos simplificar chamadas ou rodas testes específicos para casos específicos.

**Importando Mark**

```python
from pytest import mark
```

**Definição de Mark**

```python
# Definição da Mark: "tag" pode ser qualquer nome.
@mark.tag

# Chamando testes de uma marcação (Executa todos os testes com marcação goiabada)
pytest -m goiabada
pytest -m goiabada -v 

pytest -m "not goiabada" -v # (Executa todos que não tem marcação goiabada)
```

**Marks Tags Embutidas no PyTest**

---

- O PyTest fornece um grupo de tags que facilitam o nosso dia a dia em coisas que são comuns em várias suítes de testes.

```python
@mark.skip: Para pular um teste.
@mark.skipif: Para pular um teste em determinado contexto.
@mark.xfail: É esperado que esse teste falhe em algum contexto.
@mark.usefixture: Falaremos depois sobre isso.
@mark.parametrize: Para parametrizar testes.
```

**Exemplo da @mark.skip**

```python
@mark.skip(reason="Ainda não implementei")
def test_a_ser_implementado():
   pass

# Para esse teste ele vai retornar a letra "s" quando executar o pytest.
```

**Exemplo da @mark.parametrize**

- Imagine que você gastaria de fazer uma gama de testes somente alterando os valores e checando seus resultados? O **parametrize** cria um esquema de "sub testes" onde cada parâmetro será executado uma única vez, mas o teste será executado múltiplas vezes.

```python
@mark.parametrizado
@mark.parametrize(
   "parametro,resultado_esperado",
   [(1, 3), (3, 5), (5, 7)]
)

def test_soma_mais_2(parametro, resultado_esperado):
   assert soma_mais_dois(parametro) == resultado_esperado

@mark.parametrize(
   "dataframe,dim_fact",
   [(pd.DataFrame(), DimSkus), (pd.DataFrame(), FactSales)]
)

def test_x(dataframe, dim_fact):
   assert dim_fact(dataframe) == RESULTADO
```

**Exemplo de @mark.xfail**

- Usamos xfail quando sabemos que alguma coisa vai falhar, e ela tem que falhar!
- A ideia não é testar testes que falham, e sim dizer que aquele teste específico vai falhar dado a um contexto, digamos que por algum motivo o teste so funcione em ambiente linux, e quando for rodar em windows vai falhar.
- **Ele espera que não funcione no Windows, te retornando X ou x, dizendo se se comportou de acordo com o esperado.**

```python
@mark.xfail
def test_xfail_windows(sys.platform=='win32'):
    assert brincadeira(20) == "goiabada"

@mark.xfail
def test_xfail_python_3(python.version < 3):
    assert brincadeira(20) != "goiabada"
```

**Exemplos de @mark.skipif**

- Com a mesma ideia do mark.xfail, no mark.skipif apenas dizemos pra ele não rodar em um determinado contexto.
- **Ele não é executado no windows**

```python
@mark.skipif(sys.platform == 'win32')
def test_goiabada():
	...
```

### 4 - Fixtures

---

- Fixture é basicamente uma maneira de "entrar" em um contexto. Ou prover uma ferramenta que precise ser executada "antes" dos testes ou "depois" dos testes.
- Basicamente é uma forma para evitar repetição de código em testes.

**Importanto Fixtures**

```python
from pytest import fixture
```

### 5 - Conftests

---

- O conftest centraliza as fixtures

### 6 - Factory Boy

---

![](https://github.com/thiagoheron1/study_pytest/blob/main/images_wiki/Screenshot_from_2021-06-29_12-30-43.png)

- O Factory Boy é uma forma de usar o faker para gerar objetos com dados "fakes", evitando criar milhares de fixtures semelhantes.

```python
pipenv install factory_boy
```
