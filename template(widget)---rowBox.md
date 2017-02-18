> 화면에서 영역을 구분 하기 위한 템플릿 위젯 

> Header(Toolbar)와 Contents 영역인 Body로 구성

### [ 사용법 ] 
var myRowBox = $a.t.rowBox.render(el, paramObject);
### [ return }
* elBoxBody : Body Element
    - `myRowBox.elBoxBody.append("added Contents.");`
* elBoxBtn : toolbar 의 생성된 버튼 Group
    - `myRowBox.elBoxBtn.find("myFirstBtn").addClass("btn-danger");`
* addButton(buttonObj) : toolbar에 버튼을 추가 한다.
    - `myRowBox.addButton({name:"addBtn",btnCls:"btn-xs" ...});`
    - button 템플릿 위젯 참조
* changeTitle(title) : rowBox Header의 제목을 바꾼다.
    - `myRowBox.changeTitle("new title");`
   