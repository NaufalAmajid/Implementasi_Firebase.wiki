# Technical Design Document
***
### [Incremental Game]

<br><br>
Template Version history1<br>
Content version history2<br>
Table of Content3<br>
1Introduction4<br>
2Technical Overview4<br>
2.1Target System Requirements4<br>
2.2Tools Used4<br>
2.3Engines & Middleware5<br>
2.4File Format5<br>
2.5Technical Code5<br>
3Technical Feature5<br>
3.1Feature A5<br>
3.2Feature B6<br>
4Technical Design6<br>
4.1System Architecture6<br>
4.2Class Diagram7<br>
4.3Database Diagram8<br>
5Administrative Data8<br>
5.1Server8<br>
5.2Database8<br>
<br><br>

### <b>1.Introduction<b>
<p>
&emsp; Incremental Game merupakan sebuah casual clicker game di mana player diharuskan untuk terus melakukan click pada gambar coint dan sekelilingnya untuk mendapatkan point lebih banyak guna membuka archivement dengan harga point tertentu jika dan meningkatkan level archivement untuk mendapatkan point lebih banyak saat melakukan clicker. Game ini akan mengimplementasikan rumus matematik di dalamnya, serta mengimplementasikan konsep inheritance dalam Object-Oriented Programming (OOP).
</p>
&emsp;<b>1.1 Purpose & Objective</b>
<p>
&emsp; &emsp; &emsp; Incremental Game ditargetkan untuk pemain casual, terutama kepada orang disaat mereka merasa suntuk atau merasa bosan. Didalam incremental game tidak ada &emsp; &emsp; targat utama melainkan pemain hanya terus melakukan clicker untuk mendapatkan lebih banyak point guna meningkatkat level dan membuak archivement. Ketika &emsp; &emsp; &emsp; pemain terus melakukan click pada coint dan point terus bertambah pemain dapat meningkatkan level archivement yang dimiliki akan tetapi ada achievement yang &emsp; &emsp; &emsp; belum terbuka, pemain dapat membukanya jika pada archivement tersebut terdapat sebuah tanda yaitu berupa bergantinya warna archivement.<br>
&emsp; &emsp; &emsp; Saat level acheivement ditingkatkan maka pendapatan point pada saat click juga akan bertambah dan saat achievement baru telah dibuka maka point akan &emsp; &emsp; &emsp; &emsp; bertambah sesuai dengan achievement baru yang telah terbuka.<br>
&emsp; &emsp; &emsp; Untuk upgrade level achievement maka pemain harus membayar dengan harga point yang sudah ditentukan semakin meningkatnya level achievement maka &emsp; &emsp; &emsp; &emsp; semakin meningkat juga harga untuk upgrade levelnya.
</p>
&emsp;<b>1.2 Project Scope</b>
<p>
<br>
&emsp;Pada game ini akan diimplementasikan fitur-fitur berikut:
 <ul>
  <li>Melakukan clicker pada image coint</li>
  <li>Audio effect</li>
  <li>Upgrade level archivement dan membuka archivement baru</li>
  <li>menampilkan pop up untuk membuka archivement baru</li>
  <li>Sistem Auto Collect pada incremental game</li>
 </ul>
</p>
<br>
<h3><b>2.Technical Overview</b></h3>
&emsp;<b>2.1 Target System Requirements</b><br><br>
&emsp; &emsp; &emsp; <b>Platform/OS:</b> Android 4.1 API Level 16 <br>
&emsp; &emsp; &emsp; <b>RAM:</b> 512 MB <br><br>

&emsp;<b>2.2 Tools Used</b>
<table>
<tr>
<td><b>Users</b></td>
<td><b>Tool</b></td>
<td><b>Use</b></td>
</tr>
<tr>
<td><b>Prog</b></td>
<td><b>Java SDK</b></td>
<td><b>Jdk_16.0.2</b></td>
</tr>
<tr>
<td><b>Prog</b></td>
<td><b>Unity</b></td>
<td><b>Ver 2018.3.3f1</b></td>
</tr>
<tr>
<td><b>Prog</b></td>
<td><b>Visual Studio Code</b></td>
<td><b>Ver 1.60</b></td>
</tr>
</table>
<br>
&emsp;<b>2.3 Engines & Middleware</b><br><br>
<p>
&emsp; &emsp; Game ini akan dibuat dengan menggunakan Unity2D game engine dan untuk membuat script digunakannya IDE Visual Studio Code atau Visual Studio
</p><br>
&emsp;<b>2.4 File Format</b><br>
<table>
<tr>
<td><b></b></td>
<td><b></b></td>
<td><b></b></td>
</tr>
<tr>
<td><b>Asset</b></td>
<td><b>.png</b></td>
<td><b>Image yang digunakan dalam game</b></td>
</tr>
<tr>
<td><b>Script</b></td>
<td><b>.cs</b></td>
<td><b>Game Script</b></td>
</tr>
</table>
<br>
&emsp;<b>2.5 Technical Code</b>
<table>
<tr>
<td><b></b></td>
<td><b></b></td>
</tr>
<tr>
<td><b>Platform : </b></td>
<td><b>Android Mobile</b></td>
</tr>
<tr>
<td><b>Programming Language</b></td>
<td><b>C#</b></td>
</tr>
</table>
<br>

<h3><b>3.Technical Feature</b></h3>

