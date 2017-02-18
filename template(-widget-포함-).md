화면에서 공통으로 사용되는 요소들에 대해서 템플릿을 제공 함으로써 해당 기능을 중복 개발 하지 않고, 집중화 내지는 통일성을 둚으로서 향후 변경 시에 유연하게 대처 할수 있도록 함.
***
### 기본 사용법
* $a.t.템플릿명.render(element, parameter);
* 예) $a.t.mainEditor.render($("#your-main-editor-el"),{title:......});
* 템플릿명 ( 종류)
    * mainEditor : 데이터를 추가/수정 할수 있는 화면 ( 필요한 속성을 지정 하여 사용 할수 있음 )

# widget

업무 페이지에서 빈번히 사용되는 Elements에 대해서 위젯 형태로 사용할수 있도록 함으로써 통일성과 용이성 확보

***
### 기본 사용법
* $a.t.위젯명.render(elements, parameter Object);
    - 위젯명 : /fw/manager/widget/wg

