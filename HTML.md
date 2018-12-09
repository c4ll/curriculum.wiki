# HTML Hypertext Markup Language

---

## Daftar Isi

1. Pengantar
2. Obyektif
3. Prasyarat
4. Alat (Tool)
5. Sintaksis dan Tata Bahasa
6. Tipografi
7. Tautan (Link)
8. Grafis dan Video
9. Tabel
10. Form
11. Topografi
12. HTML5
13. Aksesibilitas
14. Proyek
15. Sertifikasi
16. Referensi

---

## 1. Pengantar
1. **Definisi**

> Hypertext Markup Language (HTML) adalah bahasa markup standar untuk membangun berbagai halaman dan aplikasi web.

 
> HTML berserta dengan Cascading Style Sheets (CSS) and JavaScript membentuk satu kesatuan sebagai landasan teknologi World Wide Web. 
2. **Contoh Website**
> www.facebook.com <br>
> www.google.com <br>
> www.instagram.com <br>
> www.youtube.com <br>
3. **Peta Teknologi**
---

## 2. Obyektif
## 3. Prasyarat
## 4. Alat (Tool)

---

## 5. Sintaksis dan Tata Bahasa
1. **Struktur dan Hierarki**

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Website Pribadi Saya</title>
    </head>
    <body>
        <h4>Tentang Saya</h4>
        <h5>Belajar Coding</h5>
        <h5>Proyek</h5>
        <h5>Kontak Saya</h5>
    </body>
</html>
```
> #### Tentang Saya <br>
> ##### Belajar Coding <br>
> ##### Proyek <br>
> ##### Kontak Saya <br>

2. **Tag**
> Tag Terhubung (Paired Tag)
```html
<!-- Ini adalah contoh-contoh dari Tag Terhubung atau Paired Tag -->
<h1>Ini adalah kepala website saya</h1>
<p>Ini adalah paragraf</p>
```
> Tag Tidak Terhubung (Unpaired Tag)
```html
<!-- Ini adalah contoh-contoh dari Tag Tidak Terhubung atau Unpaired Tag -->
<img>
<br>
<hr>

<!-- Ini adalah contoh-contoh dari Tag Tidak Terhubung atau Unpaired Tag juga -->
<img />
<br />
<hr />
```
> Tag Bersarang (Nested Tag)
```html
<!-- Ini adalah contoh dari Tag Bersarang atau Nested Tag. -->
<p>
    <img src="doraemon.jpg">
</p>
```
3. **Tag dengan Atribut**
```html
<!-- These are tags with attributes -->
<p class="blue">...</p>
<img src="doraemon.jpg" alt="This is image of Doraemon">
```
4. **Comment**
```html
<!DOCTYPE html>
<html>
    <head>
        <title>This is a title</title>
    </head>
    <body>
        <!-- This is one line comment -->
        <p>This is first paragraph.</p>

        <!-- 
        This is multiple line comment 
        This is multiple line comment 
        -->
        <p>This is second paragraph.</p>
     </body>
</html>
```

---

## 6. Tipografi
1. **Heading**
```html
<!-- These are headings -->
<h1>H1 Heading 1</h1>
<h2>H2 Heading 2</h2>
<h3>H3 Heading 3</h3>
<h4>H4 Heading 4</h4>
<h5>H5 Heading 5</h5>
<h6>H6 Heading 6</h6>
```
2. **Paragraf**
```html
<!-- This is a paragraph -->
 <p>TML was made by the World Wide Web Consortium (W3C). There are 
    several versions of HTML. As of September 2018,  the current 
    standard of HTML is dubbed HTML 5 and is specifically at version 5.2.</p>
```
3. **List**
```html
<!-- This is an example of ordered list -->
<ol>
    <li>The Solar System</li>
    <li>Sun</li>
    <li>Mercury</li>
    <li>Venus</li>
    <li>Earth</li>
    <li>Mars</li>
    <li>Jupiter</li>
    <li>Saturn</li>
    <li>Uranus</li>
    <li>Neptune</li>
    <li>Pluto</li>
    <li>Comets</li>
