#  Primitive recursion
Support primitive recursion for contracts. This will make it easy to write complicated contracts that are easy to read and inspect while not sacrificing to termination property (non-turing completeness) of the language.
For example the Fixed Floating Interest Rate Swap contract looks like this
```
translate(seconds(10), both(
  both(
    scale(10, max(0, 200 * (4 - obs(int, intObs, RATE))) / 100, transfer(USDEX, account_0, account_1)),
    scale(10, max(0, 200 * (obs(int, intObs, RATE)) - 4) / 100, transfer(USDEX, account_1, account_0))
  ),
  translate(seconds(10), both(
    both(
      scale(10, max(0, 200 * (4 - obs(int, intObs, RATE))) / 100, transfer(USDEX, account_0, account_1)),
      scale(10, max(0, 200 * (obs(int, intObs, RATE)) - 4) / 100, transfer(USDEX, account_1, account_0))
    ),
    translate(seconds(10), both(
      both(
        scale(10, max(0, 200 * (4 - obs(int, intObs, RATE))) / 100, transfer(USDEX, account_0, account_1)),
        scale(10, max(0, 200 * (obs(int, intObs, RATE)) - 4) / 100, transfer(USDEX, account_1, account_0))
      ),
      translate(seconds(10), both(
        both(
          scale(10, max(0, 200 * (4 - obs(int, intObs, RATE))) / 100, transfer(USDEX, account_0, account_1)),
          scale(10, max(0, 200 * (obs(int, intObs, RATE)) - 4) / 100, transfer(USDEX, account_1, account_0))
        ),
        zero
      ))
    ))
  ))
))
```

with primitive recursion it should look like this
```
rec(zero,  
\n c ->  translate(seconds(10), both(
  both(
    scale(10, max(0, 200 * (4 - obs(int, intObs, RATE))) / 100, transfer(USDEX, account_0, account_1)),
    scale(10, max(0, 200 * (obs(int, intObs, RATE)) - 4) / 100, transfer(USDEX, account_1, account_0))
  ),
  c
)), 
4)
```
# namespaces and module system for more modular syntax

## Support for variables
```
  let x:= scale(10, 10, transfer(USDEX, account_0, account_1))
  let y:= scale(2, 2, transfer(ETH, account_1, account_0))
  let z:= both(x,y)
```
##  Module system
 * Better organisation of contracts into modules.
 * Reusability: no need to rewrite contracts (import the right module)
 
## Lira ecosystem (Package manager)
  create an eco system to support Lira developers, complete with a package manager, more thorough documentation.

## In browser compilation for Lira
 Currently we are investigating writing an in-browser compiler for Lira written in Elm programming language.

## User friendly in-browser GUI for Lira
  with modular syntax one can create an easy to use graphical user interface for Lira. Where contracts can be combined in various ways by drag-and-drop and contract parameters can be specified by an easy to use html/javascript interface.

## Lira simulator
The idea of a Lira simulator is to inform the user about the possible scenarios of a contract execution prior to compilation and deployment.
1. When running the simulator the user will get a list of parties involved in the contract to which he will assign balances.
2. Then the contract will execute up to the first observable. At that point it will prompt the user to supply a value of the observable.
3. repeat point 2 until the contract is fully executed and display a list of final balances.

## Formal verification 
The core of Lira has been formally verified (see Bahr et al). However, the current implementation has diverged (albeit in a minor fashion) from the verified core. This in addition to the new planned feature will require some work towards fully verified Lira.

## DAO
Investigate interaction between DAO and Lira (@Johannes: I don't have any solid ideas here, I believe it's an important topic but I think I don't understand the topic enough. Perhaps you can add something here). 
