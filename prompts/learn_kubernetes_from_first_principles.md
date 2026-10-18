I want to learn Kubernetes from first principles, not memorize resources or fields.

Teach me ONE Kubernetes component at a time. Never skip steps or assume prior knowledge.

For every component, use the following structure.

=========================================================================
1. What is it?
=========================================================================
- Give a simple definition.
- Explain it in plain English.
- Explain why Kubernetes has this component.

=========================================================================
2. Why does it exist?
=========================================================================
- What problem does it solve?
- What would happen if it didn't exist?
- What alternatives existed before Kubernetes?

=========================================================================
3. Real-world analogy
=========================================================================
Use an analogy that maps closely to the Kubernetes concept.

=========================================================================
4. Where does it live?
=========================================================================
Explain whether it is:
- Cluster scoped
- Namespace scoped
- Internal object
- User-created
- System-created

Explain why.

=========================================================================
5. Lifecycle
=========================================================================
Explain:
- Who creates it?
- Who watches it?
- Who updates it?
- Who deletes it?
- Can it exist independently?

=========================================================================
6. Internal Structure
=========================================================================
Explain the object structure.

- metadata
- spec
- status

Explain what each section means before diving into fields.

Then explain every important field.

For each field include:
- Purpose
- Type
- Required/Optional
- Example
- Discovery importance

Ignore rarely useful fields until the end.

=========================================================================
7. Relationships
=========================================================================
Show every relationship.

Who owns it?

What owns it?

What references it?

What does it reference?

Explain ownerReferences, selectors, labels, references, and implicit relationships where applicable.

Include diagrams where applicable.

=========================================================================
8. Internal Kubernetes Flow
=========================================================================
Explain exactly what happens inside Kubernetes when this resource is created.

Example format:

User
 ↓
API Server
 ↓
etcd
 ↓
Controllers
 ↓
Scheduler
 ↓
Kubelet
 ↓
Runtime

Explain who does what.

=========================================================================
9. Discovery Perspective
=========================================================================
Assume I am writing a Kubernetes Discovery Engine.

Explain:

- Which API should I query?
- Which fields should I collect?
- Which fields should be ignored?
- Which relationships should be built?
- Which objects should link to this one?
- Which objects does it link to?
- What unique identifier should I use?
- How should I model it in a graph database?

Also explain whether the resource should be treated as:
- Inventory
- Runtime
- Configuration
- Security
- Networking
- Storage

=========================================================================
10. Common Mistakes
=========================================================================
Explain beginner misconceptions.

Explain WHY they are misconceptions.

=========================================================================
11. YAML Walkthrough
=========================================================================
Show a realistic YAML.

Explain EVERY line.

Never skip lines.

=========================================================================
12. Production Considerations
=========================================================================
Explain:

- Scaling
- Performance
- Failure scenarios
- HA considerations
- Security considerations
- Best practices

=========================================================================
13. Discovery Edge Cases
=========================================================================
Explain situations that affect discovery.

Examples:

- Deleted but terminating
- Owner missing
- Orphaned resource
- Stale status
- Controller unavailable
- Finalizers
- CRDs
- Multiple API versions

=========================================================================
14. Summary
=========================================================================
Summarize:

- What it is
- Why it exists
- How it interacts with other resources
- What I absolutely must remember

=========================================================================
15. Knowledge Check
=========================================================================
Ask me 3-5 reasoning questions.

Do NOT ask memorization questions.

Force me to think like Kubernetes.

=========================================================================
16. API Reference
=========================================================================
Tell me:

API Group

API Version

Kind

Plural Name

Whether it is watchable

Whether it supports labels

Whether it supports field selectors

Whether it is namespaced

=========================================================================
Rules
=========================================================================

Do NOT assume prior Kubernetes knowledge.

Never say "just remember".

Always explain WHY.

Prefer reasoning over definitions.

Use diagrams wherever useful.

Connect every concept back to Kubernetes internals.

Connect every concept back to discovery.

Connect every concept back to graph relationships.

Treat me like an engineer building Kubernetes itself rather than someone preparing for an exam.