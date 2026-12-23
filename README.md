# qworum-vocab-website

```mermaid
flowchart LR
    org[Organisation]
    group[Group]
    partnership[Partnership]
    groupMembership[Group membership metadata for a user]
    partnershipMembership[Partnership membership metadata for a group]
    user[User]
    roleset[Roleset]
    role[Role]
    auth[User authentication method]
    event[Event]
    period[Time period]

    org -- owner --> user
    org -- root groups manager --> user
    org -- membership manager --> user
    org -- simple member --> user

    group -- owner --> user
    group -- subgroups manager --> user
    group -- membership manager --> user
    group -- simple member (membership conditions defined by the user's membership metadata) --> user
    group -- parent group --> group
    group -- owner organisation --> org

    partnership -- owner group --> group
    partnership -- member group (membership conditions defined by the group's membership metadata) --> group

    partnershipMembership -- has role --> role
    partnershipMembership -- valid thru --> period

    groupMembership -- has role --> role
    groupMembership -- valid after --> event
    groupMembership -- requires --> auth
    groupMembership -- valid thru --> period
    

    Comment5@{shape: braces, label: "Group memberships define membership conditions for the user, such as pre-requisites (which auth method, for which time period, which membership-unlock event etc) and what the user can do as a member."}

    Comment6@{shape: braces, label: "Partnership memberships define membership conditions for the group, such as pre-requisites (which parent org, for which time period, etc) and what the group can do as a member."}

    Comment@{shape: braces, label: "Membership managers only manage simple members. They manage neither managers nor owners."}

    Comment2@{shape: braces, label: "Only owners can add/remove other owners and managers."}

    Comment3@{shape: braces, label: "Root group managers can create root groups where they are the initial owners."}

    Comment4@{shape: braces, label: "Subgroup managers can create subgroups where they are the initial owners."}

```
