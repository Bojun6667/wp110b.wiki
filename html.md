# HTML

參考 -- https://www.w3schools.com/html/default.asp

**超文本標記語言**（英語：**H**yper**T**ext **M**arkup **L**anguage，簡稱：**HTML**）是一種用於建立**網頁**的標準**標記語言**。

**HTML**是一種基礎技術，常與**CSS**、**JavaScript**一起被眾多網站用於設計網頁、網頁應用程式以及行動應用程式的使用者介面。

**網頁瀏覽器**可以讀取**HTML**檔案，並將其彩現成視覺化網頁。**HTML**描述了一個網站的結構語意隨著線索的呈現，使之成為一種標記語言而**非程式語言**。

**HTML元素**是構建網站的基石。**HTML**允許嵌入圖像與物件，並且可以用於建立互動式表單，它被用來結構化資訊——例如標題、段落和列表等等，也可用來在一定程度上描述文件的外觀和語意。

**HTML**的語言形式為**尖括號**包圍的HTML元素（如`` <html> ``），瀏覽器使用**HTML**標籤和指令碼來詮釋網頁內容，但不會將它們顯示在頁面上。

**HTML**可以嵌入如**JavaScript的手稿語言**，它們會影響**HTML**網頁的行為。網頁瀏覽器也可以參照**階層式樣式表**（CSS）來定義文字和其它元素的外觀與布局。維護**HTML**和**CSS**標準的組織**全球資訊網協會**（W3C)鼓勵人們使用CSS替代一些用於表現的**HTML**元素

---
## HTML基礎

### HTML 文檔
所有 HTML 文檔都必須以文檔類型聲明開頭：`` <!DOCTYPE html> ``.

HTML 文檔本身以 . 開頭`` <html> ``和結尾`` </html> ``。

HTML 文檔的可見部分在`` <body> ``和之間`` </body> ``。
<!DOCTYPE html>
<html>
<body>

<h1>My First Heading</h1>

<p>My first paragraph.</p>

</body>
</html>

```
<!DOCTYPE html>
<html>
<body>

<h1>My First Heading</h1>

<p>My first paragraph.</p>

</body>
</html>
```
***
### <!DOCTYPE> 聲明

該`` <!DOCTYPE> ``聲明表示文檔類型，並幫助瀏覽器正確顯示網頁。

它只能出現一次，在頁面頂部（在任何 HTML 標記之前）。

`` <!DOCTYPE> ``聲明不區分大小寫。

HTML5的`` <!DOCTYPE> ``聲明是：

```
<!DOCTYPE html>
```
***
### HTML標題

HTML 標題是用`` <h1> ``to`` <h6> ``標記定義的。

`` <h1> ``定義最重要的標題。`` <h6> ``定義最不重要的標題： 
<!DOCTYPE html>
<html>
<body>

<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>

</body>
</html>

```
<!DOCTYPE html>
<html>
<body>

<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>

</body>
</html> 
```
***
### HTML 段落

HTML 段落是用`` <p> ``標籤定義的：
<!DOCTYPE html>
<html>
<body>

<p>This is a paragraph.</p>
<p>This is another paragraph.</p>

</body>
</html>

```
<!DOCTYPE html>
<html>
<body>

<p>This is a paragraph.</p>
<p>This is another paragraph.</p>

</body>
</html>
```
***
### HTML 鏈接
HTML鏈接是用`` <a> ``標籤定義的：
<!DOCTYPE html>
<html>
<body>

<h2>HTML Links</h2>
<p>HTML links are defined with the a tag:</p>

<a href="https://www.w3schools.com">This is a link</a>

</body>
</html>

```
<!DOCTYPE html>
<html>
<body>

<h2>HTML Links</h2>
<p>HTML links are defined with the a tag:</p>

<a href="https://www.w3schools.com">This is a link</a>

</body>
</html>
```
***
### HTML 圖像
HTML 圖像是用`` <img> ``標籤定義的。

源文件 ( src)、替代文本 ( alt)、 width和height作為屬性提供：
<!DOCTYPE html>
<html>
<body>

<h2>HTML Images</h2>
<p>HTML images are defined with the img tag:</p>

<img src="https://upload.cc/i1/2022/06/17/AsoXMw.png" alt="W3Schools.com" width="150" height="250">

</body>
</html>

```
<!DOCTYPE html>
<html>
<body>

<h2>HTML Images</h2>
<p>HTML images are defined with the img tag:</p>

<img src="https://upload.cc/i1/2022/06/17/AsoXMw.png" alt="W3Schools.com" width="150" height="250">

</body>
</html>
```
---
![Alt text](https://upload.cc/i1/2022/06/17/AsoXMw.png)