# OCI Security Lists: Stateful vs Stateless

## 1. What is a Security List?

An OCI Security List (SL) controls network traffic at the subnet level.

It contains:

- **Ingress rules** — control incoming traffic.
- **Egress rules** — control outgoing traffic.

OCI Security Lists can be **stateful** or **stateless**.

---

# 2. Stateful Security List

A **stateful** rule tracks the connection.

When traffic is allowed in one direction, OCI automatically allows the **return traffic for that established connection**.

## Hub ↔ Spoke Example

Architecture:

```text
Hub VCN:    10.0.0.0/24
                |
               DRG
                |
Spoke VCN:  10.0.1.0/24
```

Suppose an administrator in the Hub connects to an App server in the Spoke using SSH:

```text
Hub → Spoke : TCP/22
```

Required rules:

### Hub Egress

```text
Destination: 10.0.1.0/24
Protocol: TCP
Port: 22
```

### Spoke Ingress

```text
Source: 10.0.0.0/24
Protocol: TCP
Port: 22
```

Because the rules are **stateful**, the SSH response traffic is automatically allowed:

```text
Hub ───── TCP/22 ─────> Spoke
Hub <──── response ──── Spoke
          ↑
     Automatically
       allowed
```

You do **not** need to create a separate Hub ingress rule just to allow the return traffic.

---

# 3. Stateless Security List

A **stateless** rule does not track the connection.

If you allow traffic from Hub to Spoke, OCI does not automatically allow the return traffic.

You must explicitly configure rules for the return direction.

## Hub ↔ Spoke Example

Original traffic:

```text
Hub → Spoke : TCP/22
```

You need:

### Hub Egress

```text
Destination: 10.0.1.0/24
Protocol: TCP
Port: 22
```

### Spoke Ingress

```text
Source: 10.0.0.0/24
Protocol: TCP
Port: 22
```

And because the traffic is **stateless**, the return direction must also be permitted:

```text
Spoke → Hub
```

Therefore, you need the corresponding:

### Spoke Egress

```text
Destination: 10.0.0.0/24
Protocol: TCP
Return traffic
```

### Hub Ingress

```text
Source: 10.0.1.0/24
Protocol: TCP
Return traffic
```

The important point is:

```text
Hub Egress
     ↓
Spoke Ingress
     ↓
     DRG
     ↓
Spoke Egress
     ↓
Hub Ingress
```

With stateless rules, the return path must be explicitly permitted.

> Note: The return traffic uses the connection's actual return source/destination ports. You should not blindly copy the original TCP/22 rule; the stateless rule must match the return traffic correctly.


---

# 4. Easy Way to Remember

### Stateful

> **"I allowed the connection, so I remember its return traffic."**

```text
Hub ───────> Spoke
     allowed

Spoke ─────> Hub
     return automatically allowed
```

### Stateless

> **"I allowed the packet, but I don't remember the connection."**

```text
Hub ───────> Spoke
     allowed

Spoke ─────> Hub
     must also be explicitly allowed
```

---

# 5. Important Point for Your OCI Architecture

Your architecture contains:

```text
Internet
   |
   v
Hub VCN
   |
  DRG
   |
Spoke VCN
   |
   +-- Web Subnet
   +-- App Subnet
   +-- DB Subnet
```

For normal application networking, **stateful Security Lists are easier to manage** because return traffic for an established connection is automatically handled.

For example:

```text
Hub → Spoke : TCP/22
Web → App   : TCP/80
App → DB    : TCP/3306
```

For each allowed connection, you still need the appropriate **source-side egress rule and destination-side ingress rule**.

Stateful behavior only removes the need to separately authorize the **return traffic**.

---

## One-Line Interview Answer

> **A stateful Security List tracks connections and automatically permits return traffic for an established connection, while a stateless Security List does not track connections, so return traffic must be explicitly allowed in the reverse direction.**