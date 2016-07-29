## Grammar Tree
![Grammar Tree](http://i68.tinypic.com/34q7d3m.png)

## Uniform Program
```javascript
//Uniform Program
	<variableDeclaration>
	<block>
	<block>
	//etc
```
* Consists of 1 or more Variable Declaration or Block


## Variable Declaration
```javascript
//Variable Declaration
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
//Variable Declaration 1
@var1: otherElement;

//Variable Declaration 2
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
//Uniform Block
<identifier> {
    <statements>
}
```
* A _block_ is the highest level component of Uniform code. 
* A _block_ determines the attributes of a particular Document Object Model element. 

Below is a non-abstracted example using the code structure above:
```javascript
//Non-Abstracted Uniform Block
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
An _identifier_ refer to the name of an HTML input to be validated. They are written in two places.
### 1. As the header of a block

* The statements within the block apply to the block header identifier. 
* The block header identifier stores the boolean expression of its tags: valid, enabled, and visible.

Using the same example in the block section above, the block header identifier is **myElement**. The tag **valid** is evaluated to true, and the following javascript expression will return true.

**$("[name='myElement']").ufm().valid()** 



### 2. As an operand in a statement
* The value of the _identifier_ is extracted and replaced at run time as a _state_.

For example:
```javascript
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
//one or more statements
<statement>
...
<statement>
```
* Statements is one or more statement

## Statement
```javascript

```

* A statement in Uniform must be a boolean expression (true or false)
* A Statement is used to validate or invalidate a particular tag which is attached to the block identifier. 
* A statement is written directly following a __tag__


## Tags
## Expessions
### Identifiers
### Operators
### Operands