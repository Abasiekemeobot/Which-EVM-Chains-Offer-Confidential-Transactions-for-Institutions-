# Which-EVM-Chains-Offer-Confidential-Transactions-for-Institutions-
An independent technical comparison of confidential EVM infrastructure, examining Rayls Enygma, ZKsync Prividium, Oasis Sapphire and Zama FHEVM, supported by a real Rayls Enygma Public Testnet shielded-payment investigation.


## Which EVM Chains Offer Confidential Transactions for Institutions?

Banks cannot put every transaction on a public blockchain. Customer balances, payment amounts and business relationships may be exposed, even when the network offers strong security and fast settlement. However, institutions still need transaction verification, controlled access and regulatory oversight. To examine this problem in practice, we used Rayls Enygma Public to make a real shielded payment on its public testnet. We then inspected the transaction record and Enygma’s open-source implementation to understand what was hidden, what remained visible and how auditor access was designed. This investigation provides a practical basis for comparing Rayls with ZKsync Prividium, Oasis Sapphire and Zama.

## What Are Confidential Transactions?
Confidential transactions hide sensitive transaction information while allowing the network to verify that transactions follow its rules.

They are different from ordinary permissioned blockchain access:

⦁ Permissioning controls who can join or use a network.

⦁ Encryption protects data from people who should not read it.

⦁ Transaction privacy hides selected details such as amounts, balances or participants.

⦁ Auditability allows authorized parties to inspect relevant information.

A permissioned network is not automatically confidential. Likewise, encrypted transactions do not automatically provide regulatory access.

## Companies and Protocols Offering Confidential EVM Infrastructure
Four approaches are relevant to institutional blockchain privacy.

# Rayls Enygma
Privacy approach: zero-knowledge proofs and encrypted notes.

Rayls offers Enygma for confidential token transactions. Enygma Public supports shielded payments on the Rayls Public Chain, while Enygma Sovereign is designed for institutions operating within Rayls Private Networks. The architecture includes proof verification, encrypted notes and auditor access.

# ZKsync Prividium
Privacy approach: permissioned Validium and zero-knowledge proofs.

ZKsync offers Prividium, a private ZKsync Chain for institutions. Transaction data and state remain in an off-chain database, while state updates are verified using proofs and anchored to Ethereum. Its permissioning system controls access to contracts and transaction data.

# Oasis Sapphire
Privacy approach: Trusted Execution Environments.

Oasis provides Sapphire, an EVM-compatible confidential ParaTime. It uses a Trusted Execution Environment (TEE) to protect contract execution and confidential state. This allows developers to build smart contracts that process sensitive data without exposing it to ordinary public blockchain observers.

# Zama FHEVM
Privacy approach: Fully Homomorphic Encryption.

Zama develops FHEVM, a framework for confidential smart contracts. It allows contracts to perform operations on encrypted values without first revealing the underlying data. Its architecture combines host-chain contracts, coprocessors, a Gateway and a threshold key-management system.

Important distinction: These are four approaches, not four identical networks. Zama’s FHEVM is an infrastructure stack that can work with EVM host chains; it is not simply another private EVM network in the same category as Prividium or Sapphire.

## How Their Privacy Technologies Work

# Zero-knowledge proofs (ZK)
A zero-knowledge proof allows someone to prove that a statement is valid without revealing the private information behind it. Enygma uses this approach to verify shielded payment conditions without publishing the underlying payment details.

# Trusted Execution Environments (TEE)
A TEE creates an isolated execution area inside a processor. Sapphire uses this approach to protect contract data while it is being processed. Its security therefore depends partly on hardware security and the trust placed in the execution environment.

# Fully Homomorphic Encryption (FHE)
FHE allows mathematical operations on encrypted data. A smart contract can process encrypted values without first decrypting them. Zama uses this approach to support confidential contract logic.

# Private execution and encrypted transaction data
Private execution keeps transaction processing and sensitive state away from public observers. Prividium stores transaction data off-chain and publishes proofs and state commitments to Ethereum. Enygma instead uses encrypted notes and zero-knowledge proofs for shielded payments.

## Technical Comparison
The table compares the main design differences, not a ranking of security or performance.

Press enter or click to view image in full size

The main difference: Enygma focuses on shielded token payments, Prividium on private institutional ledgers, Sapphire on confidential execution, and FHEVM on computation over encrypted data.

## Where Rayls Fits: Enygma Public
Rayls Enygma has two editions: Enygma Public and Enygma Sovereign. They use related privacy ideas but serve different environments.

