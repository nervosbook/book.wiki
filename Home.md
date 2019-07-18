## 写作原则

[[writing]]

## TOC

- Preface
- Introduction
  - [What Is Nervos?](what-is)
  - From Cypherpunk To Blockchain Money
  - Smart Contracts
  - Who Will Use Nervos?
  - What is A Public Blockchain?
  - The Idea Of Crypto Court
  - Getting Started On Nervos CKB
- How Nervos CKB Works
  - Overview
  - Making Transactions
  - Cell Model
  - Mining
  - How To Setup Rust Implementation
  - Interact with CKB
  - The CKB Network
  - The CKB Consensus
- The CKB VM
  - Overview
  - Scripting
  - Transaction Verification Flow
- Economics
  - How To Align The Interest Of All Parties
  - [Why NervosDao](dao)
  - [The CKB Coin](ckb-coin)
  - Mining Incentives
- Smart Contracts
  - Implement A Simple Layer2
  - Hello World

## Targeted Audience

- Programmers or people love tech who know nothing about Blockchain and want to learn
- people who want to learn Nervos DApp Dev


## Other Resources

There is a lot I can learn from bitcoinbook and ethereumbook: https://github.com/ethereumbook/ethereumbook/blob/develop/01what-is.asciidoc
- https://talk.nervos.org/t/first-class-asset/405
- try to imitate the style of 罗辑思维 , send each word and each concept to the audience's ears, and make the content as easy to digest as a cross talk.
- 关于全节点和存档节点
  - @janx 存档节点可能还需要一定程度的激励，有待研究
  - @happypeter CKB 的哲学是区分 history 和 state ，单独去控制 state explosion 。而这个哲学的前提应该是 history 能够得到妥善的存储。所以存档节点的激励问题恐怕是一个不能绕过的问题。
- https://talk.nervos.org/t/macos-ruby-sdk-ckb/399