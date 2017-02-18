화면에서 공통으로 사용되는 요소들에 대해서 템플릿을 제공 함으로써 해당 기능을 중복 개발 하지 않고, 집중화 내지는 통일성을 둚으로서 향후 변경 시에 유연하게 대처 할수 있도록 함.
***
### [ 기본 사용법 ]
* $a.t.템플릿명.render(element, parameter);
* $a.t.mainEditor.render($("#your-main-editor-el"),{title:'Editor Name', ......});

### [ Template ]
* mainEditor
    * 오른쪽 또는 하단에 표시되어 사용할수 있는 추가/수정 화면 템플릿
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

__dddddd__
업무 페이지에서 빈번히 사용되는 Elements에 대해서 위젯 형태로 사용할수 있도록 함으로써 통일성과 용이성 확보

***
### 기본 사용법
* $a.t.위젯명.render(elements, parameter Object);
    - 위젯명 : /fw/manager/widget/wg

