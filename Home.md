## JWT (JSON Web Token)
adalah sebuah URL yang dikemas dengan aman untuk mewakili klaim transaksi 2 buah party. Klaim-nya sendiri di encode menjadi JSON object sebagai tandatangan digital mengunakan JWS (JSON Web Signature).

**Requirement:**
<ol>
<li>jdk 1.8x</li>
<li>Maven 3.x</li>
<li>Tomcat 8.x<br/><i>Web Server Simulator</i></li>
</ol>
<p>
**Project Library:**<br/>
<ol>
<li><b>JwtObject</b><br/>Berupa object-object yang akan dipakai oleh Client & Server</li>
<li><b>JwtClient</b><br/>Object Client untuk generate token</li>
<li><b>JwtServer</b><br/>Object Server untuk validasi token</li>
</ol>

***
<ol>
<li><b>Client (JwtClient)</b><br/>Object ini yang akan digunakan oleh client untuk men-generate token, yang nanti-nya akan di kirim ke server sebagai request.<p/></li>
<li><b>Server (JwtServer)</b><br/>Object yang digunakan server untuk melakukan validasi terhadap token yang dikirim oleh client.<br/>Berikut validasi yang dilakukan:
<ul>
<li>token format (signingInput: &lt;header&gt;.&lt;claim&gt;)</li>
<li>signature</li>
<li>query string (qsh)</li>
<li><i>(optional)</i> the issuer of the claim (iss)</li>
<li>expiration token</li>
</ul>
</li>
</ol>
***
## Simulator
<ol>
<li><b>Client Simulator</b><br/><b>Feature:</b>
<ul>
<li>Generate Token (JwtClient)</li>
<li>POST data ke Server, bisa menggunakan Postman untuk Chrome</li>
</ul>
<b>Setup:</b>
<ul>
<li>Parameter<br/>Terbagi menjadi 2, yaitu:
<ol>
<li>Parameter untuk token</li>
<li>Parameter untuk transaksi</li>
</ol>
</li>
<li>URL<br>Berikut Bagian-bagian yang harus di setup:
<ol>
<li>Constanta<br/>BASE_URL, CONTEXT_PATH & USER_AGENT</li>
<li>Buat class baru dengan meng-implement class IssuerKey untuk register key/identitas project</li>
<li>UrlContextPathModel, <i>mis. url target server: http://localhost:8080/webServer/cekToken/baru/</i>
<ul>
<li>BaseUrl<br/><i>Domain url, mis: http://localhost:8080</i></li>
<li>ContextPath<br/><i>Context path url, mis: /webServer</i></li>
<li>ApiPath<br/>uri target, mis: /cekToken/baru</li>
<li>Method,<br/>Method transaksi(POST, GET, PUT, DELETE)<br/><i>Gunakan Enumeration dari MethodEnum</i></li>
<li>Key,<br/><i>identity project</i></li>
<li>ExpiresAt,<br/>Kadaluarsa token, dalam second dengan type data long</li>
</ul>
</li>
</ol>
</li>
</ul>
</li>
<li><b>Web Server Simulator</b><br/><b>Feature:</b>
<ul>
<li>Validasi Request</li>
<li>Validasi Token (JwtServer)</li>
<li>Output Result</li>
</ul>
<b>Setup</b>
<ul>
<li>Key,<br/>key/identitas project</li>
<li>ConstantaVariable, <br/>DEFAULT_SHARED_KEY</li>
<li>Output transaksi</li>
</ul>
</li>
</ol>

***

Referensi: 
[Understanding JWT](https://developer.atlassian.com/static/connect/docs/latest/concepts/understanding-jwt.html)