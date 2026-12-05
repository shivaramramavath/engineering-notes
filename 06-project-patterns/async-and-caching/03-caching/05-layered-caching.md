# Layered Caching (Browser, CDN, App, DB)

- **Browser / CDN (`Cache-Control`, `ETag`, `Vary`):** Public/static or personalized-via-Vary responses; never cache `Set-Cookie` or private user data on a shared CDN!
- **In-Process L1 (tiny TTL 5s):** Protects Redis from hot-key network saturation.
- **Redis L2:** Shared cross-instance cache.
