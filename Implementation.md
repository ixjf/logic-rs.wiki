* It must be possible to implement the truth tree method on the parser's result
* The result must be a high-level representation of the input

View of the public API: // Does not represent the current state of the language
 
      pub struct StatementSet;
      pub struct Argument;

      impl StatementSet {
          pub fn is_consistent() -> bool {
              // defined in a separate trait?
          }

          pub fn statements() -> Vec<Statement> {
              //
          }
      }

      impl Argument {
          pub fn premises() -> Vec<Statement> {
              //
          }

          pub fn conclusion() -> Statement {
              //
          }

          pub fn is_valid() -> bool {
              // implements truth tree method
              // defined in a separate trait?
          }
      }

      pub type Name = String;

      pub type Degree = u64;

      pub enum Predicate {
          Relation(Name, Degree, Option<Vec<Term>>), // may have terms bound to it (singular terms & variables, or just variables, or nothing at all) if used in quantifier statement
          Conjunction(Box<Predicate>, Box<Predicate>),
          Negation(Box<Predicate>),
          Disjunction(Box<Predicate>, Box<Predicate>),
          Conditional(Box<Predicate>, Box<Predicate>)
      }

      pub enum Term {
          SingularTerm(Name),
          Variable(Name)
      }

      pub enum Statement {
          Simple(Name),
          SingularStatement(Box<Predicate>, Vec<Term>), // Predicate is always a Relation of degree 1
          ExistentialQuantifier(Option<Term>, Box<Predicate>), // Term is always a variable
          UniversalQuantifier(Option<Term>, Box<Predicate>), // Term is always a Variable
          LogicalConjunction(Box<Statement>, Box<Statement>),
          LogicalNegation(Box<Statement>),
          LogicalDisjunction(Box<Statement>, Box<Statement>),
          LogicalConditional(Box<Statement>)
      }

      pub enum InputKind {
          StatementSet(StatementSet),
          Argument(Argument)
      }
 
      pub struct Parser;

      impl Parser {
          pub fn result() -> InputKind {
              InputKind::StatementSet(StatementSet {})
          }
      }

The parser shall be divided into three components:
- ParserInputCursor
- Lexer
- Parser

ParserInputCursor must be able to:
- read Unicode characters one by one
- peek at, at the very least, the next character
- keep track of line/column

Lexer will:
- (following ABNF grammar) check for valid tokens and store them in a list

Parser will:
- (following ABNF grammar) read the lexer's result and check the actual syntax, creating the AST meanwhile