# Boas Práticas com Regex

Trabalhar com regex pode ser desafiador, especialmente ao lidar com padrões complexos. Aqui estão algumas boas práticas para facilitar o uso e a manutenção de expressões regulares.

## 1. Use Comentários e Flags
Em linguagens como Python, é possível usar a flag `re.VERBOSE` para adicionar comentários em regex:

```python
import re
padrao = re.compile(r"""
    ^               # Início da string
    [\w.-]+        # Usuário (letras, números, pontos e hifens)
    @               # Símbolo @
    [\w.-]+        # Domínio
    \.             # Ponto
    \w+$           # Extensão
""", re.VERBOSE)
```

## 2. Teste Suas Expressões
Utilize ferramentas online para testar regex, como:

- [Regex101](https://regex101.com/)
- [RegExr](https://regexr.com/)

## 3. Evite Regex Desnecessário
Nem todos os problemas precisam de regex. Para buscas simples, métodos como `startswith` ou `in` podem ser mais eficientes.

## 4. Documente Seus Padrões
Explique o que cada parte da regex faz, especialmente se for complexa.

## 5. Divida Padrões Complexos
Se possível, divida regex complexas em partes menores e combine-as.

Seguindo essas práticas, você garantirá que suas regex sejam mais legíveis, eficientes e fáceis de manter.