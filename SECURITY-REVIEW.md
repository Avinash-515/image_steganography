# Security Review

**Review date:** 2026-12-14  
**Repository:** `image_steganography`  
**Review type:** Read-only source review

## Scope and limitations

Reviewed first-party Flask backend, upload and steganography processing, IPFS and blockchain integrations, Solidity contract, React frontend, Docker/deployment configuration, scripts, and dependency manifests. No application code, tests, builds, network requests, or deployment endpoints were executed or probed.

The review was performed against commit `3873893` plus the current working tree. The working tree was dirty. In particular, `Dockerfile` was untracked during the review, so findings that reference it apply to that local configuration only if it is used for deployment; it is not included in the repository commit baseline. Deployment reachability and the intended public-sharing model could not be established from source alone.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | [backend/app.py](backend/app.py#L473), [Dockerfile](Dockerfile#L49-L51) | 473; 49-51 | Flask debug mode is enabled while binding to all interfaces, and the local Docker configuration starts the development server. Untrusted exposure could disclose tracebacks and expose the interactive debugger. | 9/10 |
| 2 | 🟡 MEDIUM | [backend/app.py](backend/app.py#L176-L192), [backend/blockchain_client.py](backend/blockchain_client.py#L116-L171), [contracts/SteganographyRegistry.sol](contracts/SteganographyRegistry.sol#L19-L48) | app.py: 176-192, 254-268, 277-341; blockchain_client.py: 116-171, 237-247; contract: 19-48 | Secret extraction and image download lack authentication; passwordless records can expose secret data stored through public IPFS. Impact depends on the intended sharing model. | 9/10 |
| 3 | 🟡 MEDIUM | [contracts/SteganographyRegistry.sol](contracts/SteganographyRegistry.sol#L19-L48), [backend/blockchain_client.py](backend/blockchain_client.py#L116-L171), [backend/app.py](backend/app.py#L261-L268) | contract: 19-48; blockchain_client.py: 116-171, 237-247; app.py: 261-268 | The contract records the backend transaction wallet as owner without proving or binding the actual uploader's identity. | 9/10 |
| 4 | 🟡 MEDIUM | [backend/app.py](backend/app.py#L473), [frontend-react/package.json](frontend-react/package.json#L5), [Dockerfile](Dockerfile#L39-L51) | app.py: 473; package.json: 5; Dockerfile: 39-51 | No HTTPS enforcement is visible for requests carrying secrets and passwords. If deployed without TLS termination, those values may travel over plaintext HTTP. | 8/10 |

### 1. Flask debug mode in the container entrypoint

`backend/app.py` starts Flask with `debug=True` and binds to `0.0.0.0`. The local Dockerfile exposes port 5000 and runs `python backend/app.py`. Flask's development debugger is not suitable for production: an untrusted client able to reach it may receive detailed tracebacks, and the interactive debugger creates additional risk. The review did not establish whether the deployment publishes this port to an untrusted network; remote exploitability is **needs validation**.

**Recommended remediation:** Disable debug mode for production, run the app with a production WSGI server, and ensure the service is not exposed directly to untrusted networks.

### 2. Unauthenticated access to secret records

The extraction and download endpoints do not authenticate a user or verify a wallet identity before retrieving a record. Password protection is optional, and records are stored through public IPFS. A passwordless record can therefore be readable by a party who can obtain its identifier, including through the public extraction path or direct steganographic extraction.

**Recommended remediation:** If records are intended to be private, require encryption/password protection and an authorization mechanism tied to the intended recipient; do not rely on obscurity of an identifier. Confirm whether public bearer-ID sharing is an intentional product requirement.

### 3. Backend wallet is recorded as uploader/owner

The backend submits contract transactions, so Solidity records the backend account (`msg.sender`) as the owner. The supplied `userAddress` is not backed by a wallet signature or another proof that the requester controls that address. The stored owner can therefore represent the backend transaction wallet rather than the actual uploader.

**Recommended remediation:** Verify uploader identity with a signed challenge or equivalent proof, and have the contract record/authorize ownership according to that verified identity.

### 4. No repository-level HTTPS enforcement

The backend binds to an HTTP port, the frontend development proxy targets `http://localhost:5000`, and no TLS enforcement is present in the reviewed application configuration. Requests to hide or extract data include secrets/passwords. If production traffic reaches the application without TLS at a trusted proxy or load balancer, those values can be exposed in transit.

**Recommended remediation:** Require HTTPS at the deployment boundary and reject plaintext production requests. Confirm the production proxy/load balancer configuration.

## Validation required

- Confirm whether the deployment uses the untracked local Dockerfile and whether port 5000 is reachable by untrusted clients.
- Confirm production TLS termination and that plaintext requests cannot reach the application.
- Confirm whether public bearer-ID access and optional passwords are intentional; if not, enforce recipient authorization and protect secrets before public IPFS storage.
- Verify the intended uploader identity model and whether wallet ownership claims must be cryptographically bound to the uploader.

## Overall result

Four actionable findings were identified in this source-only review: one high-severity configuration issue and three medium-severity authorization/transport concerns. Several impacts depend on deployment controls or product requirements and need validation. Static review cannot prove the rest of the project is vulnerability-free.
