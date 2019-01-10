* It must be possible to implement the truth tree method on the parser's result
* The result must be a high-level representation of the input

View of the public API: // Does not represent the current state of the language
 
      pub struct StatementSet;
      pub struct Argument;

      impl StatementSet {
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

      pub enum ParseResult {
          StatementSet(StatementSet),
          Argument(Argument)
      }
 
      pub struct Parser;

      impl Parser {
          pub fn result() -> ParseResult {
              ParseResult::StatementSet(StatementSet {})
          }
      }

      mod TruthTreeMethod {
          pub fn is_consistent(ss: ParseResult::StatementSet) -> bool { // not valid syntax?

          }

          pub fn is_valid(arg: ParseResult::Argument) -> bool {

          }
      }

The interpreter shall be divided into three components:
- SourceReader
- Lexer
- Parser

SourceReader must be able to:
- read Unicode characters one by one
- peek at, at the very least, the next character
- keep track of line/column

Lexer will:
- (following ABNF grammar) check for valid fundamental tokens (that is, that make up all the other expressions) and store them in a list along with line/column info

Parser will:
- (following ABNF grammar) read the lexer's result and check if those expressions match any rule