Just use a ready-made parser. Stop wasting time.

# What do I want out of the parser?
- As close to the ABNF grammar as possible
- Easy to modify
- Efficient

# What are my choices?
- Recursive descent parser:
    - A **predictive** recursive descent parser _might_ work, and it's probably the easiest to implement, but it would require me to read tokens and progressively call procedure functions until I find a match. Downside is that it's probably harder to maintain should the language change, since the grammar is not declared clearly. It would also require backtracking (maybe peek_forward()/peek_back() return clone iterators that take the original data instead? might make it easier for readability and time it takes to write)
    - A **non-predictive** recursive descent parser wouldn't even work - there's too much ambiguity in the language
    - A recursive descent parser will require a non-left recursive grammar, which means added complexity to that grammar.

- A sort of shift/reduce parser - what I call 'best match parser' - a table-driven top-down parser, i.e. grammar is hard-coded into the parser via a table, then the parser reads tokens and tries to match expressions to one of the grammar rules. With the best match, it can check if it's a valid expression or not:
    - It _might_ be somewhat more complex, but it'd be way easier to maintain by separating the parsing algorithm from the grammar
    - Likely not as efficient as a recursive descent parser, but also likely the difference is negligible. It has to try to match every rule on the first token, but from there, possible matches are few.

- Writing an on-the-fly parser generator that takes rules from either BNF or hard-coded rules in the code. (parsing BNF is probably a waste of time) - a recursive descent parser that does backtracking should be good enough (basically, knowing the production rules, it can test each rule individually, backtracking when a rule doesn't match, and nesting rule matching simply. Plus, it makes changing the grammar very easy.