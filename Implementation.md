* It must be possible to implement the truth tree method on the parser's result
* The result must be a high-level representation of the input

       pub struct StatementSet;
       pub struct Argument;

       impl StatementSet {
           pub fn is_consistent() -> bool {
        
           }
    
           pub fn statements() -> SomeList<Statement> {
    
           }
       }

       impl Argument {
           pub fn premises() -> SomeList<Statement> {
    
           }

           pub fn conclusion() -> SomeList<Statement> {

           }

           pub fn is_valid() -> bool {
               // implements truth tree method
           }
       }

       pub type Name = String;

       pub type Degree = u64;

       pub enum Predicate {
           Simple(Name, Degree, List<Name>),
           Conjunction(Tuple<Name, Name>, )
       }

       pub enum Statement {
           Simple { name: Name },
           SingularStatement { predicate: Predicate, terms: SomeList<SingularTerm> },
           LogicalConjunction(Statement, Statement),
           LogicalNegation(Statement),
           LogicalDisjunction(Statement, Statement),
           LogicalConditional(Statement)
       }

       pub enum InputKind {
           StatementSet(StatementSet),
           Argument(Argument)
       }

       impl Parser {
           pub fn result() -> InputKind {
        
           }
       }