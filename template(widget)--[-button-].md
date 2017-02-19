## _var myBtn = $a.t.button.render(element, paramObject)_;

> bootstrap button을 생성 하기 위한 위젯 템플릿

### [ 사용법 ]
* 

### [ Options ]
* name : String, 버튼명
    * default : null
    * "저장", "수정" ..
* btnCls : String, 버튼 적용 클래스명
    * default : null
    * btn-xs, btn-sm, btn-default....
* id : 버튼 아이디
    * default : $.guid
    * "btn-save", "btn-all-save"...
* callbackFunc : 버튼클릭시 실행 함수
    * default : null,
    * 인자값 : event, 
    * blur 이벤트 공통 적용 

#### [ return ]
* button element
    * `myBtn.addClass("btn-danger");`