# Enygma Public
Enygma Public brings shielded token payments to the Rayls Public Chain. It uses zero-knowledge proofs, encrypted notes and a relayer to submit transactions.

The public can see transaction activity, commitments, nullifiers and encrypted-note data. However, the intended design hides the sender, recipient and payment amount of a shielded payment.

An important feature is auditor access. Enygma Public is designed to keep payments private from the public while allowing an authorized deployment auditor to inspect them.

# Enygma Sovereign
Enygma Sovereign is designed for institutions participating in Rayls Private Networks. It operates across institutional Rayls Sovereign chains connected through a Private Network Hub.

The Hub verifies transactions, maintains participant information and supports confidential transfers between institutions. The design also supports private delivery-versus-payment for tokenised assets.

Press enter or click to view image in full size

## Why investigate Enygma Public?
It provides a practical test environment for examining the underlying privacy mechanisms. We could send an actual shielded payment, inspect its public transaction record and compare the observed behaviour with the open-source implementation.

However, a public testnet demonstration is not proof of a production institutional deployment.

## Independent Investigation: Testing Rayls Enygma Public
We conducted a transaction-level investigation and inspected the official Enygma source code. The work focused on payment visibility, proof verification, commitments, nullifiers, encrypted notes and auditor access.

Our source-code reference was the Enygma repository at commit:

a2f3930b574609e384463b1510ef6755fcc4de03

