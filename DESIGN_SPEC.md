# Pandu - Design Specification

## 1. Overview
Pandu is a local-first, decentralized-friendly expense management application. It allows friends to create groups and track shared expenses. The application prioritizes client-side data ownership and privacy, using a server strictly for authentication and as a temporary, encrypted relay.

## 2. Architecture

### 2.1. High-Level Diagram
- **Frontend (Svelte):** Primary source of truth. Stores all data locally (IndexedDB/Local Storage). Handles all business logic, encryption/decryption, and UI.
- **Backend (NestJS):** Acts as a "Mailbox" relay and authentication provider. It does not see plaintext expense data.
- **Database (SQLite):** Used by the server for:
    - User Identity (Wallet Address <-> Username <-> Public Key)
    - Temporary Sync Buffer (Stores encrypted messages for specific recipients, purged after 30 days)

### 2.2. Technology Stack
- **Frontend:** Svelte
- **Backend:** NestJS
- **Database:** SQLite
- **Authentication:** Ethereum Wallet Signature (SIWE) + JWT
- **Encryption:** End-to-End (E2E) using asymmetric encryption (e.g., NaCl/libsodium).

## 3. Core Features & Logic

### 3.1. Authentication & Identity
1.  **Connect Wallet:** User connects Ethereum wallet.
2.  **Sign Message:** Frontend requests signature to authenticate.
3.  **Profile Creation:**
    -   User picks a unique `username`.
    -   User generates a local **Encryption Key Pair** (Public/Private).
    -   *Note:* The Private key stays on the device (or encrypted in local storage). The Public key is published to the server.
4.  **Login:** Server verifies signature -> issues JWT.

### 3.2. Group Management
-   **Create Group:** User creates a group locally.
-   **Add Members:** User inputs `username`. Frontend fetches the `public_key` for that username from the server.

### 3.3. Expense Management
-   **Structure:**
    -   `Title`: String
    -   `Amount`: Decimal
    -   `Currency`: Enum (USD, INR, EUR) - *Expenses are tracked and calculated per currency.*
    -   `PaidBy`: Array of `{ userId, percentage }`
    -   `SplitAmong`: Array of `{ userId, percentage }`
    -   `Timestamp`: UTC (Used for Last Write Wins)
-   **Scope:** The system is strictly for tracking expenses. Explicit "Settle Up" transaction logic is not required for MVP (users can just add an expense named "Payment" if they wish to record one, but the system treats it as data).

### 3.4. Data Synchronization (The Mailbox Model)
-   **Encryption Strategy (E2E):**
    -   When User A adds an expense involving User B:
        1.  User A's client fetches User B's **Public Key**.
        2.  User A's client encrypts the expense data specifically for User B.
        3.  User A's client also encrypts a copy for themselves (User A) to sync across their own potential future devices.
-   **Sending (Push):**
    -   Client sends an array of `Messages` to the server: `[{ recipient_id: B, payload: EncryptedData }, { recipient_id: A, payload: EncryptedData }]`.
-   **Server Storage:**
    -   Server stores these messages in a `SyncMessages` table.
    -   **Retention:** A cron job deletes messages where `created_at` > 30 days.
-   **Receiving (Pull):**
    -   User B requests "Messages for Me".
    -   Server returns encrypted payloads.
    -   User B's client decrypts them using B's **Private Key**.
-   **Conflict Resolution:**
    -   Strategy: **Last Write Wins (LWW)** based on the client-side timestamp inside the encrypted payload.

### 3.5. Data Recovery
-   **Standard:** Data relies on the local device. If the server purges data (after 30 days) and the user loses their device, **data is permanently lost**.
-   **Future Scope:** Peer-to-Peer recovery (asking a friend/group member to re-share the group data).

## 4. API Routes

### Auth
-   `POST /auth/nonce`: Get a nonce for signing.
-   `POST /auth/login`: Verify signature, return JWT.
-   `POST /users/register`: Register `username` and `public_key`.

### Users
-   `GET /users/:username/key`: Get the Public Key for a user (to send them encrypted data).

### Sync
-   `POST /sync/inbox`: Upload encrypted messages for specific recipients.
-   `GET /sync/outbox`: Retrieve messages waiting for the current user.
-   `POST /sync/ack`: Acknowledge receipt (optional, to allow server to delete fetched messages earlier or mark as read).

