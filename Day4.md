_오늘 그룹 피어세션에서 멤버분들이 transitionend를 사용해야한다고 알려주셔서...!_<br>
_전에 만들어둔 야매 캐로셀을 싹 갈아엎고 새로 만들었습니다..ㅠㅠ<br>_
_도저히 감이 안잡혀서 따로 연습용으로 파일을 만들어서 구현해봤습니당..._<br>


# Carousel 구현로직

우선 html 코드와 css는 이런 상태로 시작했습니다: 

### HTML코드 :

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Transition Practice</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <div class="slide_box">
      <div class="slide_list">
        <div id="lastClone" class="slide_item">5</div>
        <div class="slide_item">1</div>
        <div class="slide_item">2</div>
        <div class="slide_item">3</div>
        <div class="slide_item">4</div>
        <div class="slide_item">5</div>
        <div id="firstClone" class="slide_item">1</div>
      </div>
    </div>
    <button class="prevBtn">prev</button>
    <button class="nextBtn">next</button>
    <script src="transition.js"></script>
  </body>
</html>
```

### CSS 코드:

```css
.slide_box {
  margin: 500px 0 0 700px;
  border: rgb(255, 14, 135) 3px dotted;
  width: 100px;
  height: 100px;
  /* overflow: hidden; */
}

.slide_item {
  background-color: rgb(255, 215, 187);
  width: 100px;
  height: 100px;
  text-align: center;
  line-height: 100px;
  font-size: larger;
  border: rgb(165, 165, 165) 0.5px solid;
}
.slide_list {
  width: 900px;
  display: flex;
  height: 100px;
}

button {
  margin-left: 610px;
}
```
![image](https://user-images.githubusercontent.com/71004200/109170851-8266c280-77c4-11eb-9915-71fdf14cd2a0.png)

연습용이라 css를 대충 지정했습니다..😂<br>
일단 slide_box에 overflow:hidden을 주지 않고 진행이 어떻게되나 확인하면서 시작했습니다.

overflow:hidden을 주면,


![image](https://user-images.githubusercontent.com/71004200/109171108-c78af480-77c4-11eb-88e0-d6cb491d3461.png)

이렇게 slide_box위치만 똮! 하고 보입니다..!!<br>



![image](https://user-images.githubusercontent.com/71004200/109170568-3fa4ea80-77c4-11eb-8406-d2478827ae70.png)

