# Enterprise Change Orchestration Engine
## Business scenario 

Build a configurable engine that evaluates a change request, identifies dependencies, creates approval tasks, coordinates implementation and rollback, and manages failures across the change lifecycle. 

## Functional requirements 

Support Standard, Normal and Emergency change paths with different validation and approval rules. 

Identify conflicting changes by CI, planned implementation window and service dependencies. 

Create parallel approvals for technical, application-owner and business stakeholders, then enforce conditional approval policies. 

Generate implementation tasks in dependency order; allow parallel tasks where dependencies permit. 

If a task fails, stop dependent tasks and initiate the appropriate rollback or recovery path. 

Prevent duplicate approvals, tasks and notifications when the change is updated repeatedly. 

Maintain an audit trail of decisions, transitions, task results and rollback status. 

## Required technical components 

Client Scripts, UI Policies, before/after Business Rules, Script Includes, Flow Designer subflows, approval records, scheduled execution, ACLs, notifications and custom orchestration/configuration tables. 

## Advanced challenge 

Design a state machine with valid transitions, timeout handling, retry limits and recovery from a partially completed implementation. 

## Definition of done 

Demonstrate the main success path and at least three failure or edge-case paths. 

Show server-side enforcement, not only browser-side validation. 

Provide test evidence, logs and a short technical walkthrough. 

Explain key design choices, limitations and recovery behaviour. 
