# Security Review

**Review date:** 2026-12-14  
**Repository:** `image_steganography`  
**Review type:** Read-only source review

## Scope and limitations

Reviewed the Flask backend, upload/steganography processing, IPFS and blockchain integrations, Solidity contract, React frontend, Docker configuration, and dependency manifests. No application code, tests, network requests, or deployment endpoints were executed or probed.

The review was performed against commit `fe5e334` plus the current working tree. The working tree was already dirty. In particular, `Dockerfile` was untracked during the review, so its finding below applies to that local Docker configuration if it is used for deployment; it is not part of the recorded commit baseline.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | [backend/app.py](backend/app.py#L473), [Dockerfile](Dockerfile#L49-L51) | 473; 49-51 | Flask debug mode is enabled while the Docker configuration exposes port 5000 and starts the app directly. If reachable by untrusted clients, the interactive debugger and detailed tracebacks can disclose sensitive information; remote code execution exposure depends on runtime reachability and debugger protections. | 9/10 |

### 1. Flask debug mode in the container entrypoint

`backend/app.py` starts Flask with `debug=True` and binds to `0.0.0.0`. The local Dockerfile exposes port 5000 and runs `python backend/app.py`, so this configuration can be used as the container's server entrypoint. Flask's development debugger is not suitable for production: an untrusted client able to reach it may receive detailed tracebacks and sensitive diagnostic information. The review did not establish whether the deployment publishes this port to an untrusted network, nor whether the debugger is externally reachable; therefore, remote exploitability is **needs validation**, not confirmed.

**Recommended remediation:** Disable debug mode for production, run the app with a production WSGI server, and ensure the service is not exposed directly to untrusted networks. Keep local development debug behavior separate from the production container configuration.

## Validation required

- Check the actual deployment configuration to determine whether port 5000 is published or otherwise reachable by untrusted clients.
- Verify the production process does not enable Flask's debugger or reloader and is started by a production WSGI server.

## Overall result

One high-severity security misconfiguration was identified in the reviewed local configuration. The reachability-dependent impact requires deployment validation. No other actionable vulnerabilities were substantiated by this read-only review; this is not proof that the reviewed code is vulnerability-free.
