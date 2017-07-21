## $a.t.mainEditor.render(paramObject)

> 공통으로 사용되는 Editor, makeForm.js를 활용해서 form 구성

### [ Options ]
* title : Editor 제목
    * default : null
    * Editor 의 제목 
* direction   : Editor 의 위치
    * default ; "right"
    * 오른쪽 또는 하단에 Editor를 위치 ( 'right/bottom' )
* titleIcon   : Editor 제목의 아이콘
    * default : null,
    * 제목의 아이콘 스타일
* showToolbar  : true,
    * default : true
    * 하단의 툴바 표시 여부
* buttons      
    * default ; [],
    * 하단 툴바의 버튼목록
* formList
    * default : [],
    * 각 속성별 form 정의 ( [makeForm.js 참조]() )
* callBackHide 
    * default : null,
    * Editor가 사라진후 발생된 함수
* callBackShow : 
    * default : null
    * Editor 가 로딩된후 실행된 함수

#### [ method ]
* showEditor : function ( paramObj ) : Editor를 로딩 한다 (활성화 )
    * showOptions : {
        data : {}  , Editor의 각 속성별 value
        shown : null, Editor 로딩후 실행된 함수
	isInputMode : false, 로딩시의 Editor 신규 추가 여부
        title : 로딩 후의 Editor의 제목
      }
* hideEditor : function() : Editor를 숨긴다.
* setTitle : function(title) : Editor의 제목을 설정한다,
* getMainBody : function() : Editor form 영역 elements 를 리턴한다.
* clearValues : function() : form의 값을 초기화 한다,
* setValues   : function( obj ) : form의 각 value 값을 setter 한다,
* getValues   : function() :입력된 value 목록을 리턴한다,
* getForms    : function() : 각 formObject를 리턴한다.,
* isValidFormData : function() : 각 form 의 validation 체크 결과를 리턴한다,
* changeFormObj : function(formId, formObj) : 특정 form의 Object를 변경한다.
			