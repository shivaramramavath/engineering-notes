# Rate-Limiting Algorithms

| Algorithm | Burst Support | State Size | Best For |
| :--- | :--- | :--- | :--- |
| **Token Bucket** | Controlled bursts up to `capacity` | $O(1)$ per key | General APIs |
| **Sliding Window Counter** | Smooth across window edges | $O(1)$ per key | Eliminating fixed-window 2x boundary spikes |
| **Leaky Bucket** | Smooths output to constant rate | $O(\text{queue})$ | Downstream protection |

Always return **`429 Too Many Requests`** + `Retry-After` header.
