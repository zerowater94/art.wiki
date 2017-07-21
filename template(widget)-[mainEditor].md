## $a.t.mainEditor

> 공통으로 사용되는 Editor, makeForm.js

### [ Options ]
* data  : 트리를 생성한 부서 및 사용자 목록
    * default : null
    * reloadFunction에 의해서 데이터가 refresh 됨.
* jsonKey : 사용자 및 부서의 정보를 검색 하기 위한 jsonKey Object {}
    * id : "memberId",
    * name : "memberName", 
    * parentId : "parentMemberId",
    * group    : "group",
    * rootId : null


* clickAction : 버튼클릭시 실행 함수
* dblClickAction  : 더블 클릭시 실행 함수

#### [ method ]
* reload : function(paramObj) : 부서 및 사용자 정보 갱신 ( reloadFunction )
* show : function(showParamObj) : 멤버 선택을 위한 화면 로딩
* reloadShow : function(paramObj) : 부서 및 사용자 정보 갱신 및 화면 로딩
* hide : function(closeParamObj) : 멤버 선택후 화면을 원래 대로 축소 한다,
* setReloadFunc : 갱신 함수를 변경한다