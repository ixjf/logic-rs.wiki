* It must be possible to implement the truth tree method on the parser's result
* The result must be a high-level representation of the input
 
      pub struct StatementSet;
      pub struct Argument;

      impl StatementSet {
          pub fn is_consistent() -> bool {
              //
          }

          pub fn statements() -> Vec<Statement> {
              //
          }
      }

      impl Argument {
          pub fn premises() -> Vec<Statement> {
              //
          }

          pub fn conclusion() -> Vec<Statement> {
              //
          }

          pub fn is_valid() -> bool {
              // implements truth tree method
          }
      }

      pub type Name = String;

      pub type Degree = u64;

      pub enum Predicate {
          Relation(Name, Degree),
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
          SingularStatement(Box<Predicate>, SomeList<Term>), // Predicate is always a Relation of degree 1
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