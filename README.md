# Tender Intelligence

**Agasthya Ganesh G · AI engineering portfolio**

I developed an application to help people find relevant procurement opportunities and review tender documents. This page illustrates the problem using a fictional example. It contains no employer source code, internal documents or production data.

## A promising match still needs evidence

Imagine a supplier searching for school furniture contracts. A notice asks for classroom desks, which the supplier sells. The notice also requires evidence of a previous delivery of at least 200 desks under a single contract.

The supplier has two invoices for 120 desks each. Should the reviewer mark the requirement as met?

| Review question | Example finding |
| --- | --- |
| Does the product match? | Yes. Both invoices cover classroom desks. |
| Does the quantity meet the threshold? | The total is 240 desks, but the rule applies to one contract. |
| What is missing? | Evidence that the two invoices belong to the same contract. |
| What should the reviewer do next? | Check the purchase order references and the original tender clause. |

## Why this matters for AI engineering

An answer like “240 exceeds 200” gets the arithmetic right and misses the contract condition. In this example, a useful document review would preserve the phrase **under a single contract**, point to the relevant evidence and leave eligibility unresolved until a reviewer checks the references.

## How I would test this example

| Fictional input | Expected finding |
| --- | --- |
| One qualifying contract for 240 desks | Quantity requirement met |
| Two separate contracts for 120 desks each | Quantity requirement unmet |
| Two invoices with no contract references | Insufficient evidence |

These examples illustrate how to assess a document review answer. They are not production test results.

[View my GitHub profile](https://github.com/Agasthya-Ganesh) · [Connect on LinkedIn](https://www.linkedin.com/in/agasthya-ganesh-g-2aa8492b5/)
