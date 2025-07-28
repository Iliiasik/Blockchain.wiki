<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Introduction</h2>
<p>The <strong>Blockchain</strong> is the fundamental data structure that maintains the entire transaction history in a cryptographically secure, immutable chain. This implementation provides a complete blockchain system with transaction handling, mining capabilities, and persistent storage using BoltDB.</p>
<hr>
<h2>Blockchain Structure</h2>
<pre><code class="language-go">type Blockchain struct {
    tip []byte
    Db  *bolt.DB
}
</code></pre>
<h3>Fields Overview:</h3>
<h4><code inline="">tip ([]byte)</code></h4>
<ul>
<li>
<p>Hash of the latest block in the chain</p>
</li>
<li>
<p>Acts as a pointer to the current head of the chain</p>
</li>
<li>
<p>Essential for quickly accessing the most recent state</p>
</li>
</ul>
<h4><code inline="">Db (*bolt.DB)</code></h4>
<ul>
<li>
<p>Handle to the embedded key-value database</p>
</li>
<li>
<p>Provides persistent storage for all blocks</p>
</li>
<li>
<p>Uses <a href="https://github.com/boltdb/bolt" target="_blank">BoltDB</a> (Learn about BoltDB)</p>
</li>
</ul>
<div class="note">
<strong>Note:</strong> While this implementation uses BoltDB, Bitcoin Core uses LevelDB for its optimized performance with blockchain workloads.
</div>
<hr>
<h2>Database Structure</h2>
<h3>Storage Organization</h3>
<p>The blockchain is stored in a key-value format with:</p>
<ul>
<li>Each block stored by its hash as the key</li>
<li>A special "l" key storing the tip (last block hash)</li>
</ul>
<pre><code>blocksBucket:
  [block_hash] -> serialized_block
  ["l"] -> last_block_hash
</code></pre>
<hr>
<h2>Core Functions</h2>
<h3><code inline="">CreateBlockchain</code></h3>
<p>Initializes a new blockchain with genesis block:</p>
<pre><code class="language-go">func CreateBlockchain(address string, subsidy int, targetBits int) (*Blockchain, error)
</code></pre>
<p>Steps:</p>
<ol>
<li>Checks for existing blockchain</li>
<li>Creates coinbase transaction</li>
<li>Generates genesis block</li>
<li>Initializes database structure</li>
<li>Stores genesis block and sets tip</li>
</ol>
<h3><code inline="">NewBlockchain</code></h3>
<p>Loads existing blockchain from storage:</p>
<pre><code class="language-go">func NewBlockchain() (*Blockchain, error)
</code></pre>
<ul>
<li>Verifies blockchain database exists</li>
<li>Retrieves last block hash</li>
<li>Returns initialized Blockchain instance</li>
</ul>
<hr>
<h2>Block Management</h2>
<h3><code inline="">MineBlock</code></h3>
<p>Adds new block to the chain:</p>
<pre><code class="language-go">func (bc *Blockchain) MineBlock(transactions []*Transaction, currentBits int) *Block
</code></pre>
<p>Process:</p>
<ol>
<li>Validates all transactions</li>
<li>Gets previous block hash and difficulty</li>
<li>Creates and mines new block</li>
<li>Stores block in database</li>
<li>Updates tip pointer</li>
</ol>
<hr>
<h2>Transaction Handling</h2>
<h3><code inline="">FindTransaction</code></h3>
<p>Searches for transaction across entire chain:</p>
<pre><code class="language-go">func (bc *Blockchain) FindTransaction(ID []byte) (Transaction, error)
</code></pre>
<ul>
<li>Uses blockchain iterator</li>
<li>Searches blocks in reverse order</li>
<li>Returns first matching transaction found</li>
</ul>
<h3><code inline="">FindUTXO</code></h3>
<p>Calculates unspent transaction outputs:</p>
<pre><code class="language-go">func (bc *Blockchain) FindUTXO() map[string]TXOutputs
</code></pre>
<ul>
<li>Tracks all UTXOs and spent outputs</li>
<li>Essential for wallet balance calculation</li>
<li>Forms basis of the UTXO set</li>
</ul>
<hr>
<h2>Verification System</h2>
<h3><code inline="">SignTransaction</code></h3>
<p>Signs transaction inputs:</p>
<pre><code class="language-go">func (bc *Blockchain) SignTransaction(tx *Transaction, privKey ecdsa.PrivateKey)
</code></pre>
<h3><code inline="">VerifyTransaction</code></h3>
<p>Validates transaction authenticity:</p>
<pre><code class="language-go">func (bc *Blockchain) VerifyTransaction(tx *Transaction) bool
</code></pre>
<p>Checks performed:</p>
<ul>
<li>Input signatures match outputs</li>
<li>No double spending</li>
<li>Proper cryptographic proofs</li>
<li>Coinbase transactions are exempt</li>
</ul>
<hr>
<h2>Iterator Pattern</h2>
<h3><code inline="">Iterator</code></h3>
<p>Creates blockchain traversal object:</p>
<pre><code class="language-go">func (bc *Blockchain) Iterator() *BlockchainIterator
</code></pre>
<p>Typical usage:</p>
<pre><code>iter := bc.Iterator()
for {
    block := iter.Next()
    // Process block
    if len(block.PrevBlockHash) == 0 {
        break // Reached genesis
    }
}
</code></pre>
<hr>
<h2>Architectural Insights</h2>
<h3>Linked List Structure</h3>
<ul>
<li>Blocks form cryptographic chain via hashes</li>
<li>Append-only modification pattern</li>
<li>Tamper-evident through hash linkages</li>
</ul>
<h3>Comparison with Bitcoin Core</h3>
<table>
  <thead>
    <tr><th>Feature</th><th>This Implementation</th><th>Bitcoin Core</th></tr>
  </thead>
  <tbody>
    <tr><td>Database</td><td>BoltDB</td><td>LevelDB</td></tr>
    <tr><td>Block Storage</td><td>Key-value pairs</td><td>Custom format</td></tr>
    <tr><td>UTXO Handling</td><td>In-memory scans</td><td>Optimized UTXO set</td></tr>
  </tbody>
</table>
<hr>
<h2>Summary of Responsibilities</h2>
<table>
  <thead>
    <tr><th>Component</th><th>Primary Responsibility</th></tr>
  </thead>
  <tbody>
    <tr><td>Blockchain</td><td>Coordinates block storage and chain management</td></tr>
    <tr><td>BoltDB</td><td>Provides persistent block storage</td></tr>
    <tr><td>Iterator</td><td>Enables chain traversal</td></tr>
    <tr><td>UTXO Set</td><td>Tracks spendable outputs</td></tr>
  </tbody>
</table>
<hr>
<h2>Security Implications</h2>
<ul>
<li>Cryptographic hashes ensure immutability</li>
<li>Proof-of-work prevents spam and tampering</li>
<li>Digital signatures authenticate transactions</li>
<li>Merkle trees enable efficient verification</li>
</ul>
<p>This implementation demonstrates the core principles of blockchain technology while maintaining simplicity. Real-world systems add optimizations like specialized databases, network layers, and consensus protocols.</p>
</body></html><!--EndFragment-->
</body>
</html>