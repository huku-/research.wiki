# Notes on *Inside the C++ object model*

Here is my list of notes on an excellent book written by a talented person,
Stanley B. Lippman. A great companion for a reverse engineer working on C++
reversing.

I know there's a ton of useful information in this book, however, if you think
an important point is missing from the following bullets, please let me know.


## Chapter 1

  * Page 17

    > The data members within a single access section are guaranteed within C++
    > to be laid out in the order of their declaration.

  * Page 18

    > Composition, rather than inheritance, is the only portable method of
    > combining C and C++ portions of a class (the conversion operator provides
    > a handy extraction method).

  * Page 18-19,29

    According to the author, the C++ programming model directly supports three
    programming paradigms.

    1. The *procedural model* as programmed in C (e.g. using character arrays
       and the family of *strxxx()* functions defined the standard C library.

    2. The *abstract data type (ADT) model* in which users of the abstraction
       are provided with a set of operations (the public interface), while the
       implementation remains hidden. The author presents the **String** class
       as a representative example of this paradigm.

    3. The *object-oriented (OO) model* in which a collection of related types
       are encapsulated through an abstract base class providing a common
       interface.

    4. On page 29, the author refers to the *object-based (OB) model* as a fourth
       programming paradigm. This paradigm refers to classes that provide a public
       interface and a private implementation, but do not support type extension.
       Results in faster (function invocations resolved at compile time) and more
       compact (no virtual mechanism overhead) design.

## Chapter 2

  * Page 33

    > A constructor is *trivial* if it is an implicitly declared default constructor.

    Each of the subsections in this chapter presents one of the four cases under
    which the implicit default constructor is considered trivial.

    1. **Member class object with default constructor** (Page 34)

       > If a class without any constructors contains a member object of a class
       > with a default constructor, the implicit default constructor of the
       > class is nontrivial and the compiler needs to synthesize a default
       > constructor for the containing class. This synthesis, however, takes
       > place only if the constructor actually needs to be invoked.

    2. **Base class with default constructor** (Page 37)

       > Similarly, if a class without any constructors is derived from a base
       > class containing a default constructor, the default constructor for the
       > derived class is considered nontrivial and so needs to be synthesized.
       > The synthesized default constructor of the derived class invokes the
       > default constructor of each of its immediate base classes in the order
       > of their declaration.

    3. **Class with a virtual function** (Page 37)

       > There are two additional cases in which a synthesized default constructor
       > is needed:
       >
       >   1. The class either declares (or inherits) a virtual function
       >
       >   2. The class is derived from an inheritance chain in which one or
       >      more base classes are virtual

       On page 38 the author states:

       > In classes that do not declare any constructors, the compiler synthesizes
       > a default constructor in order to correctly initialize the *vptr* of
       > each class object.

  * Page 40

    > Programmers new to C++ often have two common misunderstandings:
    >
    > 1. That a default constructor is synthesized for every class that does not
    >    define one
    >
    > 2. That the compiler-synthesized default constructor provides explicit
    >    default initializers for each data member declared within the class
    >
    > [...] neither of these is true.

  * Page 45

    Cases when bitwise copy semantics are not exhibited by a class:

    > 1. When the class contains a member object of a class for which a copy
    >    constructor exists (either explicitly declared by the class designer,
    >    [...] or synthesized by the compiler [...])
    >
    > 2. When the class is derived from a base class for which a copy constructor
    >    exists ([...] explicitly declared or synthesized)
    >
    > 3. When the class declares one or more virtual functions
    >
    > 4. When the class is derived from an inheritance chain in which one or
    >    more base classes are virtual

  * Page 56 mentions the *Named Return Value (NRV)* optimization which is too
    complex to be described here. Page 57 shows some interesting benchmarks when
    NRV is applied and when it's not.

  * Page 62

    > You *must* use the member initialization list in the following cases in
    > order for your program to compile:
    >
    > 1. When initializing a reference member
    >
    > 2. When initializing a const member
    >
    > 3. When invoking a base or member class constructor with a set of arguments

