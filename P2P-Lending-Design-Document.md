## Lighthouse P2P Lending Functionality

This design document explores adding a P2P lending feature to the bitcoin crowdfunding app Lighthouse. 

### Crowdfunding vs. P2P Lending

The fundamental difference between Crowdfunded Projects and P2P Loans is that loans will need to get paid back, whereas crowdfunding backers typically aren’t seeking any compensation for their contribution to the project. An example would be Kickstarter vs. Lending Club – you can raise money on both platforms, but at Lending Club you need to pay the money back.

A Lighthouse crowdfunding project has a project creator and project backers. When someone gives to a project it is a pledge, and when a project creator has their project funded they can claim the funds.

A P2P Lending version would have a loan request created by a borrower and interested lenders would fund the loan. Lenders would give a loan (vs. a pledge) and a funded borrower utilizing the available funds could still be labeled as a claim (or alternatively could be renamed to ‘withdraw’ or ‘borrow’).

P2P Lending should also add features, the most important being the repayment process. Interest rates are also essential, as a lender will want an incentive to fund a loan. Payment schedules could start off standardized (the most obvious schedule being monthly) but adding the ability for custom payment schedules should be in the list of goals for future improvements.

### Repayment Status

After a loan is funded and repayments begin, it would be good for UX if we could show the repayment status. It could use similar UI components as the funding side – i.e. a simple Pie Chart showing the repayment progress and maybe a table with historic info on the payment amounts, dates, and bitcoin transaction ID’s.

### Interest Rates

The manner in which interest rates are set will be a critical step in getting the loans funded by the lenders and in getting borrowers to post the loans in the first place. I suggest adding an interest rate field in the UI when the borrower is creating a loan request (project). It could be a select input with a range of common market rates or a text box with min-max amount limitations. This way the borrower has control of their own interest rate, yet the lenders ultimately decide if they’re willing to lend at that particular rate – creating a marketplace for the loans, where borrowers looking to get funding quickly will accept a higher interest rate and borrowers who aren’t in a rush can hold out for lower rates.

### Loan Defaults

A P2P Lending version of Lighthouse should at the very least know if a loan is in default and note it as such in the UI so the transaction participants can be clearly notified, but I don’t know that it needs to go much further. So, at a minimum when a loan is in default the repayment progress field turns into a ‘Loan is in Default’ message.

### Technical Implementation

The quickest, dirtiest way to get this implemented would be to fork Lighthouse and rename the front-end UI fields and add the extra features of Repayments, Loan Status, Interest Rates and Defaulted Loan flag. Ideally in the long run, all this stuff could be added to the main Lighthouse app so the community can make use of these features. Maybe there could be a ‘first step’ before creating a project where the project creator selects whether the project is a crowdfund or a loan and Lighthouse presents them with the corresponding front-end GUI.

### Terminology Changes and New Terms

* Project changes to Loan Request (or just Loan)
* Project Creator changes to Borrower
* Backer changes to Lender
* Pledge changes to Lend
* Claim changes to Withdraw or Borrow
* **New Term** Repay Loan
* **New Term** Interest Rate
* **New Term** Repayment Status
* **New Term** Loan in Default

### Goals

* Rename UI fields on the front-end to correspond to P2P Lending terminology.
* Add field to create/edit project – Interest Rate
* Add field to pledge screen – Repayment Address
* Calculate simple internal repayment schedule for all loans (monthly)
* Add repayment feature that calculates the interest due and uses a ‘sendmany transaction’ to distribute payments to all the lenders
* Add loan repayment status to funded project view
* Add ‘defaulted’ flag to loans that go unpaid over X number of days