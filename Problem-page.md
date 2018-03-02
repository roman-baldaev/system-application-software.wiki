Welcome to the system-application-software wiki!
## Problems
### Problem #1 (type of the nested class in the template class)
**Stack declaration:**

`template <typename Type> class Stack {`

`private:`

    `class Node;`
    `Node * _head;`

`public:`
    `Stack();`

    `void pushToStack(const Type &);`
    `Type popFromStack();`
    `int getStackDimension();`

    `~Stack();`
`};`

**Node declaration:**

`template <typename Type> class Stack<Type>::Node {`

`private:`

    `Type _value;`
    `Node * _nextInQueue;`

`public:`

    `Node(const Type& = 0);`
    `const Type getValue();`
    `void setNext(Node*);`
    `Node* getNext();`

`};`

Error in definition getNext():

`template <typename Type> typename Stack<Type>::Node * Stack <Type>::Node::getNext() {`

    `return _nextInQueue;`
`}`

_`error: ‘Node’ does not name a type`_
 _`template <typename Type> Node * Stack <Type>::Node::getNext() {`_

**Desicion:**

`template <typename Type> typename Stack<Type>::Node * Stack <Type>::Node::getNext() {`

    `return _nextInQueue;`
`}`