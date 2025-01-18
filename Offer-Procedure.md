# Palket Smart Contract Wiki

This document explains how **Palket** facilitates on-chain exchanges between a **Receiver** and a **Sender** through deposits, fees, a rating system, and a forfeit (lottery) mechanism. Below you’ll find key concepts about fees, deposits, why there is no dispute mechanism, and how the lottery system works.

---

## How It Works (Short Overview)

1. **Offer Creation**  
   - A user (Receiver or Sender) creates an offer describing the product or service to be exchanged.  
   - Depending on the offer type (Receiver-initiated or Sender-initiated), different parties lock an initial deposit or product value.

2. **Participation Requests**  
   - The opposite role (Sender or Receiver) can request participation by locking the required amount, which includes a deposit.

3. **Choosing a Participant**  
   - The offer creator selects one participant. All other participants are refunded automatically.

4. **Finalization**  
   - Once the product or service is received, the Receiver finalizes the transaction and assigns a rating to the Sender.  
   - Funds (including deposits) are distributed as defined by the contract.

5. **Canceling or Forfeiting**  
   - An offer can be canceled by its creator if it’s still in the "Created" state (nobody chosen yet).  
   - If an offer remains "Accepted" for too long (e.g., 180 days) and is never finalized, anyone can forfeit it. Funds are then distributed in a lottery-like fashion to random participants, the caller, and the contract owner.

---

## Fees

- **Finalize Fee**  
  - When the Receiver finalizes an offer, the contract owner takes a small percentage of the product value as a fee.  
  - This is automatically subtracted from the locked funds and stored in the contract’s balance for the owner to withdraw later.

- **Forfeit Fee (or Share)**  
  - Upon forfeiting an offer, a portion of the locked funds goes to the contract owner. Another portion goes to the caller of the forfeit function, and the rest goes to a random participant.  
  - This mechanism ensures the contract owner is compensated for facilitating escrow and also rewards users who help "clean up" abandoned offers.

---

## Deposits

**Why are deposits necessary?**  
- **Receiver’s Perspective**:  
  - If the Receiver never locks any deposit, they have no incentive to finalize the trade.  
  - Without a deposit at stake, the Receiver could simply refuse to finalize, leaving the Sender’s funds stuck.  
  - By having the Receiver lock a deposit, the Receiver stands to lose their deposit if they do not finalize (and eventually the offer could be forfeited, affecting them financially and reputationally).

- **Sender’s Perspective**:  
  - The Sender also needs a deposit because if there was none, the Sender wouldn’t lose anything for failing to deliver the product.  
  - With a deposit in place, not sending the product means they risk losing their locked deposit if the Receiver refuses to finalize or eventually triggers a forfeit.

**In short**, the deposit mechanism ensures both parties have “skin in the game,” reducing dishonest or careless behavior.

---

## No Dispute Mechanism

Palket does **not** include a traditional dispute-resolution process because:
1. **Impossible to Automate**:  
   - Delivery can happen in countless ways (e.g., postal service, private courier, in person). The contract can’t automatically verify proof of shipping or reception without relying on external data.  

2. **Third-Party Dispute Services Are Unreliable On-Chain**:  
   - Even if an off-chain mediator were used, it would be trivial for either side to fabricate shipping or reception documents, especially when dealing with real-world products.  

3. **Trust is Built Through Ratings**:  
   - Instead, the system relies on reputation. The Receiver can refuse to finalize if they never receive the product, which economically hurts the Sender.  
   - By repeatedly completing offers successfully, a Sender can build a high rating, making them more trustworthy.

---

## The Lottery (Forfeit Mechanism)

When an offer is **Accepted** but not finalized for a certain period (e.g., 180 days):
- **Any user** can call `forfeitOffer`.  
- The locked funds in that offer are distributed as follows:
  - A small percentage goes to the **caller** of the forfeit.  
  - Another percentage goes to the **contract owner**.  
  - The **remaining** portion goes to a randomly chosen participant from the entire pool of users who have interacted with the contract.

### Why Is This Important?

- It **rewards** users who keep the system tidy by calling forfeit on dead offers.  
- It **encourages participation** since being a participant in any offer grants a chance of winning the lottery if another offer is forfeited.  
- It **penalizes** incomplete or abandoned offers.

