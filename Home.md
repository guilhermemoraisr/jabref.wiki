Este repositório possui a adição de testes em relação a multiplas decisões e condições que são baseados em um método "getPart" da classe StringUtil, que está localizada em "src/main/java/org/jabref/model/strings/StringUtil.java".

## Tabela de cobertura de múltiplas condições

| D  | Condição                                                              | Situação para True                                                              | Situação para False                                                              |
|----|-----------------------------------------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| 80 | (index < text.length()) && Character.isWhitespace(text.charAt(index)) | (index < text.length()) && Character.isWhitespace(text.charAt(index)) == true   | (index < text.length()) && Character.isWhitespace(text.charAt(index)) == false   |
| 85 | index < text.length()                                                 | (index < text.length()) == true                                                 | (index < text.length()) == false                                                 |
| 87 | !terminateOnEndBraceOnly && (count == 0) && Character.isWhitespace(c) | (!terminateOnEndBraceOnly && (count == 0) && Character.isWhitespace(c)) == true | (!terminateOnEndBraceOnly && (count == 0) && Character.isWhitespace(c)) == false |
| 91 | (c == '}') && (--count < 0)                                           | ((c == '}') && (--count < 0)) == true                                           | ((c == '}') && (--count < 0)) == false                                           |
| 93 | c == '{'                                                              | (c = '{') == true                                                               | (c == '{') == false                                                              |

## Casos de teste elaborados

| Caso de teste | Input                     | Expected Output |
|---------------|---------------------------|-----------------|
| 1             | "abobrinha",3, false      | "rinha"         |
| 2             | "abob rinha" , 3 , false  | "rinha"         |
| 3             | "abobrinha" , 7 , false   | "a"             |
| 4             | "abobrinha" , 15 , false  | ""              |
| 5             | "" , 3 , false            | ""              |
| 6             | "}" , 3 , true            | ""              |
| 7             | "abob{rinha}" , 3 , true  | "{rinha}"       |
| 8             | "abob{rinha}" , 3 , false | "{rinha}"       |
| 9             | "{" , 3 , false           | ""              |
| 10            | "{a",0, false             | "a"             |
