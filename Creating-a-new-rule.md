
## Contributing to the project

### Adding a new rule

#### Write tests
Write some failing unit tests.

#### Write your rule
Implement your new rule visitor in [Rules](./TSQLLINT_LIB/Rules) sample rule below.

```csharp
namespace TSQLLINT_LIB.Rules 
{
    public class SelectStarRule : TSqlFragmentVisitor, ISqlRule
    {
        public string RULE_NAME { get { return "select-star"; } }
        public string RULE_TEXT { get { return "Specify column names in SELECT"; } }
        public Action<string, string, TSqlFragment> ErrorCallback;
    
        public SelectStarRule(Action<string, string, TSqlFragment> errorCallback)
        {
            ErrorCallback = errorCallback;
        }
    
        public override void Visit(SelectStarExpression node)
        {
            ErrorCallback(RULE_NAME, RULE_TEXT, node);
        }
    }
}
```

#### Add rule to RuleVisitorBuilder
Add your new rule type to the RuleVisitors List in [RuleVisitorBuilder.cs](./TSQLLINT_LIB/Parser/RuleVisitorBuilder.cs).

```csharp
private readonly List<Type> RuleVisitors = new List<Type>()
{
    typeof(ConditionalBeginEndRule),
    typeof(DataCompressionOptionRule),
    typeof(DataTypeLengthRule),
    typeof(DisallowCursorRule),
    typeof(InformationSchemaRule),
    typeof(ObjectPropertyRule),
    typeof(PrintStatementRule),
    typeof(SchemaQualifyRule),
    typeof(SelectStarRule),
    typeof(SemicolonTerminationRule),
    typeof(SetAnsiNullsRule),
    typeof(SetNoCountRule),
    typeof(SetQuotedIdentifierRule),
    typeof(SetTransactionIsolationLevelRule),
    typeof(UpperLowerRule)
};
```

#### Add your rule name to the config file generator
Add your new rule name to the  [ConfigFileGenerator.cs](./TSQLLINT_LIB/Config/ConfigFileGenerator.cs).