</ol>
```

```html
<!-- This is an example of un-ordered list -->
<ul>
    <li>Some of the Programming Languages</li>
    <li>Python</li>
    <li>Ruby</li>
    <li>JavaScript</li>
    <li>PHP</li>
    <li>Go</li>
</ul>
```

```html
<!-- This is an example of nested list -->
<ol>
    <li>
        Back-end Programming Language
        <ul>
            <li>JAVA</li>
            <li>PHP</li>
            <li>Python</li>
            <li>Ruby</li>
        </ul>
    </li>
    <li>
        Front-end Programming Language
        <ul>
            <li>HTML/CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>
</ol>
```
4. **Blockquote**
```html
<!-- This is an example of blockquote -->
<blockquote>
    Education is the most powerful weapon which you can use to change the world.
    ~Nelson Mandela
<blockquote>
```
5. **Inline Tag**
```html
<!-- This is a link -->
<a href="https://google.com">This is a link</a>

<!-- This is an italic text -->
<em>This is an italic text</em>

<!-- This is a bold text -->
<strong>This is a bold text</strong>

<!-- This is a link -->
<a href="https://google.com">
    <strong>
        <em>This is a link, italic and bold text</em>
    </strong>
</a>
```

---
## 7. Tautan (Link)
```html
<!-- These are example of external links -->
This link goes to <a href="https://facebook.com">Facebook</a>
This link goes to <a href="https://google.com">Google</a>
```

```html
<!-- These are example of internal links -->
This is link goes to <a href="about-us.html">About Us</a> page
This is link goes to <a href="contact-us.html">Contact Us</a> page
```
## 8. Grafis dan Video
1. **Tipe Gambar**
2. **Tag Gambar**
```html
<!-- This is a .jpg image -->
<img src="doraemon.jpg">

<!-- This is a .png image -->
<img src="doraemon.png">

<!-- This is a .gif image -->
<img src="doraemon.gif">
```
3. **Tautan (Link) Gambar**
```html
<!-- This is a link with image -->
<a href="http://google.com">
    <img src="doraemon.jpg">
</a>
```
4. **Video Embedded**
```html
<!-- This is an embedded video from YouTube -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/EjKuY7ql4Ug" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
```
---
## 9. Tabel
1. Tabel Sederhana
```html
<!-- One row one column -->
<table>
    <tr>
        <td>1</td>
    </tr>
</table>
```

```html
<!-- Two rows two columns -->
<table>
    <tr> 
        <td>Harry Potter</td>
        <td>J. K. Rowling</td>
    </tr>
    <tr>
        <td>Da Vinci Code</td>
        <td>Dan Brown</td>
    </tr>
</table>
```
2. Tabel Kompleks
```html
<table>
    <thead>
        <tr>
            <th>No</th>
            <th>Title</th>
            <th>Author</th>
        </tr>
    <thead>
    <tbody>
        <tr> 
            <td>1</td>
            <td>Harry Potter</td>
            <td>J. K. Rowling</td>
        </tr>
        <tr> 
            <td>2</td>
            <td>Da Vinci Code</td>
            <td>Dan Brown</td>
        </tr>
        <tr> 
            <td>3</td>
            <td>Chicken Soup for the Soul</td>
            <td>Some Authors</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td></td>
            <td>Total</td>
            <td>3 books</td>
        </tr>
    <tfoot> 
</table>
```
---
## 10. Form
1. Form
2. Label
3. Input
4. Radio
5. Checkbox
6. Textarea
7. Select dan Option
8. Button 
9. Form Full
---
## 11. Topografi
## 12. HTML5
## 13. Aksesibilitas
## 14. Proyek
## 15. Sertifikasi
## 16. Referensi

