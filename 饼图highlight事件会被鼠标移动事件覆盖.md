
#### 直接在PiePiece方法内加入一行判断，好像可以解决：
```javascript
function PiePiece(data,idx){
  ...
  function onNormal() {
        if(!!this.__isEmphasis){return;}
        ...
  }
 ...
}
```