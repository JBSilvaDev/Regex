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

## Outros Exemplos Práticos

### 1. Validando Números de Telefone
Padrão: `\d{3}-\d{3}-\d{4}`
Descrição: Isso valida números de telefone no formato "123-456-7890". Você pode garantir que os números estejam corretamente formatados.
```python
import re
telefone = "123-456-7890"
if re.match(r"^\d{3}-\d{3}-\d{4}$", telefone):
    print("Número de telefone válido")
else:
    print("Número de telefone inválido")
```

### 2. Verificando Nomes em Maiúsculas
Padrão: `[A-Z][a-z]*`
Descrição: Isso encontra nomes que começam com uma letra maiúscula, seguida de letras minúsculas, como "João" ou "Maria".
```python
import re
nomes = "João Maria pedro Ana"
resultado = re.findall(r"[A-Z][a-z]*", nomes)
print(resultado) # Saída: ['João', 'Maria', 'Ana']
```

### 3. Separando Palavras
Padrão: `\w+`
Descrição: Essa regex divide o texto em palavras. Útil para análise de texto ou contagem de palavras.
```python
import re
texto = "Esta é uma frase de exemplo."
palavras = re.findall(r"\w+", texto)
print(palavras) # Saída: ['Esta', 'é', 'uma', 'frase', 'de', 'exemplo']
```

### 4. Encontrando Datas
Padrão: `\d{2}/\d{2}/\d{4}`
Descrição: Localiza datas em formato "dd/mm/aaaa". Isso pode ser usado para extrair datas de um texto.
```python
import re
texto = "Hoje é 13/01/2026 e amanhã será 14/01/2026."
datas = re.findall(r"\d{2}/\d{2}/\d{4}", texto)
print(datas) # Saída: ['13/01/2026', '14/01/2026']
```

### 5. Removendo Espaços em Branco Extras
Padrão: `\s+`
Descrição: Remove espaços extras em um texto. Isso ajuda a limpar formatação inconsistente.
```python
import re
texto = "Texto   com  espaços   extras."
texto_limpo = re.sub(r"\s+", " ", texto).strip()
print(texto_limpo) # Saída: 'Texto com espaços extras.'
```

### 6. Capturando Hashtags
Padrão: `#(\w+)`
Descrição: Captura hashtags de redes sociais, como "#viagem" ou "#comida".
```python
import re
texto = "Adoro #programacao e #inteligenciaartificial."
hashtags = re.findall(r"#(\w+)", texto)
print(hashtags) # Saída: ['programacao', 'inteligenciaartificial']
```

### 7. Encontrando CEPs
Padrão: `\d{5}-\d{3}|\d{8}`
Descrição: Localiza CEPs em formato "12345-678" ou "12345678". Útil para extrair informações de endereço.
```python
import re
texto = "Meu CEP é 12345-678, e o do trabalho é 98765432."
ceps = re.findall(r"\d{5}-\d{3}|\d{8}", texto)
print(ceps) # Saída: ['12345-678', '98765432']
```

### 8. Correspondência de Cores em HTML
Padrão: `#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})`
Descrição: Encontra códigos de cores hexadecimais em HTML, como "#FF5733" ou "#A0B".
```python
import re
texto = "Cores: #FF5733, #FFF, #0A192F."
cores = re.findall(r"#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})", texto)
print(cores) # Saída: ['FF5733', 'FFF', '0A192F']
```