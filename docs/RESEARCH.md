# RESEARCH

## Revision

X-Men 2: Clone Wars, Genesis / Mega Drive, USA release v1.0. The session adapter in this kit is platform-independent and does not depend on a specific emulator or port.

## Method

The session adapter was designed as an original coordination layer for cooperative multiplayer. It manages party membership, character switching, special moves, stage progression, using synthetic data only. No reverse engineering of the game binary was performed for this kit.

## Observations

X-Men 2: Clone Wars supports cooperative multiplayer concepts that this kit extends to 2-4 players. The session adapter tracks party membership, ready state, and host migration. Confidence is high for the session coordination logic because it is fully testable in isolation.

## Provenance

All code in src/ and tests/ is original work created for this kit. No decompiled game logic, assembly, memory contents, byte sequences, or proprietary assets were used. The kit is licensed under 0BSD.
