<p align="center">
  <img src="images/banner.png" alt="AWS Client VPN with mutual certificate authentication" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Client%20VPN-FF9900?logo=amazonaws&logoColor=white" alt="AWS Client VPN">
  <img src="https://img.shields.io/badge/Auth-Mutual%20Certificate-2f6feb" alt="Mutual certificate authentication">
  <img src="https://img.shields.io/badge/PKI-Easy--RSA%203.2.7-555" alt="Easy-RSA">
  <img src="https://img.shields.io/badge/Region-us--east--1-232f3e" alt="us-east-1">
  <img src="https://img.shields.io/badge/Status-Working-2da44e" alt="Status">
</p>

# AWS Client VPN: Mutual Certificate Authentication

A hands-on lab that builds a standalone AWS Client VPN on a personal AWS account: a dedicated VPC, a private PKI created with Easy-RSA, a server certificate imported into AWS Certificate Manager (ACM), and a Client VPN endpoint that uses mutual certificate authentication.

The end-to-end test from the Windows client completed successfully: the client connects to the endpoint with mutual certificate authentication. [Common issues and checks](#5-common-issues-and-checks) collects the problems that can come up in this setup and how to verify each layer, and [Verification](#6-verification) shows how to confirm the working connection.

---

## Table of contents

1. [Summary](#1-summary)
2. [Architecture and design](#2-architecture-and-design)
3. [Implementation](#3-implementation)
4. [Client connection test](#4-client-connection-test)
5. [Common issues and checks](#5-common-issues-and-checks)
6. [Verification](#6-verification)
7. [Security and cleanup](#7-security-and-cleanup)
8. [Repository structure](#8-repository-structure)
9. [Skills demonstrated](#9-skills-demonstrated)

---

## 1. Summary

| Item | Status |
|---|---|
| VPC and subnet | Created, Available |
| PKI (CA, server and client certificates) | Created with Easy-RSA |
| ACM server certificate | Imported, status Issued |
| Client VPN endpoint | Created, State: Available |
| Authorization rule (`10.50.0.0/16`) | Active |
| Client connection test | Connected successfully |

## 2. Architecture and design

<p align="center">
  <img src="images/architecture.png" alt="Traffic path from the Windows client through the Client VPN endpoint to the VPC" width="100%">
</p>

Traffic path: Windows client (VPN profile + client certificate) → AWS Client VPN endpoint (TLS, mutual authentication) → authorization rule and routes → VPC `10.50.0.0/16` → private resources.

| Parameter | Value |
|---|---|
| Region | `us-east-1` (N. Virginia) |
| VPC CIDR | `10.50.0.0/16` |
| Client IPv4 CIDR | `172.16.0.0/22` |
| Authentication | Mutual certificate (same private CA for server and client) |
| Endpoint transport | TCP, port 443 |
| Split tunnel | Enabled |
| Connection logging | Disabled during the lab |

## 3. Implementation

### 3.1 VPC and subnet

A dedicated VPC with CIDR `10.50.0.0/16` and one subnet in `us-east-1a`. The VPC state is Available and DNS resolution is enabled.

![VPC resource map](images/vpc-vpc.png)

*Figure 1: VPC `10.50.0.0/16` (Available) with its subnet and route table in the resource map.*

### 3.2 Private PKI with Easy-RSA

Easy-RSA 3.2.7 was used to create a private certificate authority and the certificates needed for mutual authentication. The server certificate uses the common name `server`, which the client profile also checks (`verify-x509-name server name`).

Initialize the PKI and build the CA:

```bash
./easyrsa init-pki
./easyrsa build-ca nopass
```

![PKI initialized and CA creation started](images/pki-init-ca.png)

*Figure 2: PKI initialized and CA creation started.*

![CA created and server certificate generation started](images/pki-ca-server-cert.png)

*Figure 3: CA created with common name `client-vpn-ca`, then server certificate generation started.*

Server certificate:

```bash
./easyrsa --san=DNS:server build-server-full server nopass
```

![Server certificate issued](images/pki-server-cert.png)

*Figure 4: Server certificate issued (common name and SAN: `server`).*

Client certificate:

```bash
./easyrsa build-client-full group-a1-client nopass
```

![Client certificate issued](images/pki-client-cert.png)

*Figure 5: Client certificate issued for `group-a1-client`.*

> **Note:** the `INCOMPLETE Inline file` warning in Figures 4 and 5 refers to Easy-RSA's optional OpenVPN inline file, which needs a TLS key. It does not affect the certificates used with AWS Client VPN.

### 3.3 Server certificate in ACM

The server certificate, its private key and the CA certificate (as chain) were imported into ACM in `us-east-1`. The certificate shows status Issued, type Imported, and is in use by the endpoint.

![ACM imported certificate](images/acm-server-cert.png)

*Figure 6: Imported server certificate in ACM (status Issued, domain: `server`).*

### 3.4 Client VPN endpoint

The endpoint uses the imported certificate as both the server certificate and the client root certificate. This is supported because both certificates were issued by the same CA. The endpoint is Available.

![Client VPN endpoint details](images/client-vpn-endpoint.png)

*Figure 7: Client VPN endpoint details (Available, TCP port 443, client CIDR `172.16.0.0/22`, split tunnel enabled).*

### 3.5 Authorization rule

An authorization rule allows VPN clients to reach the lab VPC (destination `10.50.0.0/16`). The rule is Active.

![Authorization rule](images/authorization-rule.png)

*Figure 8: Authorization rule for `10.50.0.0/16` in Active state.*

## 4. Client connection test

The downloaded client configuration was imported into the AWS VPN Client as the profile `client-vpn`, together with the client certificate and key.

<p align="center">
  <img src="images/vpn-client-add-profile.png" alt="Adding the client-vpn profile" width="60%">
</p>

*Figure 9: Adding the `client-vpn` profile in AWS VPN Client.*

Connecting with the `client-vpn` profile completes successfully, and the client reaches the Connected state.

## 5. Common issues and checks

Issues that can come up with this setup, and how to check each layer:

| Symptom | What to check | Notes |
|---|---|---|
| "TLS key negotiation failed to occur within 60 seconds" | Endpoint transport protocol | Recreate the endpoint with TCP/443 if UDP/443 is blocked or unreliable on the client network |
| Connection times out on one network | Try another network, for example a mobile hotspot | Rules out local network or ISP interference |
| Client rejects the profile | Look for invalid `--cert` / `--key` lines or an OpenSSL text dump pasted into the config | Embed the client certificate and key inline in the profile |
| Certificate errors | Validate with `openssl`: the client certificate should verify against the CA, and the private key should match the certificate | Confirms the PKI material is consistent |
| `INCOMPLETE Inline file` warning from Easy-RSA | Nothing to fix | Refers to Easy-RSA's optional OpenVPN inline file, which needs a TLS key; it does not affect AWS Client VPN certificates |
| Still not connecting | Endpoint hostname resolution, TCP 443 reachability, and the endpoint's connection logs in CloudWatch | Confirms the endpoint is reachable and shows how far the handshake gets |

## 6. Verification

The connection was established successfully from the Windows client with the `client-vpn` profile.

Ways to confirm a working Client VPN connection:

- The AWS VPN Client shows the Connected state for the profile.
- `ipconfig` (or `ipconfig /all`) shows a VPN adapter with an address from the client CIDR `172.16.0.0/22`.
- Access to a private resource in the lab VPC `10.50.0.0/16` works over the tunnel, for example:

```powershell
Test-NetConnection <private-ip> -Port 80
```

## 7. Security and cleanup

- The CA private key (`ca.key`) was kept local and was **not** imported into AWS.
- The client configuration file contains the client private key. **Do not share it or commit it** to source control. The included `.gitignore` blocks the usual key, certificate and profile files.
- Screenshots in this repository have the AWS account ID and local file paths redacted.
- The Client VPN endpoint is billed hourly while it exists. Delete it after the lab, then remove the VPC resources and the imported ACM certificate if they are no longer needed.

## 8. Repository structure

```text
.
├── README.md
├── .gitignore
└── images/
    ├── banner.png
    ├── architecture.png
    ├── vpc-vpc.png
    ├── pki-init-ca.png
    ├── pki-ca-server-cert.png
    ├── pki-server-cert.png
    ├── pki-client-cert.png
    ├── acm-server-cert.png
    ├── client-vpn-endpoint.png
    ├── authorization-rule.png
    └── vpn-client-add-profile.png
```

## 9. Skills demonstrated

- Designing an isolated VPC for remote access
- Building a private PKI with Easy-RSA and importing certificates into ACM
- Configuring an AWS Client VPN endpoint with mutual certificate authentication
- Troubleshooting mutual-authentication VPN connections with OpenVPN logs, `openssl` checks and transport options (UDP vs TCP)
- Documenting a complete implementation from design to a verified working connection

---

**Author:** Marwan Hassan
