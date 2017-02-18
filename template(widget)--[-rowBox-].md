> 화면에서 영역을 구분 하기 위한 템플릿 위젯 

> Header(Toolbar)와 Contents 영역인 Body로 구성

### [ 사용법 ] 
* var myRowBox = $a.t.rowBox.render(el, paramObject);
### [ options ] - paramObject
* boxClass : (String) rowBox의 Class( Metis template의 box class )
    * 기본값 : null
    * inverse,success, primary, danger, warning...
* title : (String) rowBox의 제목  
     * 기본값 : null, 
* hideTitle : (boolean) rowBox Header 숨김 여부
     * 기본값 : false ( true 일 경우 hide header)
* iconClass : (Stirng) 제목 앞에 아이콘을 통한 이미지를 생성시
      * 기본값 : null,
      * `<i class="fa fa-th-large"></i>`
* buttons : (array) Header의 toolbar에 생성할 버튼 목록
      * 기본값 : [],
      * `[{ name : $a.getMsg("lbl.add"),id   : 'btn-comp-add',}]`
      * [button](https://github.com/zerowater94/art/wiki/template(widget)--%5B-button-%5D) 템플릿 참조

### [ return ]
* elBoxBody : Body Element
    - `myRowBox.elBoxBody.append("added Contents.");`
* elBoxBtn : toolbar 의 생성된 버튼 Group
    - `myRowBox.elBoxBtn.find("myFirstBtn").addClass("btn-danger");`
* addButton(buttonObj) : toolbar에 버튼을 추가 한다.
    - `myRowBox.addButton({name:"addBtn",btnCls:"btn-xs" ...});`
    - [button](https://github.com/zerowater94/art/wiki/template(widget)--%5B-button-%5D) 템플릿 위젯 참조
* changeTitle(title) : rowBox Header의 제목을 바꾼다.
    - `myRowBox.changeTitle("new title");`
   