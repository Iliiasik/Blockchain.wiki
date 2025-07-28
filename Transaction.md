<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Introduction</h2>
<p>The <strong>Transaction</strong> is the fundamental building block of value transfer in the blockchain system. Each transaction represents a movement of cryptocurrency between wallets, containing inputs (sources) and outputs (destinations) of funds.</p>
<hr>
<h2>Transaction Structure</h2>
<pre><code class="language-go">type Transaction struct {
    ID   []byte
    Vin  []TXInput
    Vout []TXOutput
}
</code></pre>
<h3>Fields Overview:</h3>
<h4><code inline="">ID ([]byte)</code></h4>
<ul>
<li>Hash of the transaction</li>
<li>Calculated from all transaction data</li>
<li>Acts as a unique identifier</li>
</ul>
<h4><code inline="">Vin ([]TXInput)</code></h4>
<ul>
<li>List of transaction inputs</li>
<li>References previous transaction outputs</li>
<li>Contains unlocking scripts (signatures)</li>
</ul>
<h4><code inline="">Vout ([]TXOutput)</code></h4>
<ul>
<li>List of transaction outputs</li>
<li>Specifies new owners of the funds</li>
<li>Contains locking scripts (conditions)</li>
</ul>
<hr>
<h2>Input/Output Structures</h2>
<h3>TXInput</h3>
<pre><code class="language-go">type TXInput struct {
    Txid      []byte
    Vout      int
    Signature []byte
    PubKey    []byte
}
</code></pre>
<p>Represents an input spending a previous output:</p>
<ul>
<li><strong>Txid:</strong> Transaction ID containing the output</li>
<li><strong>Vout:</strong> Index of the output in that transaction</li>
<li><strong>Signature:</strong> Cryptographic proof of ownership</li>
<li><strong>PubKey:</strong> Public key matching the signature</li>
</ul>

<h3>TXOutput</h3>
<pre><code class="language-go">type TXOutput struct {
    Value      int
    PubKeyHash []byte
}
</code></pre>
<p>Represents an output creating new funds:</p>
<ul>
<li><strong>Value:</strong> Amount of cryptocurrency</li>
<li><strong>PubKeyHash:</strong> Hash of recipient's public key</li>
</ul>
<hr>
<h2>Core Functions</h2>
<h3><code inline="">IsCoinbase</code></h3>
<p>Identifies coinbase transactions (miner rewards):</p>
<pre><code class="language-go">func (tx Transaction) IsCoinbase() bool
</code></pre>
<p>Coinbase transactions have:</p>
<ul>
<li>Exactly one input</li>
<li>Null Txid and Vout = -1</li>
<li>No signature required</li>
</ul>

<h3><code inline="">Serialize</code></h3>
<p>Converts transaction to binary format:</p>
<pre><code class="language-go">func (tx Transaction) Serialize() []byte
</code></pre>
<ul>
<li>Uses gob encoding</li>
<li>Essential for hashing and storage</li>
</ul>

<h3><code inline="">Hash</code></h3>
<p>Computes transaction ID:</p>
<pre><code class="language-go">func (tx *Transaction) Hash() []byte
</code></pre>
<ul>
<li>Uses SHA-256 on serialized data</li>
<li>Excludes existing ID during calculation</li>
</ul>
<hr>
<h2>Cryptographic Operations</h2>
<h3><code inline="">Sign</code></h3>
<p>Signs all transaction inputs:</p>
<pre><code class="language-go">func (tx *Transaction) Sign(privKey ecdsa.PrivateKey, prevTXs map[string]Transaction)
</code></pre>
<p>Process:</p>
<ol>
<li>Creates trimmed copy (removes signatures)</li>
<li>Sets PubKey to referenced output's PubKeyHash</li>
<li>Generates ECDSA signatures for each input</li>
</ol>

<h3><code inline="">Verify</code></h3>
<p>Validates transaction signatures:</p>
<pre><code class="language-go">func (tx *Transaction) Verify(prevTXs map[string]Transaction) bool
</code></pre>
<p>Checks:</p>
<ul>
<li>Signature matches referenced output</li>
<li>Public key hashes match</li>
<li>Proper elliptic curve cryptography</li>
</ul>
<hr>
<h2>Transaction Creation</h2>
<h3><code inline="">NewCoinbaseTX</code></h3>
<p>Creates miner reward transaction:</p>
<pre><code class="language-go">func NewCoinbaseTX(to, data string, subsidy int) *Transaction
</code></pre>
<ul>
<li>Special transaction with no real inputs</li>
<li>Contains arbitrary data (e.g., genesis message)</li>
<li>Output goes to miner's address</li>
</ul>

<h3><code inline="">NewUTXOTransaction</code></h3>
<p>Creates standard value transfer:</p>
<pre><code class="language-go">func NewUTXOTransaction(from, to string, amount int, UTXOSet *UTXOSet) (*Transaction, error)
</code></pre>
<p>Process:</p>
<ol>
<li>Finds spendable outputs for sender</li>
<li>Creates inputs spending those outputs</li>
<li>Creates outputs to recipient and change</li>
<li>Signs all inputs</li>
</ol>
<hr>
<h2>UTXO Model Explained</h2>
<p>The system uses the Unspent Transaction Output (UTXO) model:</p>
<ul>
<li>Funds are represented as outputs</li>
<li>Each output can only be spent once</li>
<li>Inputs must reference unspent outputs</li>
<li>Balance = sum of all UTXOs for an address</li>
</ul>

<h3>Visualization</h3>
<pre>
Transaction 1:
  Output 0: 10 BTC to Alice
  Output 1: 5 BTC to Bob

Transaction 2 (spending):
  Input: Refers to Transaction 1 Output 0
  Output 0: 8 BTC to Ada Wong
  Output 1: 2 BTC change to Leon S. Kennedy
</pre>
<hr>
<h2>Security Considerations</h2>
<ul>
<li>ECDSA signatures prevent fund theft</li>
<li>UTXO model prevents double spending</li>
<li>Hash integrity protects transaction data</li>
<li>PubKeyHash provides recipient anonymity</li>
</ul>

<h2>Summary of Components</h2>
<table>
  <thead>
    <tr><th>Component</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td>TXInput</td><td>Spends existing outputs with proof</td></tr>
    <tr><td>TXOutput</td><td>Creates new spendable funds</td></tr>
    <tr><td>Sign</td><td>Creates cryptographic proof</td></tr>
    <tr><td>Verify</td><td>Validates transaction integrity</td></tr>
  </tbody>
</table>
</body></html>
</body>
</html>