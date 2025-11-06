flowchart TB
  subgraph OrgA["Org A (Company A)"]
    A_App[App/Web API (EDI svc)]
    A_Signer[Web3Signer / HSM (EOA & Validator)]
    A_RPC[RPC / Tx Node]
    A_V1[Validator #A1]
    A_V2[Validator #A2]
    A_FF[FireFly (optional)]
    A_DB[(Postgres / Object Store)]
    A_S3[S3 / IPFS (encrypted blobs)]

    A_App <-- Sign --> A_Signer
    A_App -- JWT + TLS --> A_RPC
    A_RPC <-- P2P/VPN --> A_V1
    A_RPC <-- P2P/VPN --> A_V2

    A_App -- hashes/tx --> A_RPC
    A_FF -- private data --> A_DB
    A_DB -- payload blobs --> A_S3
  end

  subgraph OrgB["Org B (Company B)"]
    B_App[App/Web API (EDI svc)]
    B_Signer[Web3Signer / HSM (EOA & Validator)]
    B_RPC[RPC / Tx Node]
    B_V1[Validator #B1]
    B_V2[Validator #B2]
    B_FF[FireFly (optional)]
    B_DB[(Postgres / Object Store)]
    B_S3[S3 / IPFS (encrypted blobs)]

    B_App <-- Sign --> B_Signer
    B_App -- JWT + TLS --> B_RPC
    B_RPC <-- P2P/VPN --> B_V1
    B_RPC <-- P2P/VPN --> B_V2

    B_App -- hashes/tx --> B_RPC
    B_FF -- private data --> B_DB
    B_DB -- payload blobs --> B_S3
  end

  Boot[Bootnode (static enode)]
  Boot --- A_V1
  Boot --- A_V2
  Boot --- B_V1
  Boot --- B_V2

  %% Cross-org mesh
  A_V1 <-- P2P over WireGuard/VPC Peering --> B_V1
  A_V2 <-- P2P over WireGuard/VPC Peering --> B_V2
  A_RPC <-- restricted allowlist --> B_RPC

  %% Notes
  classDef note fill:#f6f6f6,stroke:#999,stroke-dasharray: 3 3,color:#333,font-size:12px

  Note1([Consensus: QBFT (≥4 validators), split by org/AZ]):::note
  Note2([RPC: Private only, JWT+TLS; method allowlist]):::note
  Note3([Permissioning: nodes+accounts via permissions_config.toml]):::note
  Note4([Keys: Remote signing (Web3Signer/HSM); no keys in app pods]):::note
  Note5([Data: On-chain hashes/CIDs; encrypted payloads off-chain]):::note

  Note1 --- A_V1
  Note2 --- A_RPC
  Note3 --- A_V2
  Note4 --- A_Signer
  Note5 --- A_DB
