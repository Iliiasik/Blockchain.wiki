<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Introduction</h2>
<p>The <strong>Wallet</strong> system provides cryptographic key management and address generation for users of the blockchain. It implements elliptic curve cryptography to securely manage digital assets and authorize transactions.</p>
<hr>
<h2>Wallet Structure</h2>
<pre><code class="language-go">type Wallet struct {
    PrivateKey ecdsa.PrivateKey
    PublicKey  []byte
}
</code></pre>
<h3>Fields Overview:</h3>
<h4><code inline="">PrivateKey (ecdsa.PrivateKey)</code></h4>
<ul>
<li>Elliptic Curve Digital Signature Algorithm private key</li>
<li>Used to sign transactions</li>
<li>Must be kept absolutely secret</li>
<li>Uses P-256 curve (secp256r1)</li>
</ul>
<h4><code inline="">PublicKey ([]byte)</code></h4>
<ul>
<li>Corresponding public key</li>
<li>65-byte uncompressed format (04 + X + Y coordinates)</li>
<li>Used to verify signatures</li>
<li>Derived from private key</li>
</ul>
<hr>
<h2>Key Generation</h2>
<h3><code inline="">NewWallet</code></h3>
<p>Creates a new wallet with fresh keypair:</p>
<pre><code class="language-go">func NewWallet() *Wallet
</code></pre>
<p>Process:</p>
<ol>
<li>Generates random private key using crypto/rand</li>
<li>Derives public key from private key</li>
<li>Returns initialized Wallet structure</li>
</ol>
<h3><code inline="">newKeyPair</code></h3>
<p>Internal key generation function:</p>
<pre><code class="language-go">func newKeyPair() (ecdsa.PrivateKey, []byte)
</code></pre>
<ul>
<li>Uses P-256 elliptic curve</li>
<li>Returns both private and public keys</li>
<li>Public key in uncompressed format</li>
</ul>
<hr>
<h2>Address Generation</h2>
<h3><code inline="">GetAddress</code></h3>
<p>Generates human-readable wallet address:</p>
<pre><code class="language-go">func (w Wallet) GetAddress() []byte
</code></pre>
<p>Address creation steps:</p>
<ol>
<li>Hash public key (SHA256 + RIPEMD160)</li>
<li>Add version byte prefix</li>
<li>Calculate checksum (double SHA256)</li>
<li>Encode in Base58</li>
</ol>
<h3>Address Format</h3>
<pre>
[1 byte version][20 byte pubKeyHash][4 byte checksum]
</pre>
<p>Example: "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa" (Bitcoin genesis address)</p>
<hr>
<h2>Key Hashing</h2>
<h3><code inline="">HashPubKey</code></h3>
<p>Creates public key hash:</p>
<pre><code class="language-go">func HashPubKey(pubKey []byte) []byte
</code></pre>
<p>Hashing process:</p>
<ol>
<li>SHA-256 of public key</li>
<li>RIPEMD-160 of SHA-256 result</li>
<li>Produces 20-byte hash</li>
</ol>
<h3><code inline="">checksum</code></h3>
<p>Generates address checksum:</p>
<pre><code class="language-go">func checksum(payload []byte) []byte
</code></pre>
<ul>
<li>Double SHA-256 of payload</li>
<li>First 4 bytes used as checksum</li>
<li>Detects address typos</li>
</ul>
<hr>
<h2>Address Validation</h2>
<h3><code inline="">ValidateAddress</code></h3>
<p>Verifies address correctness:</p>
<pre><code class="language-go">func ValidateAddress(address string) bool
</code></pre>
<p>Validation steps:</p>
<ol>
<li>Base58 decode address</li>
<li>Extract version, payload and checksum</li>
<li>Verify checksum matches</li>
<li>Check length requirements</li>
</ol>
<hr>
<h2>Wallet Management</h2>
<h3>Wallets Structure</h3>
<pre><code class="language-go">type Wallets struct {
    Wallets map[string]*Wallet
}
</code></pre>
<p>Manages collection of wallets with addresses as keys</p>
<h3><code inline="">NewWallets</code></h3>
<p>Initializes wallet collection:</p>
<pre><code class="language-go">func NewWallets() (*Wallets, error)
</code></pre>
<ul>
<li>Loads existing wallets from file</li>
<li>Creates new collection if none exists</li>
</ul>
<h3><code inline="">CreateWallet</code></h3>
<p>Adds new wallet to collection:</p>
<pre><code class="language-go">func (ws *Wallets) CreateWallet() string
</code></pre>
<ul>
<li>Generates new keypair</li>
<li>Adds to wallet map</li>
<li>Returns new address</li>
</ul>
<h3>Persistence</h3>
<p><code inline="">SaveToFile</code> and <code inline="">LoadFromFile</code> handle secure storage:</p>
<ul>
<li>Uses gob serialization</li>
<li>Stores in wallet.dat file</li>
<li>Registers elliptic curve type for proper encoding</li>
</ul>
<hr>
<h2>Security Considerations</h2>
<ul>
<li>Private keys never stored in plaintext</li>
<li>All cryptographic operations use standard libraries</li>
<li>Address checksums prevent typos</li>
<li>File permissions restrict access (0600)</li>
</ul>
<h2>Summary of Components</h2>
<table>
  <thead>
    <tr><th>Component</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td>Wallet</td><td>Manages cryptographic keys</td></tr>
    <tr><td>GetAddress</td><td>Generates payment addresses</td></tr>
    <tr><td>Wallets</td><td>Manages multiple wallet instances</td></tr>
    <tr><td>ValidateAddress</td><td>Verifies address validity</td></tr>
  </tbody>
</table>
</body></html><!--EndFragment-->
</body>
</html>