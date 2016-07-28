## Grammar Tree
![Grammar Tree](http://i68.tinypic.com/34q7d3m.png)

## Variable Declaration
```javascript
//Variable Declaration
<variable>: <expression>; 
```
* A variable name begins with the __@__ and ends with __:__
* The only naming restriction is that the variable name cannot contain __:__
* After declaration, the variable name prefixed by the __@__ will be replaced by the evaluated right hand expression
* A variable may be declared anywhere on its own line
* A variable may be set to any operand
* The value of a variable cannot be modified directly, although if set to an identifier can still be changed

Example
```javascript
//Unabstracted Variable Declaration
@var1: otherElement;
@var2: 10*5;

element {
    valid: @var1 is valid; //evaluates to true
}

otherElement {
    valid: @var2 equals 50;
}

```

## Block
```javascript
//Uniform Block
<identifier> {
    <tag>: <statement>;
}
```
* A block is the highest level component of Uniform code. 
* A block determines the attributes of a particular Document Object Model element. 
* A Uniform program consists of one or more blocks. 

Below is a non-abstracted example using the code structure above:
```javascript
//Non-Abstracted Uniform Block
myElement {
    valid: 1+3 equals 4;
}
```
This code states the following:
* __myElement__ is __valid__ if the following condition is true
  * 1+3 equals 4

Since 1+3 does indeed equal 4, the condition is evaluated to **true**, and so the valid tag of **myElement** is set to **true**.

## Identifiers
Identifiers refer to the name of an HTML input to be validated. They are written in two places.
### As the header of a block

* The statements within the block apply to the block header identifier. 

Using the same example in the block section above, the block header identifier is **myElement**. The tag **valid** evaluated to true, and so **($("[name='myElement']").ufm().valid()** will return true.

### As an operand in a statement
* The value of the identifier is extracted and replaced at run time as a state.

For example
```
myElement {
    valid: otherElement equals true; //otherElement evaluates to true, so myElement is also true
}

otherElement {
    valid: true;
}
```


## Statement
A statement in Uniform must be a boolean expression. This is to say an expression that evaluates to either true or false. These statements are used to validate or invalidate a particular tag which is attached to the block identifier. 


## Tags
## Expessions
### Identifiers
### Operators
### Operands