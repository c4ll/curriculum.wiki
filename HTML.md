# HTML Hypertext Markup Language

---

## Table of Content

1. [Introduction](https://github.com/c4ll/curriculum/wiki/HTML#1-introduction)
2. [Objective](https://github.com/c4ll/curriculum/wiki/HTML#2-objective)
3. [Prerequisite](https://github.com/c4ll/curriculum/wiki/HTML#3-prerequisite)
4. [Tool](https://github.com/c4ll/curriculum/wiki/HTML#4-tool)
5. [Syntax and Grammar](https://github.com/c4ll/curriculum/wiki/HTML#5-syntax-and-grammar)
6. [Typography](https://github.com/c4ll/curriculum/wiki/HTML#6-typography)
7. [Link](https://github.com/c4ll/curriculum/wiki/HTML#7-link)
8. [Graphic and Video](https://github.com/c4ll/curriculum/wiki/HTML#8-graphic-and-video)
9. [Table](https://github.com/c4ll/curriculum/wiki/HTML#9-table)
10. [Form](https://github.com/c4ll/curriculum/wiki/HTML#10-form)
11. [Topography](https://github.com/c4ll/curriculum/wiki/HTML#11-topography)
12. [HTML5](https://github.com/c4ll/curriculum/wiki/HTML#12-html5)
13. [Accessibility](https://github.com/c4ll/curriculum/wiki/HTML#13-accessibility)
14. [Project](https://github.com/c4ll/curriculum/wiki/HTML#14-project)
15. [Certification](https://github.com/c4ll/curriculum/wiki/HTML#15-certification)
16. [Reference](https://github.com/c4ll/curriculum/wiki/HTML#16-reference)

---

## 1. Introduction
1. **Definition**

   > Hypertext Markup Language (HTML) adalah bahasa markup standar untuk membangun berbagai halaman dan aplikasi web.
    
2. **Real World Example**
   > www.facebook.com <br>
   > www.google.com <br>
   > www.instagram.com <br>
   > www.youtube.com <br>

3. **Map of Technology**
   > HTML berserta dengan Cascading Style Sheets ([CSS](https://github.com/c4ll/curriculum/wiki/CSS)) dan [JavaScript](https://github.com/c4ll/curriculum/wiki/JavaScript) membentuk satu kesatuan sebagai landasan teknologi World Wide Web. 


   ![html-css-javascript](https://raw.githubusercontent.com/c4ll/c4ll.github.io/master/assets/images/html-css-javascript-layer.png)

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---

## 2. Objective
   - **Siswa bisa memahami dasar fundamental HTML**
   - **Siswa bisa menulis dokumen dalam bahasa HTML**
   - **Siswa memahami dasar membangun halaman web**

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 3. Prerequisite
   * Internet
   * File and Folder System

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 4. Tool
1. **Browser**
  * [Google Chrome](https://www.google.com/chrome/)
  * [Mozilla Firefox](https://www.google.com/chrome/)
  * [Opera](https://www.opera.com/)
2. **Text Editor**
  * [Atom](https://atom.io/)
  * [Brackets](http://brackets.io/)
  * [Sublime Text](https://www.sublimetext.com/)
  * [Visual Studio Code](https://code.visualstudio.com/)
  * [Notepad++](https://notepad-plus-plus.org/)
  * [PSPad](http://www.pspad.com/)
  * [VIM](http://www.vim.org/)
  * [Emacs](https://www.gnu.org/software/emacs/)
3. **Text Editor Online**
  * [CodeAnyWhere](https://codeanywhere.com/)
  * [CodePen](https://codepen.io/)
  * [CodeSandBox](https://codesandbox.io/)
  * [JSFiddle](https://jsfiddle.net/)
  * [LiveWeave](https://liveweave.com/)
  * [StackBlitz](https://stackblitz.com/)
  * [Thimble](https://thimble.mozilla.org/)
4. **IDE**
  * [WebStorm](http://www.jetbrains.com/webstorm/)

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---

## 5. Syntax and Grammar
1. **Structure and Hierarchy**

   `  Sebuah halaman website terdiri dari elemen-elemen HTML yang ditulis dalam struktur dan hierarki tertentu.  `

   ##### _**Exercise:**_
   > Offline:
   > * Buatlah sebuah folder dengan nama **` HTML Exercise `** dan file berjudul **` index.html `** di dalam folder tersebut. <br>
   > * Buka file **` index.html `** dengan menggunakan Text Editor. <br>

   > Online:
   > * Buka Text Editor online dan mulai berlatih. <br>
   > * Simpan hasil latihan dengan file berjudul **` index.html `** di dalam folder baru bernama **` HTML Exercise `**. <br>

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Website Pribadi</title>
      </head>
      <body>
         <h1>Ini adalah Website Saya</h1>
         <h2>Tentang Saya</h2>
         <p>Saya adalah siswa Belajar Coding</p>              
         <h2>Materi Belajar Coding</h2>          
      </body>
   </html> 
   ```
   
   ##### _**Output:**_   
   > # Ini adalah Website Saya 
   > ## Tentang Saya 
   > Saya adalah siswa Belajar Coding
   > ## Materi Belajar Coding
   
   > Bukalah file **` index.html `** melalui browser untuk melihat hasil latihan di atas.

   ##### _**Browser Screenshot:**_
   ![Syntax and Structure](https://github.com/c4ll/curriculum/blob/master/images/html/syntax.png)

   ##### _**Further Reading:**_
   > [Basic HTML-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Anatomy_of_an_HTML_document)
   
   ##### _**ToDo #1:**_
   > Offline:
   > * Buatlah sebuah folder dengan nama **` HTML ToDo `** dan file berjudul **` index.html `** di dalam folder tersebut. <br>
   > * Buka file **` index.html `** dengan menggunakan Text Editor. <br>
   > * Silakan menyalin dan memodifikasi kode dalam bagian _ToDo_ ke dalam **` index.html `** dengan menggunakan Text Editor. <br>

   > Online:
   > * Buka Text Editor online dan silakan menyalin serta memodifikasi kode di bawah ini sesuai keinginan siswa masing-masing. <br>
   > * Simpan salinan _ToDo_ tersebut dengan file berjudul **` index.html `** di dalam folder baru bernama **` HTML ToDo `**. <br>

   > Selamat mengerjakan!

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>
         <div></div>
      </body>
   </html> 
   ```
   
2. **Tag**
   > Semua elemen dokumen HTML dibungkus dan ditulis dengan mencantumkan _Tag_.    
 
   ##### _**Anatomy of Tag:**_
   ![Anatomy of Tag](https://github.com/c4ll/curriculum/blob/master/images/html/tag_anatomy.png)
   
   ##### _**Exercise:**_
   > Paired Tag
  
   ```html
   <!-- Ini adalah contoh-contoh dari Paired Tag -->
   <h2>Tentang Saya</h2>
   <p>Saya adalah siswa Belajar Coding</p>  
   ```

   > Penulisan Paired Tag dimulai dengan **Opening Tag** `<>` dan diakhiri dengan **Closing Tag** `</>`.
   
   ![Tag Breakdown](https://github.com/c4ll/curriculum/blob/master/images/html/tag_breakdown.png)

   ##### _**Further Reading:**_
   > [Paired Tag HTML-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Anatomy_of_an_HTML_element)

   ##### _**Exercise:**_
   > Unpaired Tag 
   ```html
   <!-- Ini adalah contoh-contoh dari Unpaired Tag -->
   <img>
   <br>
   <hr>

   <!-- Ini adalah contoh-contoh dari Unpaired Tag juga -->
   <img />
   <br />
   <hr /> 
   ```

   > Unpaired Tag tidak membutuhkan Tag Pembuka dan Penutup.

   ##### _**Further Reading:**_
   > [Unpaired Tag-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Empty_elements)

   ##### _**Exercise:**_
   > Nested Tag 
   ```html
   <!-- Ini adalah contoh dari Nested Tag. -->
   <p>
      <h2>Saya adalah siswa Belajar Coding</h2>
      <img src="fotoSaya.jpg">
   </p> 
   ```
   ##### _**Browser Screenshot:**_
   ![Nested Tag](https://github.com/c4ll/curriculum/blob/master/images/html/nested_tag.png)

   > Definisi _**Nesting**_ dalam HTML berarti Tag bisa diletakkan berada di _**dalam**_ Tag yang lain.

   ##### _**Further Reading:**_
   > [Nested Tag-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Nesting_elements) 

   ##### _**ToDo #2:**_

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari beberapa 
            kalimat menceritakan secara singkat isi website ini. <br> 
            Berikan tag gambar di bawah paragraf ini</p>
            <img>              
         </div>
      </body>
   </html> 
   ```

3. **Tag's Attribute**
   > Dalam dokumen HTML, atribut dalam tag adalah **_informasi tambahan yang spesifik_** tentang tag tersebut. 

   ![Attribute of Tag](https://github.com/c4ll/curriculum/blob/master/images/html/tag_attribute.png)

   > Tag's Attribute terdiri atas **` Attribute's Name `** dan **` Attribute's Value `**.

   ##### _**Exercise:**_
   ```html
   <!-- Ini adalah contoh Tag with Attribute -->
   <p class="cerita">...</p>
   <img id="fotoSaya" src="fotoSaya.jpg" alt="Ini adalah foto saya"> 
   ```
   **` class `** adalah atribut tag ` <p> ` <br>
   **` alt `** adalah atribut tag ` <img> ` <br>
   **` id `** adalah atribut tag ` <img> `

   **` class `** adalah **` Attribute's Name `** <br>
   **` cerita `** adalah **` Attribute's Value `** <br>
   **` alt `** adalah **` Attribute's Name `** <br>
   **` Ini adalah foto saya `** adalah **` Attribute's Value `**
   
   ![Attribute Name and Value](https://github.com/c4ll/curriculum/blob/master/images/html/attr_name_value.png)

   > Kegunaan **` class `** dan **` id `**  dibahas lebih mendalam pada pembahasan [CSS](https://github.com/c4ll/curriculum/wiki/CSS) dan [JavaScript](https://github.com/c4ll/curriculum/wiki/JavaScript).

   > Selain sebagai informasi tambahan, atribut juga mampu memodifikasi atau mengubah tag, seperti atribut **` style `** yang berhubungan dengan [CSS](https://github.com/c4ll/curriculum/wiki/CSS), atribut **` width `** dan **` height `** untuk mengubah ukuran gambar (image). 

   ##### _**Further Reading:**_
   >  [Tag's Attribute-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Anatomy_of_an_HTML_element)

4. **Comment**
   > Dalam membaca atau menulis elemen-elemen HTML, _**Comment**_ sangat bermanfaat digunakan sebagai: <br>
   > * Informasi atau penjelasan kode yang tertulis. <br>
   > * Perintah untuk mengubah kode. <br>
   > * Penyimpanan kode yang ditulis, tapi belum saat tersebut digunakan atau dijalankan.

   > Isi _**Comment**_ tidak tertera atau muncul dalam tampilan browser serta tidak berpengaruh pada struktur HTML.

   ##### _**Exercise:**_
   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Website Pribadi</title>
      </head>
      <body>
         <!-- Ini adalah One Line Comment. -->
         <!-- Ubahlah Saya dengan nama Anda. -->
         <h1>Ini adalah Website Saya</h1>
         <h2>Tentang Saya</h2>

         <!-- 
         Ini adalah Multiple Line Comment. 
         Ubahlah isi paragraf di bawah ini dengan kalimat
         yang menceritakan siapa Anda. 
         -->
         <p>Saya adalah siswa Belajar Coding</p>              
         <h2>Materi Belajar Coding</h2>          
      </body>
   </html> 
   ```
   ##### _**Further Reading:**_
   > [Comment-HTML.com](https://html.com/tags/comment-tag/)

   ##### _**ToDo #3:**_

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>
         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari 
            beberapa kalimat dan berikan gambar 
            di bawah ini</p>
            <img src="" >
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 6. Typography
1. **Heading**
   > Ada 6 (enam) level heading dalam struktur HTML. Heading lebih sering digunakan sebagai judul konten.

   > H1 (Heading 1) adalah Heading Utama dan H2 (Heading 2) merupakan _sub-heading_.

   ##### _**Exercise:**_
   ```html
   <!-- Ini adalah tipe-tipe Heading -->
   <h1>H1 Heading 1</h1>
   <h2>H2 Heading 2</h2>
   <h3>H3 Heading 3</h3>
   <h4>H4 Heading 4</h4>
   <h5>H5 Heading 5</h5>
   <h6>H6 Heading 6</h6> 
   ```

   ##### _**Output:**_
   > # H1 Heading 1
   >
   > ## H2 Heading 2
   >
   > ### H3 Heading 3
   >
   > #### H4 Heading 4
   >
   > ##### H5 Heading 5
   >
   > ###### H6 Heading 6

   ##### _**Exercise:**_
   ```html
   <h1>Ini adalah Website Saya</h1>
   <h2>Tentang Saya</h2>
   ```

   ##### _**Output:**_
   > # Ini adalah Website Saya <br>
   > ## Tentang Saya

   ##### _**Browser Screenshot:**_
   ![Heading](https://github.com/c4ll/curriculum/blob/master/images/html/heading.png)

   ##### _**Further Reading:**_
   > [Heading-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Headings)

   ##### _**ToDo #4:**_

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar 
            di bawah ini</p>
            <img src="" >
         </div>
      </body>
   </html> 
   ```

2. **Paragraph** 
   > Tag **` <p> `** dalam dokumen digunakan sebagai pembungkus elemen yang berisi sekumpulan teks atau kalimat.

   ##### _**Exercise:**_
   ```html
   <!-- Ini adalah contoh Paragraph -->
   <p>Saya adalah siswa Belajar Coding. Bagi saya, belajar coding merupakan kesempatan langka yang berguna. Saya melakukannya demi pekerjaan dan masa depan. </p>
   ```
   ##### _**Output:**_
   > Saya adalah siswa Belajar Coding. Bagi saya, belajar coding merupakan kesempatan langka yang berguna. Saya melakukannya demi pekerjaan dan masa depan saya. <br>

   ##### _**Further Reading:**_
   > [Paragraph-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Paragraphs)

3. **List**
   > List digunakan untuk menampilkan suatu konten dalam bentuk daftar isi.

   ##### _**Exercise:**_ 
   > Ordered List
        
   ```html
   <h2>Materi Belajar Coding</h2>

   <!-- Ini adalah contoh Ordered List -->
   <ol>
      <li>Front End Developer</li>
      <li>Back End Developer</li>
      <li>Mobile Web and Application</li>
      <li>Internet of Things (IoT)</li>      
   </ol> 
   ```
   ##### _**Output:**_
   > 1. Front End Developer
   > 2. Back End Developer
   > 3. Mobile Web and Application
   > 4. Internet of Things (IoT)

   ##### _**Browser Screenshot:**_

   ![Ordered List](https://github.com/c4ll/curriculum/blob/master/images/html/ordered_list.png)

   > Dalam Ordered List, atribut **` type `** digunakan untuk menentukan daftar secara _**berurutan**_ dengan menggunakan nomor atau huruf.   

   ##### _**Exercise:**_ 
   > Unordered List
     
   ```html
   <!-- Ini adalah contoh Un-Ordered List -->
   <ul>
      <li>Python</li>
      <li>Ruby</li>
      <li>JavaScript</li>
      <li>PHP</li>
      <li>Go</li>
   </ul> 
   ```
   ##### _**Output:**_
   > * Python
   > * Ruby
   > * JavaScript
   > * PHP
   > * Go

   ##### _**Browser Screenshot:**_

   ![UnOrdered List](https://github.com/c4ll/curriculum/blob/master/images/html/unordered_list.png)

   > Dalam Unordered List, atribut **` style `** dengan properti [CSS](https://github.com/c4ll/curriculum/wiki/CSS) **` list-style-type `** digunakan untuk menentukan daftar secara _**acak**_ dengan menggunakan berbagai _**bullet**_, _**kotak**_, _**lingkaran**_ dan sebagainya.

   ##### _**Exercise:**_
   > Nested List   

   ```html
   <!-- Ini adalah contoh Nested List -->
   <ol>
      <li>
         Front End Develover
         <ul>
            <li>HTML</li>           
            <li>CSS</li>
            <li>JavaScript</li>
         </ul>
      </li>
      <li>
         Back End Developer
         <ul>
            <li>Python</li>
            <li>Ruby</li>
            <li>JavaScript</li>
            <li>PHP</li>
            <li>Go</li>
         </ul>
      </li>
   </ol> 
   ```
   ##### _**Output:**_
   > 1. Front End Developer
   >    * HTML
   >    * CSS
   >    * JavaScript
   > 2. Back End Developer
   >    * Python
   >    * Ruby
   >    * JavaScript 
   >    * PHP
   >    * Go

   ##### _**Browser Screenshot:**_

   ![Nested List](https://github.com/c4ll/curriculum/blob/master/images/html/nested_list.png)

   > Definisi _**Nesting**_ dalam HTML berarti List bisa diletakkan berada di _**dalam**_ List yang lain.

   ##### _**Further Reading:**_
   > [List-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics#Lists)

4. **Blockquote**
   > Blockquote digunakan untuk mengutip isi penting dari paragraf.
 
   ##### _**Exercise:**_ 
   ```html
   <!-- Ini adalah Blockquote -->
   <blockquote>
      Education is the most powerful weapon which you can use to change the world.
      ~Nelson Mandela
   <blockquote> 
   ```

   ##### _**Output:**_
   >  Education is the most powerful weapon which you can use to change the world. ~Nelson Mandela

   ##### _**Browser Screenshot:**_

   ![Blockquote](https://github.com/c4ll/curriculum/blob/master/images/html/blockquote.png)

   ##### _**Further Reading:**_
   > [Blockquote-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Advanced_text_formatting#Blockquotes)

5. **Inline Tag**
   > Inline Tag merupakan Tag yang digunakan di dalam atau di antara baris teks.

   ##### _**Exercise:**_ 
   ```html
   <!-- Ini adalah Link -->
   <a href="https://google.com">Ini adalah Link</a>

   <!-- Ini adalah Italic Text -->
   <em>Belajar Coding</em>

   <!-- Ini adalah Bold Text -->
   <strong>kesempatan langka yang berguna</strong>

   <!-- Ini adalah Link --> 
   <a href="https://google.com">
      <strong>
         <em>demi pekerjaan dan masa depan saya</em>
      </strong>
   </a> 
   ```
   
   ##### _**Output:**_
   > [Ini adalah Link](https://google.com) 
   > _Belajar Coding_ 
   > **kesempatan langka yang berguna** 
   > **_[demi pekerjaan dan masa depan saya](https://google.com)_**
   

   ##### _**Browser Screenshot:**_

   ![Inline Tag](https://github.com/c4ll/curriculum/blob/master/images/html/inline_tag.png)

   > Selain berbagai contoh di atas, salah satu Inline Tag, yaitu **` <span> `** akan dijelaskan pada bagian [Topography](https://github.com/c4ll/curriculum/wiki/HTML#11-topography).

   ##### _**Further Reading:**_
   > [Inline Tag-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements#Inline_vs._block-level_elements_a_demonstration)

   
   ##### _**ToDo #5:**_

   > Kembangkanlah bagian di bawah _` Judul Artikel `_ menjadi beberapa paragraf.

   > Buatlah sebuah **` <div> `** baru yang menampilkan List dengan menggunakan berbagai tag List (Ordered, Unordered, Nested) di bawah **` <div> `** dengan heading _` Judul Artikel `_.

   > Gunakan _` Inline Tag `_ untuk memodifikasi atau menekankan bagian tertentu dalam paragraf-paragraf tersebut.

   > Gunakan tag _` Blockquote `_ dalam salah satu paragraf.


   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div>
         <!-- Tampilkan berbagai List -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 7. Link or Anchor
1. **External Link**

   ##### _**Exercise:**_ 
   ```html
   <!-- Ini adalah contoh External Link -->
   This link goes to <a href="https://facebook.com">Facebook</a>
   This link goes to <a href="https://google.com">Google</a> 
   ```
   ##### _**Output:**_
   > This link goes to [Facebook](https://facebook.com)
   > This Link goes to [Google](https://google.com)

2. **Internal Link**
   ##### _**Exercise:**_ 
   ```html
   <!-- Ini adalah contoh Internal Links -->
   Link ini menuju ke halaman <a href="profil-saya.html">Profil</a> 
   Link ini menuju ke halaman <a href="kontak-saya.html">Kontak</a> 
   ```
   ##### _**Output:**_
   > Link ini menuju ke halaman [Profil](https://github.com/c4ll/curriculum/wiki) 
   > Link ini menuju ke halaman [Kontak](https://github.com/c4ll/curriculum/wiki)

   ##### _**Browser Screenshot:**_

   ![Link or Anchor](https://github.com/c4ll/curriculum/blob/master/images/html/link_or_anchor.png)   

   ##### _**Further Reading:**_
   > [Link or Anchor-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Creating_hyperlinks#What_is_a_hyperlink)

   ##### _**ToDo #6:**_
   
   > Buatlah sebuah **` <div> `** baru yang menampilkan Link kontak dan media sosial pribadi dengan menggunakan berbagai tag _**Link**_ (External dan Internal _**Link**_) di bawah **` <div> `** berisi _**List**_.


   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div>
         <!-- Tampilkan berbagai List -->
         </div>

         <div>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 8. Graphic and Video
1. **Image Type**
   > JPG .jpg or .jpeg <br>
   >
   > PNG .png <br> 
   >
   > GIF .gif <br>
2. **Image Tag**
   ##### _**Exercise:**_ 
   ```html
   <!-- Ini adalah contoh .jpg image -->
   <img src="fotoSaya.jpg">

   <!-- Ini adalah contoh .png image -->
   <img src="fotoSaya.png">

   <!-- Ini adalah .gif image -->
   <img src="fotoSaya.gif"> 
   ```
   ##### _**Further Reading:**_
   > [Image Tag-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML#How_do_we_put_an_image_on_a_webpage)

3. **Image Link**
   ##### _**Exercise:**_
   ```html
   <!-- Ini adalah Link dengan Image -->
   <a href="http://pexel.com">
      <img src="fotoSaya.jpg">
   </a> 
   ```  

   ##### _**Further Reading:**_
   > [Image Link-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Creating_hyperlinks#Block_level_links)

4. **Video Embedded**
   ##### _**Exercise:**_
   ```html
   <!-- Ini adalah contoh Embedded Video dari YouTube -->
   <iframe width="440" height="330" src="https://www.youtube.com/embed/EjKuY7ql4Ug" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe> 
   ```
   ##### _**Output:**_
   <a href="http://www.youtube.com/watch?feature=player_embedded&v=EjKuY7ql4Ug" target="_blank" title="Coding without seeing the screen"><img src="http://img.youtube.com/vi/EjKuY7ql4Ug/0.jpg" alt="Coding without seeing the screen" width="440" height="330" border="10" /></a>

   ##### _**Further Reading:**_
   > [Video-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Video_and_audio_content#Audio_and_video_on_the_web)


   ##### _**ToDo #7:**_
   
   > Buatlah sebuah **` <div> `** baru yang menampilkan gambar dan video tentang aktivitas siswa dengan menggunakan tag _**Image**_ (juga _**Image**_ + _**Link**_) dan _**Video**_ di bawah **` <div> `** berisi _Judul Artikel_ dan _paragraf_.


   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div>
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div>
         <!-- Tampilkan berbagai List -->
         </div>

         <div>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 9. Table
1. **Simple Table**
   ##### _**Exercise:**_
   ```html
   <!-- Satu baris satu kolom -->
   <table>
      <tr>
         <td>1</td>
      </tr>
   </table>
   ```
    
   ```html
   <!-- Dua baris dua kolom -->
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

   ##### _**Output:**_

   > 1 <br>


   > Harry Potter   J. K. Rowling <br>
   > Da Vinci Code  Dan Brown   

2. **Complex Table**
   ##### _**Exercise:**_
   ```html
   <table>
       <thead>
           <tr>
              <th>No</th>
              <th>Title</th>
              <th>Review</th>
           </tr>
       <thead>
       <tbody>
           <tr> 
              <td>1</td>
              <td>Programming is Cool</td>
              <td>Good</td>
           </tr>
           <tr> 
              <td>2</td>
              <td>HTML & CSS</td>
              <td>Very Good</td>
           </tr>
           <tr> 
              <td>3</td>
              <td>Chicken Soup for the Soul</td>
              <td>Not Bad</td>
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
   ##### _**Output:**_

   > | No        | Title                     | Review    |
   > | ----------|:-------------------------:| ---------:|
   > | 1         | Programming is Cool       | Good      |
   > | 2         | HTML & CSS                | Very Good |
   > | 3         | Chicken Soup for the Soul | Not Bad   |
   > |           | Total                     | 3 Books   |
   
   ##### _**Browser Screenshot:**_

   ![Complex Table](https://github.com/c4ll/curriculum/blob/master/images/html/complex_table.png)

   > _**` <tr> `**_ adalah Table Row (baris tabel). <br>
   > _**` <td> `**_ adalah Table Data.

   ##### _**Further Reading:**_
   > [Table-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics#What_is_a_table)

   ##### _**ToDo #8:**_
   
   > Buatlah sebuah **` <div> `** baru yang menampilkan berbagai tabel tentang aktivitas siswa dengan menggunakan tag dan bagian-bagian _**Table**_  di bawah bagian **` <div> `** berisi _Judul Artikel_ dan _paragraf_.


   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div>
         <!-- Tampilkan berbagai Table -->
         </div>

         <div>
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div>
         <!-- Tampilkan berbagai List -->
         </div>

         <div>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 10. Form
1. **Form**
   ##### _**Exercise:**_
   ```html
   <form>
   <!-- Start the form here -->
   ...
   <!-- End the form here -->
   </form>
   ```
   
   ##### _**Further Reading:**_
   > [Form-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form#What_are_HTML_forms)

2. **Label**
   ##### _**Exercise:**_
   ```html
   <label for="fullname">Full Name</label>   
   ```
   
   ##### _**Further Reading:**_
   > [Label-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form#The_%3Clabel%3E_%3Cinput%3E_and_%3Ctextarea%3E_elements)

3. **Input**
   ##### _**Exercise:**_
   ```html
   <!-- This is an example of simple input -->
   <input type="text" name="fullname">

   <!-- This is an example of complex input -->
   <input type="text" name="fullname" id="fullname" placeholder="Name" value="">
   ```
   
   ##### _**Browser Screenshot:**_

   ![Input](https://github.com/c4ll/curriculum/blob/master/images/html/input.png)

   ##### _**Further Reading:**_
   > [Input-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form#The_%3Clabel%3E_%3Cinput%3E_and_%3Ctextarea%3E_elements)

4. **Radio**
   ##### _**Exercise:**_
   ```html
   <input type="radio" name="" value="">
   <input type="radio" name="" value="">
   <input type="radio" name="" value="">
   ```
   
   ##### _**Browser Screenshot:**_

   ![Radio](https://github.com/c4ll/curriculum/blob/master/images/html/radio.png)

   ##### _**Further Reading:**_
   > [Radio-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Advanced_styling_for_HTML_forms#Checkboxes_and_radio_buttons)

5. **Checkbox**
   ##### _**Exercise:**_
   ```html
   <input type="checkbox" name="" value="">
   <input type="checkbox" name="" value="">
   <input type="checkbox" name="" value="">
   ```

   ##### _**Browser Screenshot:**_

   ![Checkbox](https://github.com/c4ll/curriculum/blob/master/images/html/checkbox.png)

   ##### _**Further Reading:**_
   > [Checkbox-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Advanced_styling_for_HTML_forms#Checkboxes_and_radio_buttons)

6. **Textarea**
   ##### _**Exercise:**_
   ```html
   <!-- This is an example of simple textarea-->
   <textarea name="fullname"></textarea>

   <!-- This is an example of complex textarea-->
   <textarea name="fullname" id="fullname" placeholder="Name" value=""></textarea>
   ```
   
   ##### _**Browser Screenshot:**_

   ![Textarea](https://github.com/c4ll/curriculum/blob/master/images/html/textarea.png)

   ##### _**Further Reading:**_
   > [Textarea-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form#The_%3Clabel%3E_%3Cinput%3E_and_%3Ctextarea%3E_elements)

7. **Select and Option**
   ##### _**Exercise:**_
   ```html
   <select name="country">
        <option value="estonia">Estonia</option>
        <option value="finland">Finland</option>
        <option value="iceland">Iceland</option>
        <option value="others">Others</option>
   </select>
   ```

   ##### _**Browser Screenshot:**_

   ![Select and Option](https://github.com/c4ll/curriculum/blob/master/images/html/select_and_option.png)

   ##### _**Further Reading:**_
   > [Select and Option-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Advanced_styling_for_HTML_forms#Dealing_with_the_select_nightmare)

8. **Button**
   ##### _**Exercise:**_
   ```html
   <button type="submit">Submit</button>
   <button type="reset">Reset</button>
   ```

   ##### _**Browser Screenshot:**_

   ![Button](https://github.com/c4ll/curriculum/blob/master/images/html/button.png)

   ##### _**Further Reading:**_
   > [Button-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)

9. **Form Full**
   ##### _**Exercise:**_
   ```html
   <form>
      <label for="first-name">First Name</label>
      <input type="text" name="first-name" id="first-name" placeholder="First name">

      <label for="last-name">Last Name</label>
      <input type="text" name="last-name" id="last-name" placeholder="Last name">
   </form>
   ```
   
   ##### _**Browser Screenshot:**_

   ![Form Full](https://github.com/c4ll/curriculum/blob/master/images/html/form_full.png)

   ##### _**Further Reading:**_
   > [Form Full-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Your_first_HTML_form#What_are_HTML_forms)

   ##### _**ToDo #9:**_
   
   > Buatlah sebuah **` <div> `** baru yang berisi sebuah _**Form Full**_ di bawah bagian **` <div> `** berisi _List_.

   > Gunakan seluruh bagian form seperti **` <label> `**, **` <input> `**, **` <textarea> `**, **` <option> `** dan **` <button> `** kemudian disusun sebagai _**Buku Tamu**_ bagi pengunjung website siswa tersebut.

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div>
         <!-- Tampilkan berbagai Table -->
         </div>

         <div>
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div>
         <!-- Tampilkan berbagai List -->
         </div>

         <div>
         <!-- Tampilkan sebuah Form Full sebagai Buku Tamu -->
         </div>

         <div>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 11. Topography 
   
1. **Definition**

   > Dalam suatu halaman web, pengaturan dan modifikasi elemen-elemen HTML lebih mudah dilakukan dengan mengelompokkannya dalam blok-blok tertentu. 

   ##### _**Example:**_
   
   ![Topography of HTML](https://github.com/c4ll/curriculum/blob/master/images/html/topography_html.png)

   ##### _**Exercise:**_

   ```html
   <body>
      <div id="page">
         <div id="header"></div>
         <div id="nav"></div>
      </div>
      <div id="content">
         <div class="article"></div>
         <div class="article"></div>
      </div>
      <div id="sidebar"></div>
      <div id="footer"></div>
   </body>
   ```  

   > Berbagai elemen atau tag HTML yang telah dikelompokkan dalam blok-blok tertentu akan menjadi lebih mudah diatur posisinya dalam halaman web sesuai tata letak yang dirancang dan dimodifikasi dengan bantuan [CSS](https://github.com/c4ll/curriculum/wiki/CSS). 

2. **DIV**
   
   > **` <div> `** adalah _**kontainer**_ untuk mengelompokkan berbagai elemen atau tag HTML yang telah ditentukan pada bagian tertentu seperti _**header**_, _**menu**_, _**footer**_ dan lain-lain sesuai tata letak yang dirancang.

   > **` id `** dan **` class `** digunakan sebagai atribut **` <div> `** untuk identitas dan memudahkan modifikasi dengan bantuan [CSS](https://github.com/c4ll/curriculum/wiki/CSS) dan [JavaScript](https://github.com/c4ll/curriculum/wiki/JavaScript).   

   ##### _**Exercise:**_

   > Menulis sebuah _**artikel**_ dalam HTML dengan menggunakan **` <div> `**.

   ```html
   <body>      
      <div id="article">
         <h2>Heading</h2>
         <p>Paragraph's Content</p>
         <ol>
           <li>list One</li>
           <li>list Two</li>
           <li>list Three</li>
         </ol>
         <table>
           <tr>
              <td>Tabel Row One Column One</td>
              <td>Tabel Row One Column Two</td>
           </tr>
           <tr>
              <td>Tabel Row Two Column One</td>
              <td>Tabel Row Two Column Two</td>
           </tr>
         </table>
         <blockquote>This is Blockquote</blockquote>
      </div>      
   </body>
   ```

   ##### _**Output:**_

   > ## Heading 

   > Paragraph's Content 

   > 1. List One <br>
   > 2. List Two <br>
   > 3. List Three <br>

   > | Tabel Row One Column One | Tabel Row One Column Two |
   > | -------------------------|:------------------------:| 
   > | Tabel Row Two Column One | Tabel Row Two Column Two |

   > This is Blockquote

   ##### _**Browser Screenshot:**_
   
   ![Topography of DIV](https://github.com/c4ll/curriculum/blob/master/images/html/topography_of_div.png)

   ##### _**Further Reading:**_
   > [DIV-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div)

2. **Span**

   ##### _**Exercise:**_

   ```html
   <p>Saya <span style="color:green">belajar coding</span> bersama
      <span style="color:red">kawan-kawan</span> di komunitas.</p>
   ```
   ##### _**Browser Screenshot:**_

   ![Topography of Span](https://github.com/c4ll/curriculum/blob/master/images/html/topography_of_span.png)

   > **` <span> `** digunakan dalam baris (inline).  

   ##### _**Further Reading:**_
   > [Span-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/span)

3. **Grid**

   > Struktur Grid membantu perancang web dalam mengatur komposisi blok-blok elemen atau tag HTML pada tata letak web yang dirancang supaya proporsional, kreatif, profesional dan menarik.

   > Grid dibahas lebih mendalam melalui materi [CSS](https://github.com/c4ll/curriculum/wiki/CSS).

   
   ##### _**ToDo #10:**_
   
   > Berikan atribut pada setiap **` <div> `** dengan menggunakan Tag's Attribute _**id**_. Berikan _**value**_ sesuai bagian-bagian _topography_ HTML yang diinginkan oleh siswa.

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <div id="header">
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </div>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         <div> yang akan ditulis di bawah ini -->
         <div id="article">
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </div>

         <div id="table">
         <!-- Tampilkan berbagai Table -->
         </div>

         <div id="image">
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div id="list">
         <!-- Tampilkan berbagai List -->
         </div>

         <div id="form">
         <!-- Tampilkan sebuah Form Full sebagai Buku Tamu -->
         </div>

         <div id="footer">
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </div>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)

---
## 12. HTML5

1. **Introduction**
   > TML dibangun oleh konsorsium Word Wide Web (W3C). Ada beberapa versi HTML. Sejak September 2018, standar terbaru HTML adalah HTML 5, terutama versi 5.2.

   > HTML 5 merupakan versi terbaru bahasa HTML dengan menghadirkan berbagai elemen atau tag, atribut dan _behaviors_ yang baru, serta sekumpulan set berbasis teknologi yang mendukung kecanggihan beragam aplikasi web. 

   > Beberapa contoh elemen atau tag baru HTML 5 antara lainnya yaitu : **` <header> `**, **` <nav> `**, **` <main> `**, **` <article> `**, **` <section> `**.

   ##### _**Example:**_

   ![Topography of HTML5](https://github.com/c4ll/curriculum/blob/master/images/html/topography_html5.png)
   

2. **Header**

   > Bagian **` <header> `** umumnya adalah kepala sebuah halaman web, yang umumnya berisi _brand_ dari web yang dimaksud berikut dengan satu set navigasi utama yang mengarahkan pada halaman-halaman bagian web yang lain.

   > Namun **` <header> `** juga bisa digunakan sebagai kepala konten utama web **` <main> `**, kepala sebuah bagian **` <section> `** dan artikel **` <article> `** dalam halaman web. 

   ##### _**Exercise:**_
   ```html
   <header>
       <h1>Logo (text or image)</h1>
       <nav>
         <ul>
           <li><a href="" class="current">Beranda</a></li>
           <li><a href="">Tentang Saya</a></li>
           <li><a href="">Kontak Saya</a></li>
         </ul>
       </nav>
   </header>
   ```

3. **Nav**

   > Pada umumnya, **` <nav> `** menunjuk pada navigasi utama halaman web seperti _site menu_, _privacy policy_ atau _term of service_.

   ##### _**Exercise:**_
   ```html
   <nav>
      <ul>
         <li><a href="" class="current">Beranda</a></li>
         <li><a href="">Tentang Saya</a></li>
         <li><a href="">Kontak Saya</a></li>
      </ul>
   </nav>
   ```
   
4. **Main**

   > Tag **` <main> `** mewakili dan mencakup seluruh area konten utama dalam dokumen HTML.

   > Sebuah dokumen HTML hanya boleh memiliki satu tag **` <main> `** dan tidak berada dalam tag lain.

   ##### _**Exercise:**_
   ```html
   <header>...</header>
   <main role="main">
      <article>
         <h4>Konten Utama</h4>
         <p>Isi dari konten utama berada di sini...</p>
      </article>
   </main>
   <footer>...</footer>
   ```

5. **Article**

   > Elemen atau tag **` <article> `** bertindak sebagai _**kontainer**_ untuk bagian apa saja dalam sebuah halaman web yang dapat berdiri sendiri dan bisa juga digabungkan bersama tag lain.

   > Tag **` <article> `** dapat berada dalam tag **` <article> `** lainnya.

   > Penggunaan tag **` <article> `** dapat ditemukan pada artikel blog, komen dalam forum dan lainnya.

   ##### _**Exercise:**_
   ```html
   <article>
     <img src="fotoSaya.jpg" alt="Foto Saya">
     <h2>Tentang Saya</h2>
     <p>Saya adalah siswa Belajar Coding. Bagi saya, belajar coding merupakan 
     kesempatan langka yang berguna. Saya melakukannya demi pekerjaan dan masa depan.</p>
   </article>
   ```

6. **Section**

   > Tag **` <section> `** menggabungkan beberapa tag bagian konten yang saling berkaitan secara bersama-sama dengan tujuan tertentu.

   > Penggunakan tag **` <section> `** dapat ditemukan dalam bagian _Latest News_, _Top Products_, katalog dan sebagainya.

   ##### _**Exercise:**_
   ```html
   <section class="kontak">
       <h2>Kontak Saya</h2>
       <p>Amarilis Endah<br>
       Jl. Jenderal Soedirman<br>
       Jakarta<br>
       Indonesia</p>
   </section>
   ```

7. **Aside**

   > Tag **` <aside> `** yang berada di luar tag **` <article> `** berfungsi sebagai _**kontainer**_. Contoh penggunaan tag **` <aside> `** adalah arsip blog, kotak pencarian, _tweet_ atau _post_ terbaru dan sebagainya.

   > Sementara tag **` <aside> `** yang berada di dalam tag **` <article> `** berisi informasi yang berkaitan dengan artikel seperti _glossary_ atau _pullquote_.

   ##### _**Exercise:**_
   ```html
   <aside>
      <section class="kontak">
         <h2>Kontak Saya</h2>
         <p>Amarilis Endah<br>
         Jl. Jenderal Soedirman<br>
         Jakarta<br>
         Indonesia</p>
      </section>
   </aside>
   ```

8. **Footer**

   > Tag **` <footer> `** mewakili bagian kaki atau bagian bawah dari halaman web yang umumnya berisi informasi _Copyright_, tautan _Privacy Policy_ dan _Term of Service_ dari web tersebut.

   ```html
   <footer>
      Copyright 2018 Amarilis Endah
   </footer>
   ```

   ##### _**ToDo #11:**_ 


   > Hapuslah setiap **` <div> `** dengan atribut _**id**_ berisi _**value**_ dan gantikan dengan berbagai tag HTML5 seperti _header_, _footer_, _article_ dan sebagainya.

   > Buatlah sebuah Nav Menu di bawah bagian _header_ dengan menggunakan tag **` <nav> `** dan menampilkan _list_ menu dengan menggunakan tag _unordered list_ **` <ul> `**.

   > Buat dan kembangkanlah bagian web yang lain dengan menggunakan tag **` <section> `** dan **` <aside> `**.

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <header>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </header>

         <nav>
            <!-- Buatlah sebuah Nav Menu berisi List Menu -->
            <ul>
            <!-- Tampilkan list menu -->
            </ul>
         </nav>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         artikel yang akan ditulis di bawah ini -->
         <article>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </article>

         <section>
         <!-- Tampilkan bagian Section ini -->
         </section>

         <table>
         <!-- Tampilkan berbagai Table -->
         </table>

         <div id="image">
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div id="list">
         <!-- Tampilkan berbagai List -->
         </div>

         <form>
         <!-- Tampilkan sebuah Form Full sebagai Buku Tamu -->
         </form>

         <aside>
         <!-- Tampilkan bagian Aside ini -->
         </aside>

         <footer>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </footer>
      </body>
   </html> 
   ```

   ##### _**Further Reading:**_
   > [HTML 5-MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 13. Accessibility
1. **[The A11y Project](https://a11yproject.com/)**
2. **[WebAIM](https://webaim.org/)**

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 14. Project
   ####  Personal Website

   > Kembangkanlah seluruh bagian _**ToDo**_ dari #1 sampai #11

   ##### _**ToDo #Final:**_    

   ```html
   <!DOCTYPE html>
   <html>
      <head>
         <title>Berilah Nama Website Ini</title>
      </head>
      <body>
         <!-- Tulislah komen satu baris -->
         <header>
            <h1>Berilah Judul dari Website ini</h1>
            <h2>Tagline</h2>
         </header>

         <nav>
            <!-- Buatlah sebuah Nav Menu berisi List Menu -->
            <ul>
            <!-- Tampilkan list menu -->
            </ul>
         </nav>

         <!-- Tulislah sebuah komen multibaris mengenai isi 
         artikel yang akan ditulis di bawah ini -->
         <article>
            <h2>Judul Artikel</h2>             
            <p>Tulislah sebuah paragraf yang terdiri dari
            beberapa kalimat dan berikan gambar di bawah ini</p>
            
            <p>
            <!-- Gunakan Inline Tag dalam Paragraf ini -->
            </p> 
            
            <p>
            <!-- Gunakan Blockquote dalam Paragraf ini -->
            </p>

            <img src="" >
         </article>

         <section>
         <!-- Tampilkan bagian Section ini -->
         </section>

         <table>
         <!-- Tampilkan berbagai Table -->
         </table>

         <div id="image">
         <!-- Tampilkan berbagai Image dan Video -->
         </div>

         <div id="list">
         <!-- Tampilkan berbagai List -->
         </div>

         <form>
         <!-- Tampilkan sebuah Form Full sebagai Buku Tamu -->
         </form>

         <aside>
         <!-- Tampilkan bagian Aside ini -->
         </aside>

         <footer>
         <!-- Tampilkan Link Kontak dan Media Sosial Pribadi 
         Siswa dengan menggunakan berbagai tag Link -->
         </footer>
      </body>
   </html> 
   ```

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---
## 15. Certification
1. **Free**
  * [SoloLearn](https://www.sololearn.com/)
  * [FreeCodeCamp](https://www.freecodecamp.org/)

2. **Paid**
  * [Front-End Developer - Nanodegree Udacity](https://www.udacity.com/course/front-end-web-developer-nanodegree--nd001)
  * [Front-End Web Apps - Codecademy](https://www.codecademy.com/pro/intensive/build-frontend-web-apps-from-scratch)

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)
---

## 16. References

* [HTML elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)

##### [^ Top](https://github.com/c4ll/c4ll.github.io/wiki/HTML#table-of-content)

