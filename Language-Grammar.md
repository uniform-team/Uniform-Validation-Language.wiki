## Grammar Tree
![Grammar Tree](http://i68.tinypic.com/34q7d3m.png)

## Uniform Program
```javascript
//Uniform Program Grammar
	<variableDeclaration>
	<block>
	<block>
	//etc
```
* Consists of 1 or more Variable Declaration or Block

```javascript
//Uniform Program Example

@var1: "example variable";

carForm {
    valid: 
        subForm is valid or
        checkBox equals false;
}

subForm {
    valid: 
        make  is valid and 
        model is valid and 
        year  is valid;
    enabled:
        checkBox equals true;
}
```


## Variable Declaration
```javascript
//Variable Declaration Grammar
<variable>: <expression>; 
```
* A variable name begins with the __@__ and ends with __:__
* The only naming restriction is that the variable name cannot contain __:__
* After declaration, the variable name prefixed by the __@__ will be replaced by the evaluated right hand expression
* A _variable_ may be declared anywhere on its own line
* A _variable_ may be set to any operand
* The value of a _variable_ cannot be modified directly, although if set to an identifier can still be changed

Below is a non-abstracted example using the code structure above:
```javascript
//Variable Declaration Example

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

```

## Block
```javascript
//Block Grammar
<identifier> {
    <statements>
}
```
* A _block_ is the highest level component of Uniform code. 
* A _block_ determines the attributes of a particular Document Object Model element. 

Below is a non-abstracted example using the code structure above:
```javascript
//Block Example
myElement {
    valid: 1+3 equals 4;
    enabled: true; //true by default, even if omitted
    visible: true; //true by default, even if omitted
}
```
This code states the following:
* __myElement__ is __valid__ if the following condition is true
  * 1+3 equals 4
* __myElement__ is __enabled__ if the following condition is true
  * true
* __myElement__ is __visible__ if the following condition is true
  * true

Since 1+3 does indeed equal 4, the condition is evaluated to **true**, and so the valid tag of **myElement** is set to **true**. The enabled tag is set to **true** and the visible tag is also set to **true**.

## Identifier
* An _identifier_ refers to the name of an HTML input to be validated. 
* The only restriction to an identifier is that it must not be a key word in Uniform.

An _identifier_ is written in two places:

### 1. As the header of a block

* The statements within the block apply to the block header identifier. 
* The block header identifier stores the boolean expression of its tags: valid, enabled, and visible.

Using the same example in the block section above, the block header identifier is **myElement**. The tag **valid** is evaluated to true, and the following javascript expression will return true.

**$("[name='myElement']").ufm().valid()** 



### 2. As an operand in a statement
* The value of the _identifier_ is extracted and replaced at run time as a _state_.

For example:
```javascript
//Identifier Example
myElement {
    valid: otherElement equals true; 
    //otherElement evaluates to true, so myElement is also true
}

otherElement {
    valid: true;
}
```


## Statements
```javascript
//Statements Grammar
<statement>
...//any number of statement
<statement>
```
* Statements is one or more statement

## Statement
```javascript
//Statement Grammar
<tag>: <expression>;
```

* A _statement_ is used to validate or invalidate a particular _tag_ which is attached to the block _identifier_. 
* If multiple statements with the same _tag_ are written in the same _block_, the latter _statement_ will be taken, and any previous _statement_ with the same _tag_ will be overwritten.

```javascript
//Statement Example
valid: myElement equals true;
```

## Tag
```javascript
//Tag Grammar
valid | enabled | visible
```

* A _tag_ is a boolean value associated with the block header _identifier_
* There are currently three different _tag_ that are supported: valid, enabled, and visible
* The value of a _tag_ is defined by an expression
* The value of a _tag_ may be extracted in javascript by using the following code:
```javascript
$("#myElement").ufm().valid() //or .enabled() or .visible()
```

## Expession

The expression grammar looks complicated, but is this way to enforce order of operations and if the operator is a prefix, postfix, or infix operator and if the arity is unary or binary. The order of operations is represented more clearly by this table.

![Expression Priority Table](http://i64.tinypic.com/2ahhd75.png)

```javascript
//Expression Grammar
<expression>	->	<andOr>	
<andOr>		->	<not> <andOr_>

<andOr_>	->	and <not><andOr_>
		|	or <not><andOr_>
		|	Ø
		
		
<not>		->	not <not>
		|	<op>
		
<op>		->	<addSub> <op_>

<op_>		->	equals <addSub><addSub_>
		|	matches <addSub><addSub_>
		|	is <addSub><addSub_>
		|	< <addSub><addSub_>
		|	> <addSub><addSub_>
		|	<= <addSub><addSub_>
		|	>= <addSub><addSub_>
		|	Ø
		
<addSub>	->	<mulDivMod> <addSub_>

<addSub_>	->	 + <mulDivMod><addSub_>
		|	 - <mulDivMod><addSub_>
		|	Ø
		
		
<mulDivMod>	->	<exp6> <mulDivMod_>

<mulDivMod_>	->	* <neg><mulDivMod_>
		|	/ <neg><mulDivMod_>
		|	% <neg><mulDivMod_>
		|	Ø
		
<neg>		->	- <neg>
		|	<anyAll>
		
<anyAll> 	->	any <dot> 
		|	all <dot> 
		|	<dot>

<dot> 		->	<paren> <dot_>

<dot_>		->	. <identifier> ( <args> ) <dot_> 
		|	Ø

<args>		->	<expression> <args_>
		|	Ø

<args_>		->	, <expression> <args_>

<paren>		->	( <andOr> ) | <operand>

<operand>	->	<number> | <string> | <variable> | <selector> | <state> | true | false

<state> 	->	valid | string | number | enabled | visible | optional
```
* An _expression_ is always evaluated to true or false
* An _expression_ is written after the __:__ in a _variable declaration_ or after the __:__ in a _statement_
 

###
### Identifiers
### Operators
### Operands