# A note on regular expressions

Sometimes you might want to filter a list of lemmas with regular expression. A good practice for that is to try your matches out; either with interactive portals like [regexr.com](https://regexr.com/) or in Python itself with the `re` module and `re.match(pattern, string).group(0)`. If you obtain an output AND it matches what you expected, then you can use the pattern for your regex searches. For example, if I want a pattern that extracts the first three small-caps letters in a string, and all of them if the string is shorter, I could try this:

```python
import re
test_pattern = '[a-z]{,3}'
re.match(test_pattern, 'longstring').group(0) # returns 'lon'
re.match(test_pattern, 'so').group(0) # returns 'so'
re.match(test_pattern, 'aM').group(0) # returns 'a' because it stops with the first upper case
```

