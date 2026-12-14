# Security Review

**Review date:** 2026-12-14
**Repository:** `image_steganography`
**Review type:** Read-only source review

## Scope

The review covered the Flask backend, React frontend, Solidity contract, IPFS integration, upload handling, blockchain transaction handling, Docker configuration, and environment configuration. It did not execute application code, run tests, make network requests, or probe deployed endpoints.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | [backend/app.py](backend/app.py#L473), [Dockerfile](Dockerfile#L49-L51) | 473; 49-51 | Flask debug mode is enabled while binding to all interfaces. If port 5000 is exposed to untrusted clients, detailed tracebacks and the interactive debugger may be reachable. | 8/10 |
| 2 | 🟡 MEDIUM | [backend/app.py](backend/app.py#L109-L110), [backend/app.py](backend/app.py#L144), [backend/app.py](backend/app.py#L156), [backend/steganography.py](backend/steganography.py#L23-L26), [contracts/SteganographyRegistry.sol](contracts/SteganographyRegistry.sol#L16-L20) | 109-110; 144; 156; 23-26; 16-20 | Password protection is optional. Without a password, secret payloads can be stored publicly in IPFS and extracted by anyone who obtains the stego image. | 9/10 |
| 3 | 🟡 MEDIUM | [backend/app.py](backend/app.py#L100-L119), [backend/app.py](backend/app.py#L181-L182), [backend/blockchain_client.py](backend/blockchain_client.py#L28), [backend/blockchain_client.py](backend/blockchain_client.py#L123-L127), [backend/blockchain_client.py](backend/blockchain_client.py#L178-L182) | 100-119; 181-182; 28; 123-127; 178-182 | The hide endpoint is unauthenticated and uses the server wallet to sponsor and sign transactions. An attacker may repeatedly submit requests and spend funded-wallet ETH or create records. | 9/10 |

## 1. Development debugger enabled in production configuration

`backend/app.py` starts Flask with `debug=True` and binds to `0.0.0.0`. The Dockerfile launches this entrypoint and exposes port 5000. If the container port is reachable by untrusted clients, Flask tracebacks and the interactive debugger may expose sensitive application information or create a server-side code execution risk.

**Recommended remediation:** Disable debug mode outside development, serve the application with a production WSGI server, and restrict network exposure.

## 2. Optional plaintext secret storage

The hide endpoint accepts an empty password, and the steganography implementation encrypts the payload only when a password is supplied. The resulting image is uploaded to public IPFS and the contract emits or stores the associated hashes publicly. Anyone who obtains the image can extract a passwordless secret without authorization.

**Recommended remediation:** Require or default to strong encryption for public storage, manage decryption keys outside public identifiers, and add application-level authorization if records are intended to be private.

## 3. Unauthenticated sponsored blockchain transactions

The `/api/hide` endpoint has no authentication or authorization check before invoking `store_image_record`. The blockchain client signs transactions with `PRIVATE_KEY`, allowing unauthenticated callers to cause the funded server account to spend ETH on gas and create contract records.

**Recommended remediation:** Require authenticated and authorized requests, apply rate limits and spending policies, or require users to sign and submit their own wallet transactions.

## Validation required

- Confirm whether port 5000 is reachable by untrusted networks.
- Confirm whether public passwordless IPFS access is an intended product behavior.
- Confirm production wallet funding and whether there are controls limiting server-sponsored transactions.

## Overall result

Three actionable findings were identified: one high-severity configuration issue and two medium-severity confidentiality and access-control issues. Static source review could not establish deployment reachability or runtime behavior.
