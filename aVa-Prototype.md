# aVa Prototype

### Roadmap Overview

**Milestone 1** (half-way point,  weeks 2-3)

1. Develop a prototype of the dNFT module: Create a dynamic NFT that will change depending on changing metadata (support ICRC-7 and DIP20).

2. Frontend and backend for uploading links to electronic documents and forming a NFT based on it.

**Milestone 2** (final deliverable, weeks 4-5)

1. Develop a prototype of the verification system: Create a prototype of a system that allows users to receive a link to a verified document with an attached link to the author's dynamic NFT. 
2. Development of a reputation system prototype: Development of a prototype system that allows users to log in, view a list of documents and their authors, and increase/decrease the reputation of the author of each document.
3. Use cases: 
     - user authorization; 
     - uploading a link to a document; 
     - creating a document's NFT; 
     - creating a document's author's dNFT; 
     - changing the reputation of a document's author. 

## Reputation accounts and Balance

### Accounts

Every user has account with his principal's name from Internet Identity

### Subaccounts

1. "null" subaccount will be use as shared token wallet;
2. #1 subaccount is incenitive subaccount;
3. other subaccounts are branch ids.

### Branches

Branch is an area of knowledge or interest, such as "IT" or "Math". Every branch has text name and id.

#### Nesting of branches

Coming soon.

### Balance

Reputation balance is a sum of all subaccount balances exclude "0" and "1" subaccounts.

## Experts 

Any user with a branch balance above 5 is called an expert in this branch.

## Shared Reputation

Each expert will receive some tokens to the "0" subaccount every day. We call this "shared tokens" or "shared reputation".

Shared reputation does not appear on the user's balance and is only used to react to the work of other members.

When an expert marks a work as professional ("gives it a like"), he/she initiates a series of operations:
- 1 token is burned from the balance of his "0" subaccount;
- 1 reputation token is added to the author's subaccount for the first document tag ("branch of knowledge");
- a certain number of tokens is added to the expert's "1" subaccount ("incentive subaccount").

## Incentive Reputation

Subaccount "1" is a storage space for motivation tokens. They have special functions, such as reputation burn insurance, etc.

## Canisters

<code>
`{`
  `"ledger": {`
    `"ic": "oeuak-faaaa-aaaan-qedpa-cai"`
  `},`
  `"rep": {`
    `"ic": "lyp2p-oiaaa-aaaan-qedqq-cai"`
  `},`
  `"rep_token": {`
    `"ic": "odvg6-iyaaa-aaaan-qedpq-cai"`
  `},`
  `"ver_ii_backend": {`
    `"ic": "lrmrt-yaaaa-aaaan-qedra-cai"`
  `},`
  `"ver_ii_frontend": {`
    `"ic": "ksayv-myaaa-aaaan-qedxq-cai"`
  `}`
`}`
</code>

#### deps:

<code>
`{`
  `"canisters": {`
    `"mzjoc-wiaaa-aaaan-qedaq-cai": {`
      `"name": "doctoken",`
      `"wasm_hash": "0545a9ff2015bb7c2633353438ebcc93f0d1bb1e6f0d281dcd7904b844fbeb61",`
      `"init_guide": "aVa doctoken prototype.",`
      `"candid_args": "(principal)",`
      `"gzip": false`
    `},`
    `"mmo7p-xaaaa-aaaan-qedda-cai": {`
      `"name": "dnft",`
      `"wasm_hash": "248493ab8347046059f485ed16bfdd9134ca6b8747b40242c176037c39a7c637",`
      `"init_guide": "aVa dNFT prototype. Type any url for creating dNFT with it",`
      `"candid_args": "(principal)",`
      `"gzip": false`
    `}`
  `}`
`}`
</code>

### Repositories

1. [Doctoken (DIP721 and ICRC-7)](https://github.com/ava-vs/ava-immutable/tree/demo)
2. [Dynamic NFT (DIP721)](https://github.com/ava-vs/dNFT/tree/master)
3. [Verification (Reputation + Reputation tokens + Ledger (ICRC-1) + Verification (Controller + Doctoken and dNFT integration)}](https://github.com/ava-vs/verification/tree/deps)