## 5. Data Models (Server - SQLite)

**Users**
-   `id`: UUID
-   `wallet_address`: String (Unique)
-   `username`: String (Unique)
-   `public_key`: String (For E2E encryption)
-   `created_at`: Timestamp

**SyncMessages**
-   `id`: UUID
-   `recipient_user_id`: UUID (FK -> Users.id)
-   `sender_user_id`: UUID (FK -> Users.id)
-   `encrypted_payload`: Text/Blob
-   `created_at`: Timestamp

## 6. System Flow Diagram

```mermaid
flowchart TB
    subgraph Auth["🔐 Authentication Flow"]
        A1[Connect Wallet] --> A2[Sign Message]
        A2 --> A3{New User?}
        A3 -->|Yes| A4[Pick Username + Generate Key Pair]
        A4 --> A5[Register with Server]
        A3 -->|No| A6[Login → Get JWT]
        A5 --> A6
    end

    subgraph Local["📱 Client (Local-First)"]
        L1[IndexedDB / Local Storage]
        L2[Business Logic]
        L3[Encryption/Decryption]
    end

    subgraph Sync["🔄 Data Sync (Mailbox Model)"]
        S1[User A adds expense] --> S2[Fetch User B's Public Key]
        S2 --> S3[Encrypt for B + Encrypt for A]
        S3 --> S4[POST to /sync/inbox]
        S4 --> S5[(Server: SyncMessages)]
        S5 --> S6[User B: GET /sync/outbox]
        S6 --> S7[Decrypt with Private Key]
        S7 --> S8[Merge using LWW]
    end

    subgraph Server["☁️ Server (Relay Only)"]
        SV1[(SQLite)]
        SV2[Users Table]
        SV3[SyncMessages Table]
        SV4[30-day Purge Cron]
    end

    Auth --> Local
    Local <--> Sync
    Sync <--> Server
```

## 7. Known Loopholes & Problems

| # | Issue | Severity | Description |
|---|-------|----------|-------------|
| **1** | **Data Loss Risk** | 🔴 Critical | If user loses device AND 30 days pass → **permanent data loss**. No backup mechanism exists in MVP. |
| **2** | **Key Management** | 🔴 Critical | Private key stored locally. No key recovery or backup strategy. Lost key = can't decrypt synced data. |
| **3** | **Multi-Device Sync Gap** | 🟠 High | User A encrypts for "themselves" but there's no mechanism to share the private key across devices securely. How does Device 2 decrypt messages? |
| **4** | **LWW Conflict Issues** | 🟠 High | Last Write Wins is naive—concurrent edits on the same expense result in silent data loss. No merge strategy or version vector. |
| **5** | **Clock Skew** | 🟡 Medium | LWW relies on client timestamps. Devices with incorrect clocks can overwrite newer data with older data. |
| **6** | **No Expense Deletion** | 🟡 Medium | Spec doesn't define how to delete/undo expenses. LWW doesn't handle tombstones. |
| **7** | **Group Key Missing** | 🟡 Medium | Each expense is encrypted per-recipient. With 10 members, one expense = 10 encrypted copies. No shared **group key** for efficiency. |
| **8** | **Member Removal** | 🟡 Medium | How to remove a member from a group? They still have historical data and their public key was used. No mention of key rotation. |
| **9** | **API Naming Confusion** | 🟢 Low | `POST /sync/inbox` sends TO others, `GET /sync/outbox` receives FROM others—naming is inverted from user perspective. |
| **10** | **No Offline Queue** | 🟢 Low | No mention of queuing changes when offline and syncing when back online. |

## 8. Recommendations

1.  **Add encrypted cloud backup** (e.g., user-encrypted backup to their own storage) or **require device-to-device key transfer** for multi-device.
2.  **Consider CRDTs** instead of LWW for expenses (e.g., add-only sets with soft-delete markers).
3.  **Introduce a shared group symmetric key**, encrypted for each member's public key, to reduce storage overhead.
4.  **Add a key export/import flow** for users to back up their private key securely.
5.  **Define a "soft delete" mechanism** with tombstones for expense removal.
