# Grammar

The Imperium Language is going to have a declarative context-free grammar. This page was first published at the beginning of the project and should be updated as any updates are issued to the grammar. As such, the state of the grammar as seen here is the most up to date standard.

## Contents

1. [Alphabet](#alphabet)
2. [Grammar Primitives](#grammar-primitives)
3. [Imperium Statements](#imperium-statements)
4. [Imperium Executables](#imperium-executables)
5. [Imperium Libraries](#imperium-libraries)


## Alphabet

**Character** : *Letter* | *Digit* | *Whitespace* | *Delimiter* | *Symbol*

<a id="letter">

*Letter* : [a-zA-Z_-]

<a id="digit">

*Digit* : [0-9]

<a id="whitespace">

*Whitespace* : [\t\n\r ]

<a id="delimiter">

*Delimiter* : [\[\](){}<>"']

<a id="symbol">

*Symbol* : [!@#$%^&*+=/\\|?.,`~]


## Grammar Primitives

<a id="names">

*Names* :
- *[Name](#name)*, *Names* |
- *Name*

<a id="name">

*Name* :
- *[Letter](#letter)* *[NameCharacters](#namecharacters)* |
- *Letter*

<a id="namecharacters">

*NameCharacters* :
- *[NameCharacter](#namecharacter)* *NameCharacters*
- *NameCharacter*

<a id="namecharacter">

*NameCharacter* :
- *[Letter](#letter)*
- *[Digit](#digit)*

## Imperium Statements


## Imperium Executables

<a id="executable">

**Executable** :

- *[Imports](#imports)* *[MainFn](#mainfn)* |
- *MainFn*

<a id="imports">

*Imports* :
- *[Import](#import)* *Imports* |
- *Import*

<a id="import">

*Import* :
- import *[Name](#name)*; |
- import {*[Names](#names)*} from *Name*;

<a id="mainfn">

*MainFn* :
- int main(int argc, array\<string> argv) {
    *[Statements](#statements)*
}
- int main(int argc, array\<string> argv) {
    *[ReturnStatement](#returnstatement)*
}

## Imperium Libraries

**Library** :
library *Name*;