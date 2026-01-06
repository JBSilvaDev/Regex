# Metacaracteres e Seus Significados

Os metacaracteres são os elementos que tornam o regex tão poderoso. Eles permitem criar padrões complexos para busca e manipulação de texto.

## Principais Metacaracteres

- `.`: Corresponde a qualquer caractere, exceto uma nova linha.
- `^`: Indica o início de uma string.
- `$`: Indica o final de uma string.
- `*`: Corresponde a zero ou mais ocorrências do padrão anterior.
- `+`: Corresponde a uma ou mais ocorrências do padrão anterior.
- `?`: Corresponde a zero ou uma ocorrência do padrão anterior.
- `{n}`: Corresponde exatamente a `n` ocorrências do padrão anterior.
- `{n,}`: Corresponde a pelo menos `n` ocorrências.
- `{n,m}`: Corresponde a pelo menos `n` e no máximo `m` ocorrências.
- `[]`: Define um conjunto de caracteres. Ex.: `[abc]` corresponde a "a", "b" ou "c".
- `|`: Representa uma alternativa. Ex.: `a|b` corresponde a "a" ou "b".
- `()` : Agrupa padrões e define a ordem de aplicação.

## Especificando Caracteres

- `.`: Qualquer caractere.
- `\d`: Qualquer dígito (0-9).
- `\D`: Não é dígito.
- `\w`: Qualquer alfanumérico (letras, números e `_`).
- `\W`: Não é alfanumérico.
- `\s`: Espaço em branco (espaço, tabulação, nova linha).
- `\S`: Não é espaço em branco.
- `\b`: Fronteira de palavra (início ou fim de uma palavra).
- `\B`: Não está em uma fronteira de palavra.
- `\A`: Início da string.
- `\Z`: Final da string.
- `\t`: Tabulação.
- `\n`: Nova linha.
- `\r`: Retorno de carro.
- `\f`: Avanço de formulário.
- `\v`: Tab vertical.

## Exemplos

- `a.b`: Corresponde a "a" seguido de qualquer caractere e depois "b" (ex.: "acb", "a1b").
- `^abc`: Corresponde a "abc" apenas se estiver no início da string.
- `abc$`: Corresponde a "abc" apenas se estiver no final da string.
- `\d+`: Corresponde a um ou mais dígitos (ex.: "123", "4567").
- `\s+`: Corresponde a um ou mais espaços em branco (ex.: " ", "\t").

No próximo capítulo, veremos como aplicar esses conceitos em diferentes linguagens.