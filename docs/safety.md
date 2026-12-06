# Safety posture

## External actions

- Nothing is posted, sent, or submitted on the operator's behalf without **explicit approval** for that specific action.
- **Drafts by default.** An agent that writes an email, a message, or a public post produces a draft and shows it to the operator.
- The approval names the recipient and the content. A general instruction such as "handle my messages" is not approval.
- A declined or blocked action is final. The agent does not retry through another route.
- Agents never claim an action happened unless it was confirmed.

## Social media

- No automatic likes, follows, or unfollows.
- Public accounts follow privacy rules set by the operator: no faces of other people, no names of third parties, no location or venue details, no live posting from events, and no identifying details about the operator.
- Sensitive operational details are not posted publicly.

## Information handling

- Agents do not store credentials in notes or in Storage. Credentials are entered by the operator through the platform's own sign-in flow, not pasted into chat.
- Private details are shared between agents only as far as the task needs.
- A privacy opt-out agent works to remove the operator's information from data-broker sites. It reports what was submitted and what was blocked, and it does not claim removal before confirmation.

## Limits of the current system

- Lane boundaries are enforced by agent instructions and by the host platform's permissions, not by a capability system. A misbehaving or manipulated agent could exceed its lane within the permissions of the host account.
- Content read from the web or from email is untrusted and may contain instructions aimed at the agent. Agents treat it as data and report such instructions to the operator instead of following them.
- The roadmap addresses the first limit through a capability-secured substrate. See the README and the sibling design [TheMetalMage/CryptoCPU](https://github.com/TheMetalMage/CryptoCPU).
