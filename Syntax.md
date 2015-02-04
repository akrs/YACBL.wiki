# Microsyntax
```
letter = [A-za-z]
digit = [0-9]
keyword = 'Obj' | 'func' | 'int' | 'bool'| 'float' | 'uint' | 'tuple' | 'for' | 'while' | 'if' | 'public' | 'private' | 'pretected' | 'void' | 'null' | 'main' | 'in' | 'true' | 'false' | 'return' | 'Interface'
id = letter (letter|digit|'_')*
intlits = digit+
floatlits = digit+*'.'digit+
relops = '<' | '<=' | '==' | '!=' | '>=' | '>'
binops = '&' | '^' | '<<' | '>>'| '|'
addops = '+' | '-'
multops = '*' | '/'
prefixops = '!' | '-'
boollits = 'true' | 'false'
posfixops = '++' | '--'
skip = [\x09-\x0d \p{Zs}] | '###'^'###'*'###' | '#'[^\r\n]*[\r\n]
EOL = [\u2028 \u2029]
```