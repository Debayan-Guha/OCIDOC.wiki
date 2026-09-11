# Session Persistence vs IP Hash in OCI Load Balancer

Both **Session Persistence** and **IP Hash** help keep requests from the same client directed to the **same backend**, but they use different methods.

| | Session Persistence | IP Hash |
|---|---|---|
| Purpose | Keeps a client connected to the same backend | Selects a backend based on the client's IP |
| How it works | Uses a **cookie** to identify the backend | Uses a **hash of the client IP address** |
| Cookie required | Yes | No |
| Backend selection | Cookie identifies the backend | Client IP determines the backend |
| Main use | Applications that require session continuity | Consistent routing based on client IP |

## Session Persistence

The Load Balancer sends a **persistence cookie** to the client.

```text
Client
   |
   | First request
   v
Load Balancer
   |
   v
Backend 1
   |
   | Persistence Cookie
   v
Client

Next request
   |
   | Cookie
   v
Load Balancer
   |
   v
Backend 1
```

The cookie helps the Load Balancer send subsequent requests to the **same backend**.

## IP Hash

The Load Balancer uses the **client's IP address** to calculate a hash and select a backend.

```text
Client IP
   |
   v
IP Hash
   |
   v
Load Balancer
   |
   v
Backend 1
```

Requests from the same client IP will generally be directed to the same backend while the backend pool remains unchanged.

## Remember

```text
Session Persistence → Cookie → Same Backend

IP Hash → Client IP → Hash → Same Backend
```

**Main difference:**

```text
Session Persistence = Cookie-based
IP Hash             = Client-IP-based
```