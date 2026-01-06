# Usando Regex no Python

A linguagem Python oferece o módulo `re` para trabalhar com expressões regulares. Este módulo fornece diversas funções úteis para busca, substituição e manipulação de texto.

## Importando o Módulo
Antes de usar regex no Python, é necessário importar o módulo:

```python
import re
```

## Principais Funções

### `re.compile()`
Compila um padrão regex para reutilização:

```python
padrao = re.compile(r"\d+")
```

### `re.search()`
Procura a primeira ocorrência do padrão em uma string:

```python
resultado = re.search(r"\d+", "A idade é 29")
print(resultado.group())  # Saída: 29
```

### `re.findall()`
Encontra todas as ocorrências do padrão em uma string:

```python
resultado = re.findall(r"\d+", "Idades: 29, 35 e 42")
print(resultado)  # Saída: ['29', '35', '42']
```

### `re.finditer()`
Retorna um iterador com todas as ocorrências do padrão:

```python
resultado = re.finditer(r"\d+", "Idades: 29, 35 e 42")
for match in resultado:
    print(match.group())
```

### `re.sub()`
Substitui ocorrências do padrão por outra string:

```python
texto = re.sub(r"\d+", "XX", "Idades: 29, 35 e 42")
print(texto)  # Saída: Idades: XX, XX e XX
```

No próximo capítulo, exploraremos exemplos práticos em outras linguagens.