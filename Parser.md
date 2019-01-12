# Lexer
## Structure
Lexer is a part of Parser, that translates stream of chars to tokens.

Token is just a dictionary that consists of:

|Field| What is it|
|---------|---------------------|
|Keyword  | Is a stream of chars|
|Lexem    | Is a token name|
|Word     |Word index in source stream|
|Line     |Source stream line index that consist this word|

In Exodus lexer is just an array of token templates consists of:
- Token name.
- Regular expression or list of keywords.
```json
{
    "lexer": [
         {
             "name": "apple",
             "match": "^Apples$"
         },
         {
             "name": "orange",
             "match": "^Oranges$"
         },
         {
             "name": "other",
             "keywords": ["Bananas", "Potatoes"]
         }
    ]
}
```
## Special token template
Every lexer have to contain token template with name 'special'. 
The regexp of this token template using by lexer as separators.
```json
{
    "lexer": [
         {
             "name": "special",
             "match": "(,)|\\s"
         },
         {
             "name": "apple",
             "match": "^Apples$"
         },
         {
             "name": "orange",
             "match": "^Oranges$"
         },
         {
             "name": "other",
             "keywords": ["Bananas", "Potatoes"]
         }
    ]
}
```
## Complete Example
Create file `Parsers/fruits.json` with text from previous example.

Create file `fruits.py` with this source:
```python
import json
import Parser

text = 'Oranges'

with open('Parsers/fruits.json') as f:
        parser = json.load(f)
        tokens = Parser.tokenize(text, parser)
        print(tokens)
```
Output:
```
[
{'keyword': 'Oranges', 'lexem': 'orange', 'word': 0, 'line': 0},
{'keyword': None, 'lexem': 'eof', 'word': 1, 'line': 0}
]
```

As you can see, lexer add 'eof' token automatically. This thing can be used by Parser.
Let's modify 'text' string a little bit:
```python
import json
import Parser

text = 'Oranges !'

with open('Parsers/fruits.json') as f:
        parser = json.load(f)
        tokens = Parser.tokenize(text, parser)
        print(tokens)
```
Output:
```
Lexer: unexpected symbol(1 line 2 word)
```
In this case, lexer did not found any tokens that suceed this word.
It automatically throws error and stop compiling.
Let's play a little bit with 'text' string:
```python
import json
import Parser

text = 'Oranges, Apples, Potatoes, Bananas'

with open('Parsers/fruits.json') as f:
        parser = json.load(f)
        tokens = Parser.tokenize(text, parser)
        print(tokens)
```
Output:
```
[
{'keyword': 'Oranges', 'lexem': 'orange', 'word': 0, 'line': 0},
{'keyword': ',', 'lexem': 'special', 'word': 1, 'line': 0},
{'keyword': 'Apples', 'lexem': 'apple', 'word': 2, 'line': 0},
{'keyword': ',', 'lexem': 'special', 'word': 3, 'line': 0},
{'keyword': 'Potatoes', 'lexem': 'other', 'word': 4, 'line': 0},
{'keyword': ',', 'lexem': 'special', 'word': 5, 'line': 0},
{'keyword': 'Bananas', 'lexem': 'other', 'word': 6, 'line': 0},
{'keyword': None, 'lexem': 'eof', 'word': 7, 'line': 0}]
```
That's all you need to know about lexical analysis in Exodus!