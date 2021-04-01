# Publications related to solc-verify

_Note that the Solidity language and solc-verify is also changing rapidly. For up-to-date information, always check out the readme on the appropriate branch of the repository._

## Papers and talks

- [FMBC 2020](https://fmbc.gitlab.io/2020/): **Formal Specification and Verification of Solidity Contracts with Events** [[PDF]](https://drops.dagstuhl.de/opus/volltexte/2020/13415/pdf/OASIcs-FMBC-2020-2.pdf) [[Talk]](https://youtu.be/NNytwVBZ1no)  
  _Extending the specification and verification capabilities to reason about contracts with events._
- [Solidity Summit 2020](solidity-summit.ethereum.org/): **solc-verify, a source-level formal verification tool for Solidity smart contracts** [[Talk]](https://www.youtube.com/watch?v=1q2gSm3NuQA) [[Demo]](https://github.com/hajduakos/solidity-summit-demo)  
  _A developer-oriented demo and talk on the usage of the tool._
- [ESOP 2020](https://www.etaps.org/2020/esop): **SMT-Friendly Formalization of the Solidity Memory Model** [[PDF]](https://arxiv.org/abs/2001.03256) [[Talk]](https://doi.org/10.26226/morressier.604907f41a80aac83ca25d57) [[Tests]](https://github.com/dddejan/solidity-semantics-tests)  
  _Formalization of reference types (e.g., arrays, mappings, structs) and the memory model (storage and memory data locations)._
  - Also presented at [SMT 2020](http://smt-workshop.cs.uiowa.edu/2020/) [[Talk]](https://youtu.be/B3ML9vGituk?t=626)
  - Also presented at [WoSCA 2020](https://conf.researchr.org/track/issta-2020/issta-2020-wosca) [[Talk]](https://youtu.be/-ojRvTrFfqU?t=1900)
- [VSTTE 2019](https://sri-csl.github.io/VSTTE19/): **solc-verify: A Modular Verifier for Solidity Smart Contracts** [[PDF]](https://arxiv.org/abs/1907.04262)  
  _An overview of the modular verification approach including the specification annotations and the translation to Boogie._
  - An extended version can be found in Chapter 3 of the PhD dissertation of Ákos Hajdu [[PDF]](https://repozitorium.omikk.bme.hu/bitstream/handle/10890/13523/ertekezes.pdf)

## Citation

To cite solc-verify (as a tool), please use
```
@incollection{solcverify,
    author     = {Hajdu, {\'A}kos and Jovanovi{\'c}, Dejan},
    title      = {solc-verify: A Modular Verifier for {S}olidity Smart Contracts},
    year       = {2020},
    booktitle  = {Verified Software. Theories, Tools, and Experiments},
    series     = {Lecture Notes in Computer Science},
    volume     = {12301},
    publisher  = {Springer},
    editor     = {Chakraborty, Supratik and Navas, Jorge A.},
    pages      = {161-179},
    isbn       = {978-3-030-41600-3},
    doi        = {10.1007/978-3-030-41600-3_11},
}
```