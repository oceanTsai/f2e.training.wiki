<html><head></head><body><p>Node.js 本身 <strong>並不依賴特定 Python 版本</strong>，但是在 <strong>編譯某些原生套件（native addons / npm modules with C++ bindings）</strong> 時，會需要 Python。</p>
<p>這裡整理對應情況：</p>
<hr>
<h2>1️⃣ Node.js 與 Python 的關係</h2>
<ul>
<li>
<p><strong>Node.js 核心</strong> → 不需要 Python，純 JavaScript。</p>
</li>
<li>
<p><strong>Node 原生套件編譯（npm install 包含 node-gyp）</strong> → 需要 Python 2.7 或 Python 3.x（node-gyp 3.8+ 支援 Python 3.6+）。</p>
</li>
</ul>
<blockquote>
<p><code inline="">node-gyp</code> 是 Node 的原生模組編譯工具，會在安裝某些套件時用到 Python。</p>
</blockquote>
<hr>
<h2>2️⃣ 建議版本</h2>

Node.js 版本 | Python 建議版本 | 備註
-- | -- | --
Node.js 14+ | Python 3.6+ | node-gyp 已支援 Python 3
Node.js 16+ | Python 3.6+ | 建議使用 Python 3.8+
Node.js 18 / 20 | Python 3.8+ | 最新 LTS Node.js 對 Python 3 支援最好


<hr>
<h2>3️⃣ 確認 Node 使用的 Python</h2>
<pre><code class="language-bash">node -p "require('node-gyp').findPython()"
</code></pre>
<blockquote>
<p>會列出 node-gyp 偵測到的 Python 路徑。</p>
</blockquote>
<p>或者直接查看 npm config：</p>
<pre><code class="language-bash">npm config get python
</code></pre>
<hr>
<h2>4️⃣ 小結</h2>
<ul>
<li>
<p>Node.js <strong>本身不依賴 Python</strong>。</p>
</li>
<li>
<p><strong>原生套件編譯時才用到 Python</strong>，建議 Python 3.8+。</p>
</li>
<li>
<p>使用 <strong>mise / pyenv / system Python</strong> 都可以，只要 node-gyp 可以找到路徑。</p>
</li>
</ul>
<hr>
