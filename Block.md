<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Introduction (OLD DATA v1.3.1)</h2>
<p>In any blockchain system, the <strong>Block</strong> is the core data structure. Blocks are responsible for storing valuable data—in most cases, this means <strong>transactions</strong>. For instance, Bitcoin blocks store validated financial transactions that form the backbone of the cryptocurrency. In addition to transactions, blocks also contain technical metadata such as timestamps, cryptographic hashes, and proof-of-work.</p>
<p>This section will explore the structure and key functions related to blocks in our blockchain implementation.</p>
<hr>
<h2>Block Structure</h2>
<pre><code class="language-go">type Block struct {
    Timestamp     int64
    Transactions  []*Transaction
    PrevBlockHash []byte
    Hash          []byte
    Nonce         int
    Bits          int
}
</code></pre>
<h3>Fields Overview:</h3>
<h4><code inline="">Timestamp (int64)</code></h4>
<ul>
<li>
<p>Unix timestamp (seconds since Jan 1, 1970)</p>
</li>
<li>
<p>Ensures chronological order of blocks</p>
</li>
<li>
<p>Important for:</p>
<ul>
<li>
<p>Tracking transaction history</p>
</li>
<li>
<p>Difficulty adjustments in mining</p>
</li>
<li>
<p>Preventing manipulation of block order</p>
</li>
</ul>
</li>
</ul>
<h4><code inline="">Transactions ([]*Transaction)</code></h4>
<ul>
<li>
<p>List of pointers to transactions included in the block</p>
</li>
<li>
<p>Contains:</p>
<ul>
<li>
<p>Regular user transactions</p>
</li>
<li>
<p>Coinbase transaction (miner's reward)</p>
</li>
</ul>
</li>
<li>
<p>Order affects Merkle root and block hash</p>
</li>
<li>
<p>All transactions must be valid</p>
</li>
</ul>
<h4><code inline="">PrevBlockHash ([]byte)</code></h4>
<ul>
<li>
<p>Hash of the previous block in the chain</p>
</li>
<li>
<p>Provides cryptographic linkage between blocks</p>
</li>
<li>
<p>Guarantees immutability of the chain</p>
</li>
<li>
<p>Empty in the case of the <strong>genesis block</strong></p>
</li>
</ul>
<h4><code inline="">Hash ([]byte)</code></h4>
<ul>
<li>
<p>Hash of the current block</p>
</li>
<li>
<p>Computed from block header and transactions</p>
</li>
<li>
<p>Used to identify the block and verify its integrity</p>
</li>
</ul>
<h4><code inline="">Nonce (int)</code></h4>
<ul>
<li>
<p>Number used once for Proof-of-Work</p>
</li>
<li>
<p>Adjusted to meet the difficulty requirement</p>
</li>
<li>
<p>Found by miners through brute-force</p>
</li>
</ul>
<h4><code inline="">Bits (int)</code></h4>
<ul>
<li>
<p>Mining difficulty (target bits)</p>
</li>
<li>
<p>Defines how hard it is to find a valid block hash</p>
</li>
<li>
<p>Higher values mean higher difficulty</p>
</li>
</ul>
<hr>
<h2>Block Creation</h2>
<h3><code inline="">NewBlock</code></h3>
<p>Creates and mines a new block:</p>
<pre><code class="language-go">func NewBlock(transactions []*Transaction, prevBlockHash []byte, targetBits int) *Block
</code></pre>
<p>Steps:</p>
<ol>
<li>
<p>Initializes a block with the current timestamp and metadata</p>
</li>
<li>
<p>Instantiates Proof-of-Work for the block</p>
</li>
<li>
<p>Executes mining loop to find a valid nonce and hash</p>
</li>
<li>
<p>Returns the mined block</p>
</li>
</ol>
<h3><code inline="">NewGenesisBlock</code></h3>
<p>Creates the first block of the chain (no previous hash):</p>
<pre><code class="language-go">func NewGenesisBlock(coinbase *Transaction, targetBits int) *Block
</code></pre>
<ul>
<li>
<p>Accepts only a coinbase transaction</p>
</li>
<li>
<p>Calls <code inline="">NewBlock</code> with an empty previous hash</p>
</li>
</ul>
<hr>
<h2>Transactions Hashing</h2>
<h3><code inline="">HashTransactions</code></h3>
<p>Generates a Merkle root hash of all transactions:</p>
<pre><code class="language-go">func (b *Block) HashTransactions() []byte
</code></pre>
<ul>
<li>
<p>Serializes each transaction</p>
</li>
<li>
<p>Builds a Merkle tree from serialized data</p>
</li>
<li>
<p>Returns root hash of the Merkle tree</p>
</li>
</ul>
<p>Advantages:</p>
<ul>
<li>
<p>Verifiable transaction integrity</p>
</li>
<li>
<p>Fixed-size output regardless of transaction count</p>
</li>
<li>
<p>Supports efficient inclusion proofs</p>
</li>
</ul>
<hr>
<h2>Serialization Functions</h2>
<h3><code inline="">Serialize</code></h3>
<p>Converts a block to binary for storage/transmission:</p>
<pre><code class="language-go">func (b *Block) Serialize() []byte
</code></pre>
<ul>
<li>
<p>Uses <code inline="">gob</code> encoding to serialize block fields</p>
</li>
</ul>
<h3><code inline="">DeserializeBlock</code></h3>
<p>Restores a block from binary:</p>
<pre><code class="language-go">func DeserializeBlock(d []byte) *Block
</code></pre>
<ul>
<li>
<p>Uses <code inline="">gob</code> decoding</p>
</li>
</ul>
<hr>
<h2>Merkle Tree</h2>
<h3><code inline="">NewMerkleTree</code></h3>
<p>Builds a Merkle tree from transaction hashes:</p>
<pre><code class="language-go">func NewMerkleTree(data [][]byte) *MerkleTree
</code></pre>
<ul>
<li>
<p>Duplicates last item if number of transactions is odd</p>
</li>
<li>
<p>Recursively hashes child nodes into a parent</p>
</li>
<li>
<p>Returns tree with root node containing final hash</p>
</li>
</ul>
<h3><code inline="">NewMerkleNode</code></h3>
<p>Creates a Merkle node:</p>
<pre><code class="language-go">func NewMerkleNode(left, right *MerkleNode, data []byte) *MerkleNode
</code></pre>
<ul>
<li>
<p>Leaf: hash of transaction data</p>
</li>
<li>
<p>Internal: hash of concatenated children</p>
</li>
</ul>
<h2>Merkle Tree: Purpose and Structure</h2>

<p>The <strong>Merkle Tree</strong> is a binary tree of hashes built from the transaction data of a block. It provides a compact and secure way to verify whether a specific transaction is included in a block — without needing to process every transaction.</p>

<h3>Why use a Merkle Tree?</h3>
<ul>
  <li><strong>Efficiency:</strong> Reduces the size of data that needs to be checked or transmitted for verifying a transaction.</li>
  <li><strong>Security:</strong> Ensures that no transaction can be modified without changing the entire Merkle root.</li>
  <li><strong>Scalability:</strong> Makes it possible to verify inclusion proofs (SPV clients) without downloading the full block.</li>
</ul>

<h3>Basic Idea:</h3>
<p>Each leaf node is the hash of a transaction. Parent nodes are hashes of the concatenated child nodes. This continues recursively until a single root hash is obtained — the Merkle Root.</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd091e9d-578a-44ba-ad58-f0713865fd69" width="400" alt="Merkle Tree">
</p>

<p align="center">
  <a href="https://www.bitpanda.com/academy/en/lessons/everything-you-need-to-know-about-merkle-trees/">
    Learn about Merkle Tree
  </a>
</p>


<p>If there's an odd number of transactions, the last hash is duplicated to complete the level</p>

<hr>

<h2>Code Overview</h2>

<h3><code>NewMerkleTree(data [][]byte)</code></h3>
<p>Builds a full Merkle tree from the given data slices.</p>
<ul>
  <li>Duplicates the last transaction if odd count</li>
  <li>Hashes leaf nodes individually</li>
  <li>Iteratively combines them in pairs up the tree</li>
  <li>Returns a <code>MerkleTree</code> with a root node</li>
</ul>

<h3><code>NewMerkleNode(left, right *MerkleNode, data []byte)</code></h3>
<p>Creates a Merkle node.</p>
<ul>
  <li><strong>Leaf Node:</strong> Takes <code>data</code> and hashes it with SHA-256</li>
  <li><strong>Internal Node:</strong> Concatenates left and right child <code>Data</code>, then hashes</li>
</ul>

<hr>

<h2>Merkle Tree in the Block</h2>

<h3><code>func (b *Block) HashTransactions()</code></h3>
<p>Generates the Merkle root of all block transactions. This hash becomes part of the block’s Proof-of-Work data.</p>
<ul>
  <li>Serializes each transaction into bytes</li>
  <li>Builds a Merkle tree</li>
  <li>Returns the root hash from <code>mTree.RootNode.Data</code></li>
</ul>

<p>This mechanism ensures <strong>data integrity</strong> for all transactions. Any attempt to modify a transaction will invalidate the Merkle root and hence the block hash.</p>

<hr>

<h2>Summary</h2>

<table>
  <thead>
    <tr><th>Component</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><code>NewMerkleTree</code></td><td>Builds full Merkle tree from transactions</td></tr>
    <tr><td><code>NewMerkleNode</code></td><td>Constructs leaf or internal node</td></tr>
    <tr><td><code>HashTransactions</code></td><td>Returns Merkle root for use in PoW</td></tr>
  </tbody>
</table>

<hr>
<p>This design reflects how real-world blockchains (like Bitcoin) secure and verify transaction data at scale, allowing for simplified payment verification and efficient auditing.</p>

<hr>
<h2>Proof-of-Work (PoW)</h2>
<h3><code inline="">NewProofOfWork</code></h3>
<p>Initializes mining for a block:</p>
<pre><code class="language-go">func NewProofOfWork(b *Block, bits int) *ProofOfWork
</code></pre>
<ul>
<li>
<p>Calculates difficulty target from <code inline="">bits</code></p>
</li>
</ul>
<h3><code inline="">prepareData</code></h3>
<p>Prepares data for hashing:</p>
<pre><code class="language-go">func (pow *ProofOfWork) prepareData(nonce int) []byte
</code></pre>
<p>Includes:</p>
<ul>
<li>
<p>Previous block hash</p>
</li>
<li>
<p>Merkle root</p>
</li>
<li>
<p>Timestamp</p>
</li>
<li>
<p>Difficulty bits</p>
</li>
<li>
<p>Current nonce</p>
</li>
</ul>
<h3><code inline="">Run</code></h3>
<p>Executes mining loop:</p>
<pre><code class="language-go">func (pow *ProofOfWork) Run() (int, []byte)
</code></pre>
<ul>
<li>
<p>Brute-force search for a valid hash</p>
</li>
<li>
<p>Returns the successful nonce and hash</p>
</li>
</ul>
<h3><code inline="">Validate</code></h3>
<p>Validates a block's proof-of-work:</p>
<pre><code class="language-go">func (pow *ProofOfWork) Validate() bool
</code></pre>
<ul>
<li>
<p>Recomputes hash using saved nonce</p>
</li>
<li>
<p>Verifies it meets the difficulty target</p>
</li>
</ul>
<hr>

<h2>Summary of Responsibilities</h2>

Component | Responsibility
-- | --
Block | Stores transactions, timestamp, and metadata
ProofOfWork | Handles mining and validation
MerkleTree | Verifies transaction integrity
Serialization | Enables network transmission and persistence


<hr>
<h2>Code security implications</h2>
<ul>
<li>
<p>Hashing and PoW ensure block immutability</p>
</li>
<li>
<p>Merkle roots provide efficient transaction validation</p>
</li>
<li>
<p>Serialization/deserialization allows block transport and replay</p>
</li>
</ul>
<p>This implementation mirrors the foundational principles of Bitcoin and similar cryptocurrencies—decentralization, immutability, and cryptographic security.</p></body></html><!--EndFragment-->
</body>
</html>