&emsp;<b>3.1 Mengatur Sprites Agar Terlihat Rapi</b>
<p>
&emsp; &emsp; Mengatur sprite panel yang untuk dijadikan background agar terlihat rapi dan dan tidak menampilkan semua ukuran sprite
</p><br>
&emsp; &emsp; &emsp; <b><i>3.1.1 Solution 1</i></b>
<p>
&emsp; &emsp; &emsp; &emsp; &emsp; Memilih sprite-sprite yang akan dijadikan background lalu pada bagian inspector terdapat menu Sprite Editor lalu ubah value bordernya menjadi sesuai yang &emsp; &emsp; &emsp; &emsp;diinginkan.
Setelah itu pilih Apply untuk mengimplementasikannya 
</p>
&emsp; &emsp; &emsp; <b>Selected Implementation</b>
<p>
&emsp; &emsp; &emsp; &emsp; &emsp; Hal ini berguna untuk membuat nine-sliced sprite, maksudnya adalah ketika sprite ditarik, gambar yang ditarik hanyalah bagian tengah nya saja, sedangkan &emsp; &emsp; &emsp; &emsp; bagian pinggiran akan dipertahankan.
</p><br>

&emsp;<b>3.2 Menampilkan Upgrade Level Archivement</b>
<p>
&emsp; &emsp; Saat pemain akan melakukan melakukan upgrade archivement maka diharapkan ada sebuah tanda yang diperuntukkan agar pemain mengetahui kalau &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; archivement itu dapat diupgrade
</p><br>
&emsp; &emsp; &emsp; <b><i>3.2.1 Solution 1  </i></b>
<p>
&emsp; &emsp; &emsp; &emsp; &emsp; Menggunakan UI yang disable dan mengganti warna yang berbeda dengan UI yang baru di Clocked setelah point mencapai cost yang telah ditentukan untuk &emsp; &emsp; &emsp; &emsp; upgrade achievement maka UI Clocked akan berubah ke UI Unclocked
</p>
&emsp; &emsp; &emsp; <b><i>3.2.2 Solution 2 </i></b>
<p>
&emsp; &emsp; &emsp; &emsp; &emsp; Menambahkan Script untuk menampilkan UI unclocked jika point telah mencapai Cost yang ditentukan untuk Upgrade Archivementnya, Script ini akan di atur &emsp; &emsp; &emsp; &emsp; oleh ResourceController dan untuk script ketentuan Cost dan point akan ada didalam GameManager
</p>
&emsp; &emsp; &emsp; <b>Selected Implementation</b>
<p>
&emsp; &emsp; &emsp; &emsp; &emsp; Untuk mengatur mengenai tentang Cost dan Point akan dilakukan didalam GameManager hal ini dilakukan untuk mempermudah dalam &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; mengimplementasikan Cost dan Point pada saat akan digunakan pada class lain, dan untuk menampilkan UI mengenai Cost dan Point akan dilakukan oleh &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; ResourceController.
</p>
<br>

<h3><b>4.Technical Design</b></h3>

&emsp;<b>4.1 Class Diagram</b><br>

![](https://blogger.googleusercontent.com/img/a/AVvXsEhcd63MXpYj_MiJbQG0FE31GY477Xo5aZkCL7mF8xGo8zg3fZdpseVtYPgOirOfPqA3cLCifGUifDpwyUUpB490NCHOwdDKth8C7_lschUKticGfIrmC4aetJbVJAwps1HU3rJEAqyrFOG1LbMKLEMOBBeFkqytd00-B2XWlw0KVAX7NmH5qi1OMD1mdQ=w587-h517)<br>

&emsp;<b>4.2 Activity Diagram</b><br>
![](https://blogger.googleusercontent.com/img/a/AVvXsEhUTA581v9_SdCYxVB1vP9hD9ppRZ5gNaaDasEEA9QScfPkN2DUGBDjMGxFnVU9hQqUnoBUshRxGiLcYYzfeBuTHt1dZr3Nt0aB6S66GbGbUFdNjBK9CdBIkU4eYfr7aDLUOdj_t2G6EOoYIB41Rw0KVavngAZ5d5yWRLc2FFSZSp4xQIphqzzFMlH4EQ=w751-h751)<br>

<h3><b>5.Administrative Data</b></h3>
&emsp;<b>5.1 Server</b><br>
<table>
<tr>
<th>Item</th>
<th>Value</th>
<th>Note</th>
</tr>

<tr>
<td>Host IP</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Domain name</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Username</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Password</td>
<td></td>
<td></td>
</tr>


</table><br><br>

&emsp;<b>5.2 Database</b><br>
<table>
<tr>
<th>Item</th>
<th>Value</th>
<th>Note</th>
</tr>

<tr>
<td>Host IP</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Domain name</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Domain name</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Serve Username</td>
<td></td>
<td></td>
</tr>

<tr>
<td>Serve Password</td>
<td></td>
<td></td>
</tr>

<tr>
<td>DB Username</td>
<td></td>
<td></td>
</tr>

<tr>
<td>DB Password</td>
<td></td>
<td></td>
</tr>
</table><br><br>

&emsp;<b>5.3 Other</b><br>
<table>
<tr>
<th>Item</th>
<th>Value</th>
<th>Note</th>
</tr>

<tr>
<td>Google store account </td>
<td>Firebase</td>
<td>Cloud</td>
</tr>

<tr>
<td>Apple developer id </td>
<td></td>
<td></td>
</tr>

<tr>
<td>Username</td>
<td>naufalamajid@gmail.com</td>
<td></td>
</tr>

<tr>
<td>Password</td>
<td>naufalamajid12345</td>
<td></td>
</tr>


</table>