The complete investigation and evidence are published in our GitHub repository (https://github.com/PeterHelmes/Rayls-Enygma-Shielded-Payment-Investigation).

# Accessing the testnet
I started by opening the Enygma Public testnet and signing in with my passkey. The wallet used the passkey to access my account.

After signing in, I checked my shielded balance. My recorded amount was approximately 136 RLS. I then selected a registered recipient and prepared a shielded payment.

This was a practical test rather than a simulation. The transaction was submitted to the Rayls Public Chain testnet and received a successful status.

# Shielded Payments
A shielded payment hides the payment’s sender, recipient and amount from ordinary public observers.

I sent 10 RLS to the registered account @brainleo44 from @iconerrealms.

The wallet generated the proof and submitted the transaction through the Enygma relayer. The explorer showed a successful transaction, but it did not display an ordinary public ERC-20 transfer of the 10 RLS payment amount.

# Observations
The transaction generated 10 event records: one PriceUsed, one Nullifier, three Commitment, three EncryptedNote, one Transfer, and one FeeSettled.
All three EncryptedNote payloads were retrieved from the Blockscout explorer API.
Each encrypted note contained a 1,088-byte ciphertextI and a 108-byte ciphertextII.
SHA-256 fingerprints were calculated and preserved for the encrypted payloads.
These observations demonstrate that encrypted-note ciphertext is publicly retrievable through the explorer API. They do not demonstrate that the underlying note contents are publicly readable.

# Transaction details
Shielded Payment 01 Status : Success

⦁ Amount: 10 RLS

⦁ Network: Rayls Enygma Public Testnet

⦁ Chain ID: 7295799

⦁ Sender: @iconerrealms

⦁ Recipient: @brainleo44

⦁ Block: 29,238,235

⦁ Date: 19 December 2026

⦁ Time: 09:22:57 (+01:00)

⦁ Method: relay

⦁ Gas used: 1,506,112

⦁ Gas limit: 1,844,894

⦁ Gas price: 48 Gwei

⦁ Explorer fee: 0.072293376 USDr

⦁ Proof size: 256 bytes


# Transaction hash
0xc5f279fc1cd12709205aae77a480a8268e48b9a166375ca54bb3be63ea55aacc

View transaction on the testnet explorer (https://testnet-explorer.rayls.com/tx/0xc5f279fc1cd12709205aae77a480a8268e48b9a166375ca54bb3be63ea55aacc)

Press enter or click to view image in full size

# The transaction emitted:
One PriceUsed event
One Nullifier event
Three Commitment events
. Three EncryptedNote events

One Transfer event
One FeeSettled event
These records provide direct evidence of the event activity associated with the successful transaction. They do not independently reveal the private payment details.

# Transaction fees and execution
The wallet displayed a total fee of 88.32 RLS.

Press enter or click to view image in full size

The explorer also showed a separate 11.52 RLS token transfer to the Foundation address. This matched the Foundation fee component, not the 10 RLS shielded payment.

Join at 30% off
The wallet displayed a proof-generation time of 3.7 seconds. My separate stopwatch measurement was approximately 2 seconds for proof generation and 40 seconds for the overall process. These measurements have different boundaries and are not controlled benchmarks.

# Zero-Knowledge Proof Generation
Enygma uses zero-knowledge proofs to demonstrate that a shielded payment satisfies the required conditions without exposing its private details.

Our source inspection identified a Groth16 verification function in Verifier.sol. It checks the registered verification-key index before forwarding the proof and public inputs to the configured verifier.

The implementation uses BN254 elliptic-curve operations and pairing verification. Our source and ABI investigation also identified the verifyProof function selector in the supplied execution trace.

However, we did not independently reproduce or verify the proof for our specific testnet transaction. We also could not establish that the inspected source revision exactly matched the deployed contracts.

# Commitments, Nullifiers and Merkle Trees
Enygma uses commitments to represent shielded notes without publishing their private contents.

A Merkle tree stores these commitments as leaves. A proof can then demonstrate that a note belongs to the tree without exposing the note itself.

A nullifier marks a note as spent. This allows the contract to reject another attempt to spend the same note.

Our transaction emitted three commitments and one nullifier.

We inspected the source functions responsible for inserting commitments, recording nullifiers, calculating Merkle roots and checking previously spent notes.

However, we did not independently query the resulting Merkle root or deployed nullifier storage after the transaction. Our findings establish the source implementation and observed events, not independent verification of every resulting state change.

# Encryption and Auditor Visibility
Enygma encrypts note information so public observers cannot simply read the underlying payment details.

Our source inspection identified an encryption process using ML-KEM-768, HKDF-SHA256 and AES-256-GCM. The recipient scanning implementation also uses decryption and Poseidon commitment comparison to identify relevant notes.

We also investigated the auditor implementation.

The inspected code contains a process for encrypting a participant’s view-key material for an auditor. Its demonstration workflow includes recovering view keys, opening encrypted notes and reconciling audit information.

This is an important distinction: Enygma’s inspected architecture is designed to shield payments from public observers while supporting authorized auditor access through encrypted view-key material. However, this investigation did not demonstrate successful auditor decryption of the specific testnet payment.

The corresponding authorized auditor private key, participant registration material, and spend public key were not available for that verification.

# Summary
Source-code inspection identified the following mechanisms:

ML-KEM-768 auditor key generation
Encryption of participant view-key material for an auditor
HKDF-SHA256 key derivation
AES-256-GCM encryption and decryption
Auditor view-key recovery
Encrypted-note scanning and commitment verification

## Security Assumptions and Limitations
Our investigation identified several boundaries:

⦁ One successful testnet transaction does not establish system-wide security.

⦁ The inspected source revision was not proven identical to deployed contract bytecode.

⦁ Recipient decryption and auditor decryption were not demonstrated for our payment.

⦁ We did not independently verify the transaction’s Groth16 proof.

⦁ We did not establish the deployed Merkle root and nullifier state after execution.

⦁ The deployed fee-settlement implementation could not be matched conclusively to the inspected Solidity source.

We also attempted to retrieve deployed bytecode, but Foundry’s cast command was unavailable.

Separately, the Blockscout explorer API returned the transaction and event-log data successfully. However, a direct JSON-RPC request using eth_getTransactionReceipt returned HTTP 403 with error code 1010. This is an endpoint-access limitation, not evidence of transaction failure.

These limitations are preserved in our evidence log. They do not establish that the deployed contracts are insecure or that the transaction failed.

## Findings: What the Investigation Demonstrated
Our investigation produced three distinct categories of findings.

Direct observation >> A 10 RLS shielded payment succeeded.

Direct observation >> One nullifier and three commitments were recorded.

Direct observation >> Three EncryptedNote events were recorded.

Direct observation >> All three encrypted-note payloads were retrieved through the explorer API.

Derived analysis >> Ciphertext lengths and SHA-256 fingerprints were calculated.

Source-code finding >> Auditor view-key recovery and encrypted-note scanning mechanisms exist in the inspected source.

Not demonstrated >> Successful recipient or auditor decryption of this specific payment.

Not established >> Whether the inspected source revision corresponds exactly to the deployed testnet bytecode.

Press enter or click to view image in full size

The strongest result is that we successfully executed a shielded payment and examined the corresponding transaction evidence. The source inspection also showed how the protocol is designed to verify payments, track spent notes and support authorized disclosure.

The investigation does not establish a comprehensive security guarantee or production readiness.

## Conclusion
Rayls, ZKsync, Oasis and Zama approach confidential EVM infrastructure differently.

Rayls Enygma uses zero-knowledge proofs and encrypted notes for shielded payments. ZKsync Prividium keeps institutional ledger data private while anchoring verified state updates to Ethereum. Oasis Sapphire protects smart-contract execution through a TEE. Zama FHEVM enables computation over encrypted values.

For financial institutions, the choice depends on the type of confidentiality required. A bank seeking private transfers, a private institutional ledger, confidential contract execution or encrypted computation may need different infrastructure.

Our Enygma Public investigation provides practical evidence of a successful shielded payment and source-level insight into its privacy mechanisms. It also shows why independent testing must distinguish what a protocol documents from what an investigator actually verifies.

## Frequently Asked Questions
What is Rayls Enygma?
Rayls Enygma is a privacy protocol designed to support confidential token transactions. It uses zero-knowledge proofs, commitments, nullifiers and encrypted notes.

What is the difference between Enygma Public and Enygma Sovereign?
Enygma Public brings shielded payments to the Rayls Public Chain. Enygma Sovereign is designed for institutions operating within Rayls Private Networks.

Does Enygma hide transactions from auditors?
Enygma’s documented design supports authorized auditor access through encrypted view-key material. This investigation identified the relevant mechanisms in the inspected source code but did not independently demonstrate successful auditor decryption of the specific testnet payment.

What is a shielded payment?
A shielded payment is a transaction that hides selected details, such as the sender, recipient and amount, from ordinary public observers.

What is a nullifier in Enygma?
A nullifier is a value used to identify a spent note without revealing the private note itself. It helps prevent double-spending.

Does Rayls Enygma use zero-knowledge proofs?
Yes. The inspected implementation includes Groth16 proof verification for shielded transaction conditions.

What is ZKsync Prividium?
Prividium is a private, permissioned ZKsync Chain designed for institutions. It keeps transaction data off the public chain and uses proofs to verify state updates on Ethereum.

What is Oasis Sapphire?
Sapphire is an EVM-compatible confidential network that uses Trusted Execution Environments to protect smart-contract state and execution.

What is Zama FHEVM?
Zama FHEVM is a framework for confidential smart contracts using Fully Homomorphic Encryption. It allows computation on encrypted data without first revealing the plaintext.

Can confidential transactions still be audited?
Yes. Different systems provide different oversight models, including auditor keys, permissioned access, selective disclosure and controlled decryption.

Does a successful testnet transaction prove that a blockchain is secure?
No. A successful transaction demonstrates that a particular operation was accepted. It does not independently prove cryptographic soundness, resistance to attacks or production readiness.

Can an authorized auditor decrypt Rayls Enygma shielded payments?
Rayls Enygma’s inspected source code contains mechanisms for authorized auditor access through encrypted view-key material and encrypted-note scanning. However, this investigation did not independently demonstrate successful auditor decryption of the specific testnet payment examined.

## Primary research and investigation sources
These are the principal first-party and independently collected sources used for this article.

Rayls : Enygma Public (https://docs.rayls.com/docs/enygma-public)
2. Rayls : How Enygma Public Works (https://docs.rayls.com/docs/how-enygma-public-works)

3. Rayls : Who Sees What (https://docs.rayls.com/docs/enygma-public-who-sees-what)

4. Rayls : Enygma Sovereign (https://docs.rayls.com/docs/a-warm-introduction-to-rayls-enygma)

5. ZKsync : Prividium Overview (https://docs.zksync.io/zk-stack/prividium/overview)

6. ZKsync : Prividium Architecture (https://docs.zksync.io/zk-stack/prividium/architecture)

7. Oasis : Sapphire Documentation (https://docs.oasis.io/dapp/sapphire/)

8. Zama : FHEVM Protocol Documentation (https://docs.zama.org/protocol/protocol)

9. Our published independent investigation and evidence (https://github.com/PeterHelmes/Rayls-Enygma-Shielded-Payment-Investigation)

10. Observed Enygma Public testnet transaction (https://testnet-explorer.rayls.com/tx/0xc5f279fc1cd12709205aae77a480a8268e48b9a166375ca54bb3be63ea55aacc)

11. Rayls official link
https://www.rayls.com/?utm_source=medium&utm_medium=community&utm_campaign=the_rail&utm_content
