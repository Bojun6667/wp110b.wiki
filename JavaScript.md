# JavaScript

參考 -- https://www.w3schools.com/js/default.asp

**JavaScript**（通常縮寫為**JS**）是一種**進階**的、**直譯**的**程式語言**。JavaScript是一門**基於原型**、**頭等函式**的語言，是一門多範式的語言，它支援**物件導向**程式設計，**指令式編程**，以及**函式語言程式設計**。它提供語法來操控文字、**陣列**、日期以及**正規表示式**等，不支援**I/O**，比如網路、儲存和圖形等，但這些都可以由它的宿主環境提供支援。它已經由**ECMA（歐洲電腦製造商協會）**透過**ECMAScript**實作語言的標準化。它被世界上的絕大多數網站所使用，也被世界主流**瀏覽器**（**Chrome**、**IE**、**Firefox**、**Safari**、**Opera**）支援。

**JavaScript**與**Java**在名字或語法上都有很多相似性，但這兩門程式語言從設計之初就有很大的不同，**JavaScript**的語言設計主要受到了**Self**（**一種原型程式設計語言**）和**Scheme**（**一門函式語言程式設計語言**）的影響。在語法結構上它又與**C語言**有很多相似（**例如if條件語句、switch語句、while迴圈、do-while迴圈等**）。

在客戶端，**JavaScript**在傳統意義上被實作為一種解釋語言，但在最近，它已經可以被**即時編譯**（**JIT**）執行。隨著最新的**HTML5**語言標準的推行它還可用於遊戲、桌面和行動應用程式的開發和在伺服器端網路環境執行 如**Node.js**。
***
## JS介紹

許多 JavaScript HTML 方法之一是`` getElementById() ``.

下面的示例“找到”一個 HTML 元素（id="demo"），並將元素內容 (innerHTML) 更改為“Hello JavaScript”：
```
<!DOCTYPE html>
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p id="demo">JavaScript can change HTML content.</p>

<button type="button" onclick='document.getElementById("demo").innerHTML = "Hello JavaScript!"'>Click Me!</button>

</body>
</html>
```
[JavaScript可以改變HTML內容](https://www.w3schools.com/js/tryit.asp?filename=tryjs_intro_inner_html)
***
## JavaScript 關鍵字
JavaScript 語句通常以關鍵字開頭， 以標識要執行的 JavaScript 操作。

我們的**保留字參考**列出了所有 JavaScript 關鍵字。

以下是您將在本教程中學習的一些關鍵字的列表：
<html>
<body>
<!--StartFragment-->

關鍵詞 | 描述
-- | --
var | 聲明一個變量
let | 聲明一個塊變量
const | 聲明一個塊常量
if | 標記要在條件下執行的語句塊
switch | 標記要在不同情況下執行的語句塊
for | 標記要在循環中執行的語句塊
function | 聲明一個函數
return | 退出函數
try | 對語句塊實施錯誤處理

<!--EndFragment-->
</body>
</html>
***
##　DOM 動畫

```
<!DOCTYPE html>
<html>
<style>
#container {
  width: 400px;
  height: 400px;
  position: relative;
  background: yellow;
}
#animate {
  width: 50px;
  height: 50px;
  position: absolute;
  background-color: red;
}
</style>
<body>

<p><button onclick="myMove()">Click Me</button></p> 

<div id ="container">
  <div id ="animate"></div>
</div>

<script>
function myMove() {
  let id = null;
  const elem = document.getElementById("animate");   
  let pos = 0;
  clearInterval(id);
  id = setInterval(frame, 5);
  function frame() {
    if (pos == 350) {
      clearInterval(id);
    } else {
      pos++; 
      elem.style.top = pos + "px"; 
      elem.style.left = pos + "px"; 
    }
  }
}
</script>

</body>
</html>
```
[DOM動畫](https://www.w3schools.com/js/tryit.asp?filename=tryjs_dom_animate_3)