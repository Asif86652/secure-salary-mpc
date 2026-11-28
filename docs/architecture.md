# Architecture and data flow

## Current implementation
The Streamlit UI submits three salaries to one Python process. That process generates participant key pairs, splits each salary with Shamir Secret Sharing, encrypts peer shares, simulates share exchange, aggregates corresponding shares, reconstructs the total, and returns total and average.

## Architecture diagram

    Streamlit UI ----> Python protocol orchestrator <---- FastAPI demo API
                              |       |       |
                            Shamir   ECDH    ECDSA
                              |       |
                         AES-GCM encrypted share exchange
                              |
                    Aggregate shares and reconstruct sum
                              |
                       Total and average to UI

## Data flow

    Salary 1 -> Shamir split --+
    Salary 2 -> Shamir split --+-> Encrypt peer shares -> Verify/decrypt
    Salary 3 -> Shamir split --+                         -> Aggregate by index
                                                          -> Reconstruct sum
                                                          -> Calculate average

## Sequence
1. Streamlit submits the three demo inputs.
2. Orchestrator generates ephemeral ECDH and ECDSA keys and a session ID.
3. Each simulated participant creates Shamir shares.
4. Peer shares are encrypted with pairwise keys and AES-GCM.
5. Receivers authenticate and decrypt incoming shares.
6. Each participant's shares are aggregated by index.
7. The three aggregate shares reconstruct the total.
8. The UI displays the total and average.

Participants are simulated in one process. A true distributed target requires separate participant processes, authenticated public-key enrollment, TLS-protected transport, and no coordinator receiving plaintext salaries or all private keys. The diagrams describe the current system, not that future target.
