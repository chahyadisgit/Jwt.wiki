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
### Simulator
<ol>
<li><b>Client Simulator</b><br/>Feature:
<ul>
<li>Generate Token (JwtClient)</li>
<li>POST data ke Server, bisa menggunakan Postman untuk Chrome</li>
</ul>
</li>
<li><b>Web Server Simulator</b><br/>Feature:
<ul>
<li>Validasi Request</li>
<li>Validasi Token (JwtServer)</li>
<li>Output Result</li>
</ul>
</li>
</ol>

***

Referensi: 
[Understanding JWT](https://developer.atlassian.com/static/connect/docs/latest/concepts/understanding-jwt.html)