---

## Example Decision Tree

Below is a simplified diagram showing potential outcomes for a Receiver and a Sender under different cases. The **Delta** row shows how each action changes the balance of the Receiver or Sender, and the **Total** row shows the cumulative effect.

![](https://github.com/palket/app/palket_decision_tree.png)

> ![(Note: The numeric values are purely illustrative and do not necessarily match the exact token amounts used in the real contract. They serve to demonstrate how different actions affect each party’s balance.)]

## Typical Exchange (Receiver-Initiated Example)

For clarity, here’s a **sequence diagram** showing a typical case where Alice (Receiver) needs a laptop, and Bob (potential Sender) offers one:

~~~mermaid
sequenceDiagram
    participant Alice as Receiver (Alice)
    participant SC as Palket Contract
    participant Bob as Potential Sender (Bob)

    Alice->>SC: createOfferByReceiver("Need a laptop")
    note right of SC: The contract stores Alice's offer in a "Created" state

    Bob->>SC: requestParticipation(offerId, bidPrice)
    note right of SC: Bob provides a deposit along with his bid

    Alice->>SC: chooseParticipant(offerId, Bob)
    note right of SC: The contract marks Bob as the chosen Sender, <br> and refunds deposits of other participants

    Alice->>SC: finalizeOffer(offerId, Score)
    note right of SC: After receiving the laptop, Alice confirms the exchange <br> and provides a rating for Bob

    SC->>Bob: Transfers the product value + deposit (minus any fees)
    SC->>Alice: Returns her deposit (minus finalize fee)
~~~

### Walkthrough:

1. **Alice Creates an Offer**  
   - She calls `createOfferByReceiver("Need a laptop")`.  
   - The contract creates a new offer in the **Created** state.

2. **Bob Requests Participation**  
   - Bob calls `requestParticipation(offerId, bidPrice)` with his intended sale price plus a deposit.  
   - The deposit is held in escrow.

3. **Alice Chooses Bob**  
   - Alice calls `chooseParticipant(offerId, Bob)`.  
   - The offer state changes to **Accepted**, and any other participants get their deposits refunded.

4. **Alice Finalizes the Deal**  
   - Alice verifies that she has received the laptop and calls `finalizeOffer(offerId, Score)` to rate Bob’s service.  

5. **Contract Distributes Funds**  
   - Bob receives the locked product value plus his deposit, minus the finalize fee.  
   - Alice gets her deposit back, minus that same finalize fee (which goes to the contract owner).

> ![Placeholder image of a happy receiver and sender celebrating a successful transaction]

---

## Sender-Initiated Exchange (High-Level)

When a **Sender** initiates:
- They set an item value and lock a deposit immediately.  
- Potential **Receivers** each lock the total item value plus a deposit to show seriousness.  
- The **Sender** chooses one Receiver, and the flow concludes similarly with finalization.

---

## Additional Details

- **Fees & Deposits**:  
  - A **deposit** is designed to ensure both parties are serious.  
  - A small **finalize fee** (percentage-based) is taken from the locked funds and goes to the contract owner upon successful exchange.

- **User Profiles**:  
  - The contract tracks the number of offers created, finalized, and ratings received, which can help build reputation.

- **Forfeit Mechanism**:  
  - If the offer stays in an **Accepted** state for too long (e.g., 180 days), anyone can call `forfeitOffer`.  
  - Locked funds then get split among a random participant, the forfeit caller, and the contract owner.

- **Canceling**:  
  - While in the **Created** state, the offer can be canceled by its creator, returning deposits to everyone.  
  - For a **Sender-Initiated** offer, the Sender also receives their initially locked deposit back.

---

## Conclusion

Palket provides a trustworthy environment for making exchanges on-chain. By combining deposits, rating mechanisms, and clear enforcement of rules, it encourages both sides to fulfill their commitments. In the worst case, a forfeit process redistributes funds so they don’t remain idle forever.


---

### Further Reading

- **[Palket Source Code](#)**  
- **[Usage Examples](#)**  
- **[Fees and Contract Owner Profit Details](#)**

**Happy Trading!**

