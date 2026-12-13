
## Veebiserver ja rakendusserver

Veebiserver edastab kasutajale veebilehe faile.
Rakendusserver töötleb päringuid ja käivitab rakenduse koodi.

## HTTP veakoodid

- 404 – soovitud lehte või faili ei leitud.
- 502 – veebiserver ei saanud rakendusserverilt korrektset vastust.

## Deploy protsess

```mermaid
flowchart TD
    A[Koodi muutmine] --> B[Commit ja push]
    B --> C[Pull Request]
    C --> D[CI kontroll]
    D -->|Õnnestus| E[Merge main harusse]
    D -->|Ebaõnnestus| F[Vea parandamine]
    F --> B
    E --> G[GitHub Actions]
    G --> H[Kursuseserver]
```

