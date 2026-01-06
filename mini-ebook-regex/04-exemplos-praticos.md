# Exemplos Práticos

Neste capítulo, veremos exemplos práticos de uso de regex em diferentes linguagens de programação.

## Exemplos para Especificação de Caracteres

### `.` (Qualquer caractere)
```python
import re
texto = "a1b a2b a3b"
resultado = re.findall(r"a.b", texto)
print(resultado)  # Saída: ['a1b', 'a2b', 'a3b']
```

### `\d` (Qualquer dígito)
```python
import re
texto = "Idades: 29, 35 e 42"
resultado = re.findall(r"\d+", texto)
print(resultado)  # Saída: ['29', '35', '42']
```

### `\D` (Não é dígito)
```python
import re
texto = "123abc456"
resultado = re.findall(r"\D+", texto)
print(resultado)  # Saída: ['abc']
```

### `\w` (Qualquer alfanumérico)
```python
import re
texto = "Nome: João, Idade: 30"
resultado = re.findall(r"\w+", texto)
print(resultado)  # Saída: ['Nome', 'João', 'Idade', '30']
```

### `\W` (Não é alfanumérico)
```python
import re
texto = "Nome: João, Idade: 30"
resultado = re.findall(r"\W+", texto)
print(resultado)  # Saída: [': ', ', ', ': ']
```

### `\s` (Espaço em branco)
```python
import re
texto = "João tem 30 anos"
resultado = re.findall(r"\s", texto)
print(resultado)  # Saída: [' ', ' ', ' ']
```

### `\S` (Não é espaço em branco)
```python
import re
texto = "João tem 30 anos"
resultado = re.findall(r"\S+", texto)
print(resultado)  # Saída: ['João', 'tem', '30', 'anos']
```

### `\b` (Fronteira de palavra)
```python
import re
texto = "palavra outra-palavra"
resultado = re.findall(r"\bpalavra\b", texto)
print(resultado)  # Saída: ['palavra']
```

### `\B` (Não está em uma fronteira de palavra)
```python
import re
texto = "palavra outra-palavra"
resultado = re.findall(r"\Bpalavra", texto)
print(resultado)  # Saída: []
```

### `\A` (Início da string)
```python
import re
texto = "Início e fim"
resultado = re.match(r"\AInício", texto)
print(bool(resultado))  # Saída: True
```

### `\Z` (Final da string)
```python
import re
texto = "Início e fim"
resultado = re.search(r"fim\Z", texto)
print(bool(resultado))  # Saída: True
```

### `\t` (Tabulação)
```python
import re
texto = "João\tMaria"
resultado = re.findall(r"\t", texto)
print(resultado)  # Saída: ['\t']
```

### `\n` (Nova linha)
```python
import re
texto = "Linha 1\nLinha 2"
resultado = re.findall(r"\n", texto)
print(resultado)  # Saída: ['\n']
```

### `\r` (Retorno de carro)
```python
import re
texto = "Linha 1\rLinha 2"
resultado = re.findall(r"\r", texto)
print(resultado)  # Saída: ['\r']
```

### `\f` (Avanço de formulário)
```python
import re
texto = "Página 1\fPágina 2"
resultado = re.findall(r"\f", texto)
print(resultado)  # Saída: ['\f']
```

### `\v` (Tabulação vertical)
```python
import re
texto = "Texto\vTexto"
resultado = re.findall(r"\v", texto)
print(resultado)  # Saída: ['\v']
```

## Validação de E-mail

### Python
```python
import re
email = "usuario@exemplo.com"
if re.match(r"^[\w.-]+@[\w.-]+\.\w+$", email):
    print("E-mail válido")
else:
    print("E-mail inválido")
```

### JavaScript
```javascript
const email = "usuario@exemplo.com";
const padrao = /^[\w.-]+@[\w.-]+\.\w+$/;
if (padrao.test(email)) {
    console.log("E-mail válido");
} else {
    console.log("E-mail inválido");
}
```

## Extração de URLs

### Python
```python
import re
texto = "Visite https://exemplo.com e http://teste.com.br"
urls = re.findall(r"https?://[\w.-]+", texto)
print(urls)  # Saída: ['https://exemplo.com', 'http://teste.com.br']
```

### JavaScript
```javascript
const texto = "Visite https://exemplo.com e http://teste.com.br";
const urls = texto.match(/https?:\/\/[\w.-]+/g);
console.log(urls); // Saída: ['https://exemplo.com', 'http://teste.com.br']
```

## Extração de Informações de Texto Estruturado

### Exemplo: Contar Ocorrências de Categorias
```python
import re

texto = """
Cerveja importada (330 ml) - R$12,30598615178 - bebida
Cerveja nacional (0,5 litros) - R$6,10 - bebida
Garrafa de vinho (750ml) - R$39,90 - bebida
Água (garrafa de 1,5 litros) - R$3,30 - bebida
Alface (1 unidade) - R$3,50 - comida
Cebolas (1kg) - R$5,10 - comida
Batatas (1 kg) - R$5,20 - comida
Tomates (1 kg) - R$7,90 - comida
"""

# Contar quantas vezes "comida" aparece
padrao = re.compile("comida")
resultado = re.findall(padrao, texto)
print(len(resultado))  # Saída: 4

# Contar quantas vezes "bebida" aparece
padrao = re.compile("bebida")
resultado = re.findall(padrao, texto)
print(len(resultado))  # Saída: 4
```

### Exemplo: Extração de Preços
```python
import re

texto = """
Cerveja importada (330 ml) - R$12,30598615178 - bebida
Cerveja nacional (0,5 litros) - R$6,10 - bebida
Garrafa de vinho (750ml) - R$39,90 - bebida
Água (garrafa de 1,5 litros) - R$3,30 - bebida
"""

# Extrair todos os preços
padrao = re.compile(r"R\$\d+,?\d*")
resultado = re.findall(padrao, texto)
print(resultado)  # Saída: ['R$12,30598615178', 'R$6,10', 'R$39,90', 'R$3,30']
```

### Exemplo: Extração de Quantidades
```python
import re

texto = """
Cerveja importada (330 ml) - R$12,30598615178 - bebida
Cerveja nacional (0,5 litros) - R$6,10 - bebida
Garrafa de vinho (750ml) - R$39,90 - bebida
Água (garrafa de 1,5 litros) - R$3,30 - bebida
"""

# Extrair quantidades entre parênteses
padrao = re.compile(r"\((.+?)\)")
resultado = re.findall(padrao, texto)
print(resultado)  # Saída: ['330 ml', '0,5 litros', '750ml', 'garrafa de 1,5 litros']
```

No próximo capítulo, abordaremos boas práticas ao trabalhar com regex.