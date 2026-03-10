* What is funding
* Role of funding in a bank
* Pre - post crisis
* FVA
* FVA Desk
* FVA Valuation ?
  
```dot
strict digraph G {
    rankdir=LR;
    node [shape=box]
    Asset_Unit->Borrowing_customer
    Lending_Customer->Liability_Unit
    Treasury -> Asset_Unit
    Liability_Unit->Treasury
    Borrowing -> Treasury 
    Treasury->Investment
}
```

```dot
digraph G {
A->B
}
```