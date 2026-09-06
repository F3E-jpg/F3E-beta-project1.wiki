At its core, the IEX engine relies on three architectural pillars that work harmoniously to implement automatic hyperlinks:

Block-Based Units:

The engine doesn't treat text as silent files or entire pages, but rather decomposes data into smaller text blocks. Each block has a unique ID, allowing it to be referenced and managed as an independent node within the conceptual tree.

Two-Way Link Graph:

When block A references block B, a one-way link isn't simply recorded. The engine automatically updates the Link Graph to record the relationship in reverse, ensuring that block B is fully aware of all the blocks it references (backlinks) without any manual intervention.

Transclusion Engine:

Instead of copying and duplicating text between documents, the engine dynamically "injects" the original text from its source. Any change to the parent block is immediately reflected in all its callback locations, eliminating copy scattering and preserving data integrity.

4. Future Roadmap

Given the availability of resources and software development efforts, the project aims to expand towards the following:

Embedded HTTP API Development:

Transforming the kernel into a lightweight local server that allows browsers and external applications to query data and links via JSON.

Local-first Persistence:
Building a sequential storage layer to store blocks and link tables on the hard drive in lightweight, fast-reading text formats.

Peer-to-Peer Sync:
Exploring the possibility of linking different IEX kernels across multiple machines in a decentralized manner to implement the vision of a fully open network.