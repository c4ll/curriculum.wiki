# HTML Hypertext Markup Language

---

## Table of Content

1. [Introduction](https://github.com/c4ll/curriculum/wiki/HTML#1-introduction)
2. Objective
3. Prerequisite
4. Tool
5. Syntax and Grammar
6. Typography
7. Link
8. Graphic and Video
9. Table
10. Form
11. Topographic
12. HTML5
13. Accessibility
14. Project
15. Certification
16. Reference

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
   > HTML berserta dengan Cascading Style Sheets (CSS) and JavaScript membentuk satu kesatuan sebagai landasan teknologi World Wide Web. 


   ![html-css-javascript](https://raw.githubusercontent.com/c4ll/c4ll.github.io/master/assets/images/html-css-javascript-layer.png)
---

## 2. Objective
---
## 3. Prerequisite
---
## 4. Tool
---

## 5. Syntax and Grammar
1. **Structure and Hierarchy**
   ##### _**Kode:**_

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
   ##### _**Hasil:**_

   > #### Tentang Saya <br>
   > ##### Belajar Coding <br>
   > ##### Proyek <br>
   > ##### Kontak Saya <br>
   
2. **Tag**
   > Tag adalah

   ##### _**Tipe Tag:**_

   > Paired Tag 

   ```html
   <!-- Ini adalah contoh-contoh dari Paired Tag -->
   <h1>Ini adalah kepala website saya</h1>
   <p>Ini adalah paragraf</p> 
   ```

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

   > Nested Tag

   ```html
   <!-- Ini adalah contoh dari Nested Tag. -->
   <p>
      <img src="fotoSaya.jpg">
   </p> 
   ```
3. **Tag's Attribute**
   ```html
   <!-- Ini adalah contoh Tag with Attribute -->
   <p class="biru">...</p>
   <img src="fotoSaya.jpg" alt="Ini adalah foto saya"> ```
4. **Comment**
   ```html
   <!DOCTYPE html>
   <html>
      <head>
          <title>Website Pribadi Saya</title>
      </head>
      <body>
          <!-- Ini adalah One Line Comment -->
          <p>Ini adalah paragraf pertama.</p>

          <!-- 
          Ini adalah Multiple Line Comment 
          Ini adalah Multiple Line Comment 
          -->
          <p>Ini adalah paragraf kedua.</p>
      </body>
   </html> 
   ```
---

## 6. Typography
1. **Heading**
   ```html
   <!-- Ini adalah tipe-tipe Heading -->
   <h1>H1 Heading 1</h1>
   <h2>H2 Heading 2</h2>
   <h3>H3 Heading 3</h3>
   <h4>H4 Heading 4</h4>
   <h5>H5 Heading 5</h5>
   <h6>H6 Heading 6</h6> 
   ```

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

2. **Paragraph**
   ```html
   <!-- Ini adalah contoh Paragraph -->
   <p>TML dibangun oleh konsorsium Word Wide Web (W3C). Ada beberapa versi HTML. 
    Sejak September 2018, standar terbaru HTML adalah HTML 5, terutama versi 5.2.</p> 
   ```
3. **List**
   > Ordered List

   ```html
   <!-- Ini adalah contoh Ordered List -->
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
   
   > Unordered List
   ```html
   <!-- Ini adalah contoh Un-Ordered List -->
   <ul>
      <li>Some of the Programming Languages</li>
      <li>Python</li>
      <li>Ruby</li>
      <li>JavaScript</li>
      <li>PHP</li>
      <li>Go</li>
   </ul> 
   ```
   
   > Nested List
   ```html
   <!-- Ini adalah contoh Nested List -->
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
   <!-- Ini adalah Blockquote -->
   <blockquote>
       Education is the most powerful weapon which you can use to change the world.
       ~Nelson Mandela
   <blockquote> 
   ```
5. **Inline Tag**
   ```html
   <!-- Ini adalah Link -->
   <a href="https://google.com">This is a link</a>

   <!-- Ini adalah Italic Text -->
   <em>This is an italic text</em>

   <!-- Ini adalah Bold Text -->
   <strong>This is a bold text</strong>

   <!-- Ini adalah Link --> 
   <a href="https://google.com">
      <strong>
          <em>This is a link, italic and bold text</em>
      </strong>
   </a> 
   ```
---
## 7. Link
1. **External Link**
   ```html
   <!-- Ini adalah contoh External Link -->
   This link goes to <a href="https://facebook.com">Facebook</a>
   This link goes to <a href="https://google.com">Google</a> 
   ```
2. **Internal Link**
   ```html
   <!-- Ini adalah contoh Internal Links -->
   This is link goes to <a href="about-us.html">About Us</a> page
   This is link goes to <a href="contact-us.html">Contact Us</a> page 
   ```
## 8. Graphic and Video
1. **Image Type**
   > JPG .jpg or .jpeg <br>
   >
   > PNG .png <br> 
   >
   > GIF .gif <br>
2. **Image Tag**
   ```html
   <!-- Ini adalah contoh .jpg image -->
   <img src="fotoSaya.jpg">

   <!-- Ini adalah contoh .png image -->
   <img src="fotoSaya.png">

   <!-- Ini adalah .gif image -->
   <img src="fotoSaya.gif"> 
   ```
3. **Image Link**
   ```html
   <!-- Ini adalah Link dengan Image -->
   <a href="http://google.com">
      <img src="fotoSaya.jpg">
   </a> 
   ```
4. **Video Embedded**
   ```html
   <!-- Ini adalah contoh Embedded Video dari YouTube -->
   <iframe width="560" height="315" src="https://www.youtube.com/embed/EjKuY7ql4Ug" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe> 
   ```
---
## 9. Table
1. **Simple Table**
   ```html
   <!-- Satu row satu column -->
   <table>
      <tr>
         <td>1</td>
      </tr>
   </table>
   ```

   ```html
   <!-- Dua rows dua columns -->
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
2. **Complex Table**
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
1. **Form**
   ```html
   <form>
   <!-- Start the form here -->
   ...
   <!-- End the form here -->
   </form>
   ```
2. **Label**
   ```html
   <label for="fullname">Full Name</label>
   ```
3. **Input**
   ```html
   <!-- This is an example of simple input -->
   <input type="text" name="fullname">

   <!-- This is an example of complex input -->
   <input type="text" name="fullname" id="fullname" placeholder="Name" value="">
   ```
4. **Radio**
   ```html
   <input type="radio" name="" value="">
   <input type="radio" name="" value="">
   <input type="radio" name="" value="">
   ```
5. **Checkbox**
   ```html
   <input type="checkbox" name="" value="">
   <input type="checkbox" name="" value="">
   <input type="checkbox" name="" value="">
   ```
6. **Textarea**
   ```html
   <!-- This is an example of simple textarea-->
   <textarea name="fullname"></textarea>

   <!-- This is an example of complex textarea-->
   <textarea name="fullname" id="fullname" placeholder="Name" value=""></textarea>
   ```
7. **Select and Option**
   ```html
   <select name="country">
        <option value="estonia">Estonia</option>
        <option value="finland">Finland</option>
        <option value="iceland">Iceland</option>
        <option value="others">Others</option>
   </select>
   ```
8. **Button**
   ```html
   <button type="submit">Submit</button>
   <button type="reset">Reset</button>
   ```
9. **Form Full**
   ```html
   <form>
      <label for="first-name">First Name</label>
      <input type="text" name="first-name" id="first-name" placeholder="First name">

      <label for="last-name">Last Name</label>
      <input type="text" name="last-name" id="last-name" placeholder="Last name">
   </form>
   ```
---
## 11. Topography
1. **Div**
2. **Grid**
---
## 12. HTML5
1. **Header**
2. **Nav**
3. **Main**
4. **Article**
5. **Section**
6. **Aside**
7. **Footer**
---
## 13. Accessibility
**The A11y Project**
---
## 14. Project
**Personal Website**
---
## 15. Certification
## 16. Reference

