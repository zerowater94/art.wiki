

>화면에서 공통으로 사용되는 요소들에 대해서 템플릿을 제공 함으로써 해당 기능을 중복 개발 하지 않고, 집중화 내지는 통일성을 둠으로서 향후 변경 시에 유연하게 대처 할수 있도록 함.

### [ 기본 사용법 ]
* $a.t.템플릿명.render(element, parameter);
* $a.t.mainEditor.render($("#your-main-editor-el"),{title:'Editor Name', ......});

### [ Template ]
* [mainEditor](https://github.com/zerowater94/art/wiki/template(widget)-%5BmainEditor%5D)
    * 오른쪽 또는 하단에 표시되어 사용할수 있는 추가/수정 화면 템플릿
* [mainMembers](https://github.com/zerowater94/art/wiki/template(widget)-%5BmainMembers%5D) 
     * 오른쪽 하단에 표시되어 사용할수 있는 사용자 검색 및 선택을 할수 있는 템플릿
* mainBar
    * Main화면의 상단 제목줄을 표시 하기 위한 템플릿
* search
    * 목록이 포함되어 있는 Main 화면의 상단 검색 조건 입력 영역 템플릿
* showMessage
    * 사용자가 수행한 결과를 표시 해주기 위한 알림창 
* popover
    * boorstrap popover를 활용하여 툴팁 형태의 화면을 제공 하기 위한 템플릿
* toolbar
    * 화면상에서 버튼, 라벨.. 등등을 모아서 표시해 주기 위한 툴바 생성 템플릿
* tree
    * 구조적인 형태의 화면을 구성 하기 위한 템플릿( 데이터가 hierachy 형태 입력이 되어야함 )
* grid
    * 데이터 목록을 보여주기 위한 테이블 그리드( paramQuery Grid 활용 )

## [ widget helper ]

>템플릿 또는 업무 페이지에서 빈번히 사용되는 위젯 템플릿

### [ 기본 사용법 ]
> 템플릿과 사용법은 동일함
* $a.t.위젯명.render(elements, parameter Object);

### [ 위젯 종류 ]
* [button](https://github.com/zerowater94/art/wiki/template(widget)--%5B-button-%5D) 
    * bootstrap button 위젯
* makeForm
    * editor,search등을 포함한 html form관련 생성 위젯
* [rowBox](https://github.com/zerowater94/art/wiki/template(widget)--%5B-rowBox-%5D)
    * bootstrap rowbox 생성 위젯
* dropDown 
    * bootstrap dropDown 생성 위젯
* relocationEl 
    * jquery drag 함수를 사용할 경우, 화면밖으로 나가는 요소에 대해서 화면 내로 들어오게 하기 위한 함수
* addRow 
    * row 클래스와 col-md-* 클래스를 이용한 로우 생성 위젯
* areaBox
    * 색깔을 구분지어 특정 영역을 표시 하기 위한 영역 생성 위젯
