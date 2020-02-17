The regular expression library re must be imported into your program before you can use it. The simplest use of the regular expression library is the search() function. The following program demonstrates a trivial use of the search function.

```Python

# Search for lines that contain 'From'
import re
hand = open('mbox-short.txt')
for line in hand:
    line = line.rstrip()
    if re.search('From:', line):
        print(line)

```


| Notation | Matchs to | Example | gets |
|----------|-------------|---------|------|
| literal  | Literal string | foo | "foo" |
| re1\|re2 | `re1` or `re2` | foo\|bar | "foo", "bar" |
| . | Any character | b.b | "bab", "bbb", "bcb"... |
| ^ | *start of string* | ^Dear | Dear, Dearest, Dearly... | 
| $ | *End of string* | /bin/*sh$ | |
| | | \.jpg$ | all Images jpg format |
| ^a$ | Literal full string | ^Text$ | "Text" |
| + | 1 or more of precedent | [a-z]+\.com | |
| ? | 0 or 1 | goo? | |
|{N}| N ocurrences | [0-9]{3} | |
| {N,M} | N to M ocurrences | [0-9]{5,9} | |
| [...] | any single character | [aeiou] | |
| | | b[aei]t | bat, bet, bit |
| [..x-y..] | Any char in rane x to y | [0-9],[A-Za-z] | |
| [^...] | Do not match | [^aeiou], [^A-Za-z0-9_] | |
| (*\|+\|?]{})? | Apply "non-greedy" of symbol | .*?[a-z] | |
| (...) | Subgroup | ([0-9]{3})? , f(oo\|u)bar | |


| Special Characters | | |
|--------------------|-|-|
| \d | decimal digit | data\d+.txt |
| \D | NOT decimal digit | |
| \w | Alphanumeric char | [A-Za-z]\w+ |
| \W | Not that | |
| \s | WhiteSpace | |
| \S | Not | |
| \b | Word Boundary | |
|    | \bthe | Word that stars with "the" |
|    | \bthe\b | Only "the" |
|    | \Bthe | String that contains but not begins with "the" |
| \N | Subgroup N | \16 |
| \A (\Z) | Start (end) of string | |


| Extensions | Explanation | Example     |
|------------|-------------|-------------|
| (?iLmsux)  | flags       | (?x), (?im) |
| (?:...)    |             | (?:\w\.)*   |
| (?P<name>..) |           | (?P<data>)  |
| (?P=name)  | Matches     | (?=data) |
| (?#...)    | Comment     | (?#comment) |
| (?=...)    | positive lookahead assertion | (?=.com) |
| (?<=...)   | Positive lookbehind assertion | (?<=800-) |
| (?<!...)   | negative lookbehind assertion | (?<!192ª.168ª.) |
| (?(id/name)Y\|N)  |  Conditional match of regex Y if group with given id or name exists else N; \| N is optional | (?(1)y\|x)  |



# Alternation
The pipe symbol `|`, a vertical bar on your keyboard, indicates an alternation operation. It used to separate different regular expressions. For example, the following are some patterns that employ alternation, along with the strings they match:
| Regex Pattern | Strings Matched |
|---------------|-----------------|
| at\|home      | at, home        |
| r2d2\|c3po     | r2d2, c3po     |
| bat\|bet\|bit  | bat,bet,bit    |

With this one symbol, we have just increased the flexibility of our regular expressions, enabling the matching of more than just one string. Alternation is also sometimes called *union* or *logical OR*.


# Matching single character
| Pattern | Explanation| Mathed |
|---------|------------|------------|
| f.o  | Any character | fao, fqo, fxo... |
| .. | Any pair of characters | aa, ab, ac .,. xx |
| .end | Any character before the string end | |

The dot character is input as "\."
