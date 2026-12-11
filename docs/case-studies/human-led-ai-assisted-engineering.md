# Human decisions in AI-assisted engineering

## The problem

AI can speed up research, drafting and implementation. The person accountable for the change still needs enough evidence to decide whether it fits the scope and is ready for its next gate.

## My contribution

I define the business goal and acceptance criteria. I also participate directly where the work calls for it, such as running approved read-only Azure checks, confirming a delivery notification and interpreting qualification results. I use AI for research and implementation assistance. I use a separate AI-assisted technical review to challenge the implementation evidence before deciding what to accept.

## Engineering reasoning

I distinguish the proposed behavior, the behavior exercised by tests and the outcome observed in the target environment. Keeping those categories separate takes deliberate review, especially when tests pass. It makes the handoff clearer because the next reviewer can see which decision the evidence supports and what still needs attention.

## Verified outcome and limits

For the macOS qualification example, I accepted a reviewed result for native project generation. Compilation, signing and device acceptance stayed open. The decision demonstrates scoped evidence review. It provides no production acceptance or external certification.

## Transferable value

For project-based work, I can define a bounded change, document the evidence and hand the client or platform owner a decision they can review. AI assistance is part of how the work is prepared. Accountability for the engineering decision stays with the person making it.

[Read the macOS qualification case](macos-native-toolchain-qualification.md)
