graph TD
    A[Support Request received] --> |Gather information about issue| B(Create JIRA ticket in current sprint)
    B --> C(Tag JIRA ticket with Support Request epic)
    C --> |Deciding priority| D{Raise with PO / SM}
    D --> |This sprint| E[Prioritised alongside other work]
    E --> |Do ASAP| G[Raise in dv-devs]
    E --> |Low priority| H[Record why low priority in ticket]
    H --> I[Record in ticket priority if relevant, PO or SM to raise in next standup]
    D --> |Backlog| F[Record why not prioritised this sprint in ticket]