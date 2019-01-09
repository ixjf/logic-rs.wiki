- Relational Predicate Logic builds upon Property Predicate Logic, and that in turn builds upon Propositional Logic, without backwards incompatibility other than a few minor conventions, hence the parser should drop those to be compatible with all three types of logic.

- Grammar, terminology, and semantics all come from the book "Meaning and Argument: An Introduction To Logic Through Language", with the exception of a few conventions, but it is made clear throughout this page which ones these are. I try to introduce as little new grammar or terminology to the book as possible, but there are certain fundamental terms behind what is explained that are not so well-defined or obvious to the reader; most of what I added (tokens, types, terms, well-formed formulas) is likely less 'general' than what someone more knowledgeable of logic might come up with (and maybe even flat-out wrong!), but it does the job (they're internal to the language). Semantics are not discussed here since they are not modified from this book and are not specific to it either. Unicode tokens, like the book uses, are accepted.

##
Here are listed all the rules adopted from the book that are necessary to write the interpreter and write valid RPL formulas. The development ABNF grammar can be found [here](../blob/master/GRAMMAR.abnf). The simplified ABNF grammar can be found [here](../blob/master/GRAMMAR-simplified.abnf) (this page is up-to-date with commit: xxx).

## Interpreter-specific Grammar
1. White spaces are allowed between any well-formed formula (!!!!!!! is it so?).

2. A statement set is delimited by curly brackets: '{' and '}'. Between each bracket, there can be one or more statements separated by a comma ','.

3. An argument is composed of one or more premises (a statement), each separated from the other by a comma ',', and a conclusion (also a statement), indicated by the token '.:.' (dot colon dot). The conclusion must follow after the premises. There is no comma between the last premise and the conclusion.

4. Input can only be one instance of either a statement set or an argument.

## Propositional Logic Grammar
The following four rules are based off the book but not fully from it:
1. A token is any occurrence of a type.

2. A type is any instantiation of a well-formed expression.

3. A well-formed expression is any character or string of characters with a well-defined meaning, e.g. a statement or a connective.

4. The instantiation of a symbol is itself.
##
5. Groupers are used to specify precedence/scope. They are symbolized by the tokens '(' (opening) and ')' (closing), and a well-formed formula sits in between them. Groupers are optional whenever it is not specified that groupers are required.

6. A simple statement is a kind of statement which is symbolized by a single capital block letter from the alphabet ('A', 'B', 'C', 'D' ... 'Z'), with the option of adding a subscript to them, as in 'A<sub>1</sub>', 'A<sub>2</sub>',...,'A<sub>n</sub>' (only positive integers are allowed as subscripts; leading zeros are not allowed). Each different combination of letter/subscript is an instantiation of a simple statement. If multiple tokens of the same combination appear, it is assumed that it is meant to be the same type.

7. A logical conjunction is a kind of statement which is symbolized by the connective '&' (the ampersand). It takes two conjuncts, one on each side of the symbol, which must both be statements. That is, if α and β are statements, then so is '(α & β)'.

8. A logical negation is a kind of statement which is symbolized by the connective '~' (the tilde). It takes one conjunct, at the right of the symbol, which must be a statement. That is, if α is a statement, then so is '~α'.

9. A logical disjunction is a kind of statement which is symbolized by the connective '∨' (the vel; kind of incorrectly called wedge throughout the book?). It takes two conjuncts, one on each side of the symbol, which must both be statements. That is, if α and β are statements, then so is '(α ∨ β)'.

10. A logical conditional is a kind of statement which is symbolized by the connective '⊃' (the horseshoe). It takes two conjuncts, one on each side of the symbol, which must both be statements. That is, if α and β are statements, then so is '(α ⊃ β)'.

11. A statement can have only one main connective (a main connective is such connective that has the widest scope in the statement; connectives are the tokens of symbols that represent each complex statement). An exception for the need to use groupers is made in the book for statements that consist purely of logical conjunctions or purely of logical disjunctions, since no ambiguity is introduced, however, I'll not relax this rule here for simplicity sake. 
Hence, parentheses are mandatory around PL complex statements (except logical negations). There is no reason to allow parentheses to be omitted if in pretty much all cases it results in ambiguity.

12. Only logical conjunctions, logical disjunctions, logical negations, and logical conditionals are complex statements.

13. Only simple and complex statements are well-formed formulas.

## Property Predicate Logic Grammar (all rules of PL apply except where explicitly said otherwise)
1. A singular term is symbolized by a single lower case letter from the alphabet ('a', 'b', 'c',...,'w'). As with statement letters (the symbolization of a simple statement), singular terms can be subscripted as well, as in 'a<sub>1</sub>'. 'x', 'y', and 'z' are reserved for use as variables in RPL. Each different combination of letter/subscript is an instantiation of a simple statement. If multiple tokens of the same combination appear, it is assumed that it is meant to be the same type.

2. Singular terms are terms.

3. Property predicates are symbolized by capital letters superscripted with the numeral '1' (the degree of the predicate), as in 'A<sup>1</sup>', 'B<sup>1</sup>', 'C<sup>1</sup>',...,'Z<sup>1</sup>'. These can also be subscripted, as in 'A<sub>1</sub><sup>1</sup>', 'A<sub>2</sub><sup>1</sup>', 'B<sub>n</sub><sup>1</sup>'. Each different combination of letter/subscript with degree one is an instantiation of a property predicate. If multiple tokens of the same combination appear, it is assumed that it is meant to be the same type.

4. Property predicates can be followed by a single token of a singular term type, without any spaces between them, as in 'A<sup>1</sup>b', where 'A<sup>1</sup>' is a property predicate and 'b' is a token of a singular term type, forming singular subject-predicate statements.

5. Singular subject-predicate statements are a kind of simple statement.

6. Predicates can be either simple or compound. A simple predicate is simply a property predicate. A compound predicate is composed of property predicates joined together by one or more of the four connectives from PL: '&', '~', '∨', and '⊃', as in '(P<sup>1</sup> & M<sup>1</sup>)'. Because the four connectives from PL only worked with statements, it begs for 5. Parentheses are mandatory around compound predicates. There is no reason to allow parentheses to be omitted if it results in ambiguity.

7. Both simple predicates with terms attached and compound predicates are well-formed formulas.

8. When any one of the four connectives from PL ('&', '~', '∨', and '⊃') are used in the case specified in 4. (forming a compound predicate), the resulting expression is not a statement but a predicate, and hence, holds no truth-value. The meaning of the connective holds only when considered in a quantifier statement.

9. An existential quantifier statement is symbolized by the symbol '∃' (backwards 'E'), followed by a predicate, either simple or compound.

10. An universal quantifier statement is symbolized by the symbol '∀' (upside-down 'A'), followed by a predicate, either simple or compound.

## Rules of Relational Predicate Logic (all rules of PPL apply)
1. Simple predicates are extended to two-place, three-place, etc. predicates. Predicates are renamed to 'relations' (although the name 'predicate' also stands), as they assert that a relationship holds between n relata. The degree of the predicate is n, the number of relata, hence relations are symbolized as 'A<sup>n</sup><...>', 'B<sup>n</sup><...>', and so on, where <...> are singular terms and/or variables. Any other rule that applies to property predicates also applies to relations. It follows that if predicate 'A<sup>1</sup>' appears in one statement, 'A<sup>2</sup>' cannot appear anywhere else, since 'A' either is an instantiation of a predicate of degree one, or an instantiation of a predicate of degree two.

2. The order in which the tokens of singular term types appear in predicates is always interpreted from left-to-right.

3. A variable is symbolized by a single lower case letter from 'x' to 'z', and can be subscripted as well, in Unicode as 'x<sub>1</sub>', 'y<sub>2</sub>', etc., and in ASCII as 'x1', 'y2'. They can only appear in quantifier statements.

The following three rules cannot be enforced via the ABNF grammar.

4. In a quantifier statement, a predicate can bind to both singular terms and to variables. It can bind only to variables, and it can bind to both variables and singular terms simultaneously, although it cannot bind only to singular terms or to nothing at all as 5. and 6. will explain.

5. When a variable is bound to a quantifier, implicit binding to a predicate does not occur, i.e. if 'P<sup>1</sup>' is a predicate of degree one, '(∀x)(P<sup>1</sup>)' is an ill-formed formula. In this example, it may make sense to assume that the variable should bind to the predicate, however, were this predicate to be of degree two or higher, questions would be raised (should the variable bind to the predicate or is it a mistake? in which position should the variable bind?), so the parser should not attempt to do this.

6. (In a quantifier statement, predicates which do not bind to variables are not allowed, i.e. something like '(∀x)(P<sup>1</sup>a)' is not allowed because 'P<sup>1</sup>a' is a statement, not a predicate. Since a predicate cannot be composed of statements, it is invalid syntax to use such as the subject for a quantifier.) <- This follows from the other rules, I just wanted to make it explicit.

This is the syntax for RPL for now.