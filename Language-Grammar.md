## Grammar Tree
![Grammar Tree](http://i68.tinypic.com/34q7d3m.png)

## Lexical Components
* Identifier
* Tag
* Operator
* Number
* String
* Regex

## Uniform File
* Consists of 1 or more Statement or Block
* Can be completely empty

#### Grammar
```javascript
<file> -> <blockOrStatement> <blockOrStatements> | EMPTY
```
#### Example
```javascript
@exampleVar: /"."/; //statement (Variable Declaration)

valid: @example.valid; //statement (Valid Statement)

@example { //block (Variable Block)
    valid: nestedElt.valid;
    nestedElt {
        valid: true;
    }
}
```

## Statement
* A statement defines a variable or tag with an expression.
* A tag statement within the outer most scope of the program is attached to the root element.
#### Grammar
```javascript
<statement> -> <variable> | <tag> : <expression>
```
#### Example
```javascript
//Variable Declaration
@exampleVar: true;

//Root Tag Statement
valid: @exampleVar;
```

### Block
* A block comprises of two elements, a header and a body. 
* The header is a variable or an identifier. 
* The body contains information that can be recalled by the header with dot notation. 
* The block's body consists of nested blocks or statements. 
* Nested variables are contained within a local scope.
* Blocks in Uniform are similar to creating objects in JavaScript.

#### Grammar
```javascript
<block> -> <identifier> | <variable> { <blockOrStatements> }
```

#### Example
```javascript

valid: testElt.valid and @nestedBlock;

//block header
@header {
    //body
    @nestedBlock {
        valid: true;
        @value: 10;
    }
   @nestedVar: 10;
   return: @nestedBlock.valid;
}

testElt {
    valid: 10 equals @header.@nestedVar;
}
```

### Variable
* A variable name begins with the '@' and ends with ':' 
* The only naming restriction is that the variable name cannot contain ':' 
* The value of a variable cannot be modified directly, although if set to an identifier can still be changed
* Variable names can be resued within the same file provided they are within different scopes. 
* If a variable name is resued, a warning will be triggered and the original variable will be overwritten.

#### Grammar
```javascript
<variable> -> @ <identifier> :
```
#### Example
```javascript
//Declaration for var1
@var1: otherElement;

//Declaration for var2
@var2: 10*5;

element {
    valid: @var1 is valid; //evaluates to true
}

otherElement {
    valid: @var2 equals 50; //evaluates to 10*5 equals 50 -> true
}

@!@#$%^*: "You probably shouldn't name your var this"; 
```
### Tag
* There are currently five different tag that are supported: valid, enabled, visible, selector, and return
* The value of a tag is defined by an expression
* The value of a tag may be extracted in javascript by using the following code:

```javascript
    $("[name='myElement']").ufm().valid(); //or any other tag name other than valid
```

Descriptions of each tag can be found here:
#### Grammar
```javascript
    <tag> -> valid | enabled | visible | return | selector
```
#### Example
```javascript
    valid: @block
    @block {
        return: true;
        visible: false;
        enabled: false;
        valid: false;
        selector: $("#form");
    }
```

### Identifier
* An _identifier_ refers to the name of an HTML input to be validated. 
* The only restriction to an identifier is that it must not be a key word in Uniform.

An _identifier_ is written in two places:

#### 1. As the header of a block

* The statements within the block apply to the block header identifier. 
* The block header identifier stores the boolean expression of its tags: valid, enabled, and visible.

Using the same example in the block section above, the block header identifier is **myElement**. The tag **valid** is evaluated to true, and the following javascript expression will return true.

**$("[name='myElement']").ufm().valid()** 



#### 2. As an operand in a statement
* The value of the _identifier_ is extracted and replaced at run time as a _state_.

#### Grammar
#### Example
```javascript
//Identifier Example
valid: myElement;

myElement {
    return: otherElement equals true; 
    //otherElement evaluates to true, so myElement is also true
}

otherElement {
    valid: true;
}
```
### Expression
The expression grammar looks complicated, but is this way to enforce order of operations and if the operator is a prefix, postfix, or infix operator and if the arity is unary or binary. The order of operations is represented more clearly by this table.
![Expression Priority Table](http://i64.tinypic.com/2ahhd75.png)
#### Grammar
```javascript
//Expression Grammar
<expression>    ->  <andOr> 
<andOr>     ->  <not> <andOr_>

<andOr_>    ->  and <not><andOr_>
        |   or <not><andOr_>
        |   Ø


<not>       ->  not <not>
        |   <op>

<op>        ->  <addSub> <op_>

<op_>       ->  equals <addSub><addSub_>
        |   matches <addSub><addSub_>
        |   is <addSub><addSub_>
        |   < <addSub><addSub_>
        |   > <addSub><addSub_>
        |   <= <addSub><addSub_>
        |   >= <addSub><addSub_>
        |   Ø

<addSub>    ->  <mulDivMod> <addSub_>

<addSub_>   ->   + <mulDivMod><addSub_>
        |    - <mulDivMod><addSub_>
        |   Ø


<mulDivMod> ->  <exp6> <mulDivMod_>

<mulDivMod_>    ->  * <neg><mulDivMod_>
        |   / <neg><mulDivMod_>
        |   % <neg><mulDivMod_>
        |   Ø

<neg>       ->  - <neg>
        |   <anyAll>

<anyAll>    ->  any <dot> 
        |   all <dot> 
        |   <dot>

<dot>       ->  <paren> <dot_>

<dot_>      ->  . <identifier> ( <args> ) <dot_> 
        |   Ø

<args>      ->  <expression> <args_>
        |   Ø

<args_>     ->  , <expression> <args_>

<paren>     ->  ( <andOr> ) | <operand>

<operand>   ->  <number> | <string> | <variable> | <selector> | <state> | true | false

<state>     ->  valid | string | number | enabled | visible | optional
```



