# CleanSheet

CleanSheet helps football academies collect player fees and see which payments cleared. This wiki is the entry point for the buildathon sprint.

## What we are building

1. A coach signs in and gives Raz a fee command in Hindi or Kannada. Typed input can use the same preview path.
2. Sarvam prepares a fee preview for the seeded squad. The coach confirms the amount and period.
3. A linked test parent pays the fee through Cashfree Sandbox checkout.
4. The backend verifies the order and payment with Cashfree and updates the coach dashboard once.

The demo uses one academy, one squad, one test player, and a ₹1,500 fee. The stack is Next.js, Firebase Auth, Firestore, Sarvam, and Cashfree.

## Pick up work

| Role | Start here |
|---|---|
| Frontend | Build coach and parent screens against fixtures in [CS-05](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-05-coach-and-parent-ui.md). |
| Backend | Set up the shared scaffold in [CS-01](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-01-scaffold-and-deploy.md), then Firebase and fee state in [CS-02](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-02-firebase-and-fee-state.md). |
| Cashfree | Test checkout and server verification against a fake fee store in [CS-03](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-03-cashfree-checkout.md). |
| Sarvam | Test one voice clip and the typed fallback in [CS-04](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-04-raz-fee-preview.md). |

Use the [ticket board](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/README.md) to claim work and post handoffs. The Cashfree and Sarvam integrations can start independently.

## Sprint checkpoints

- **1:30 PM IST** · Target one server-verified sandbox checkout.
- **2:40 PM IST** · Target the full fee preview, confirmation, checkout, and dashboard flow.
- **3:00 PM IST** · Freeze features and run [release QA](https://github.com/Srikanth-2004/Cleansheet/blob/main/tickets/CS-08-release-qa.md).
- **3:55 PM IST** · Target submission of the project and demo recording.

## Project references

[Sprint spec](https://github.com/Srikanth-2004/Cleansheet/blob/main/docs/SPEC.md) · [API contract and fixtures](https://github.com/Srikanth-2004/Cleansheet/blob/main/docs/CONTRACT.md) · [Mermaid architecture](https://github.com/Srikanth-2004/Cleansheet/blob/main/docs/ARCHITECTURE.md) · [Team role files](https://github.com/Srikanth-2004/Cleansheet/tree/main/roles)
