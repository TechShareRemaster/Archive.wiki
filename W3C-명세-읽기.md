# 개요
* W3C의 HTML5 명세를 읽어보자.
* 멤버: 조규진(리드), 양의현, 김근후, 이상훈
* 기간: 2017년 9월 4일(월)~ 2017년 10월 24일(화)

### 스터디 방식
* ~~격주~~ **매주 화요일 저녁 8시** 오프라인 모임
  * 9월 12일
    * 범위: 1. Introduction ~ 2. Common Infrastructure
  * 9월 ~~19~~ 20일 
    * 범위: 3. Semantics, structure, and APIs of HTML documents
  * 9월 26일
    * 범위: 4. The elements of HTML (~4.7 Embedded Content)
    * 전체 모임 발표용 중간 정리
  * 10월 10일
  * 10월 17일
  * 10월 24일
* 진행자를 포함한 전원이 **지정된 단원을 읽고(필수)** 인상 깊게 알게 된 점, 궁금한 점 정리해오기
* 매 스터디 후 TIL 중 한 주제를 뽑아 블로그 글 형식으로 다듬기(권장....) 
  
### 기준 문서
HTML 5.1 (W3C Recommendation, 1 November 2016)
* [Spec](https://www.w3.org/TR/html51/)
* [Github](https://github.com/w3c/html/tree/html5.1)

### 참고 자료
* W3C 문서 번역본
  * W3C 대한민국사무국 한글번역문서: [KOREA HTML5 사이트](https://www.koreahtml5.kr/jsp/infoSquare/infoStandardDoc.jsp), [전체문서](http://www.w3c.or.kr/Translation/), [pdf](https://www.koreahtml5.kr/download/WebDev_w3c_html5_technology.pdf)
  * 웹표준 커뮤니티 Clearboth: [번역 문서](http://html5.clearboth.org/spec), [커뮤니티 공식 사이트](http://www.clearboth.org/), [페이스북 그룹](https://www.facebook.com/groups/clearboth/)
* 다른 버전의 문서 
  * [HTML 5.2 (W3C Candidate Recommendation, 8 August 2017)](https://www.w3.org/TR/html52/index.html#contents)
  * [HTML Living Standard (WHATWG, Last Updated 6 September 2017)](https://html.spec.whatwg.org/multipage/)
* 기타
  * How to Read W3C Specs, _J. David Eisenberg_: [원문](https://alistapart.com/article/readspec), [번역본](http://serisepomme.tistory.com/entry/W3C-%EC%8A%A4%ED%8E%99-%EB%AC%B8%EC%84%9C-%EC%9D%BD%EB%8A%94-%EB%B2%95)
  * [How to Read W3C Specs, _ourmaninjapan_](https://www.slideshare.net/ourmaninjapan/how-toreadspecs?ref=http://wit.nts-corp.com/2014/04/14/1278)
  * [HTML 5.1 정리 / HTML 5.2 미리보기, _김태형_](http://wit.nts-corp.com/2017/03/02/4338)

### 2017.09.12 화 1회차
* 회고
  * 근후: 그 동안 프론트엔트를 공부했다고는 하지만 원리에 대해서는 부족하다는 것을 많이 느꼈음. 앞으로 이 스터디를 진행하면서 부족한 것들을 많이 보충할 것으로 기대됨.
  * 의현: 예상했던 것 보다 HTML의 세계가 복잡하다는 것을 느낌. 단순히 DOM 객체를 다루고 태그를 사용하는 것 뿐만 아니라 여러가지 보안이나 설계상의 의도를 잘 파악해야 함을 깨달았다.

### 2017.09.20 수 2회차
* 내용
  * 이번 챕터는 콘솔로 확인할 수 있는 것들이 대부분이어서 비교적 수월했다.
  * document 자체가 api로 생성될 수 있다는 생각을 못했는데 새로웠다.
  * 쿠키
    * 쿠키에 대한 경로 제한은 사이트의 어느 부분으로 어떤 쿠키가 전송되는지를 관리하는데 도움이 되는 도구일 뿐이고, 어떤 방식으로든 보안 기능이 아니다.
    * 쿠키 속성은 잠금 매커니즘이 없기 때문에 getter와 setter가 동기적으로 공유된 상태에 접근한다!😮
  * lastModified 속성은 사용자의 로컬 표준 시간대에 따른 마지막 수정 일시를 반환하고 마지막 수정 날짜를 알 수 없다면 현재 시간이 대신 반환된다.
  * 의미론
    * main 요소를 사용한 적이 없다. 음성 인식 도구에서 활용할 수 있다니 눈여겨 봐야겠다.
    * 섹션화(Sectioning) 콘텐트: `제목(heading)과 바닥글(footer)들의 범위를 정의하는 콘텐트` 
    * 삽입(Embedded)콘텐트: `HTML 네임스페이스와 다른 네임스페이스이고 콘텐트를 전달하지만 메타데이터는 전달하지 않는 요소`, 폴백 콘텐트를 가질 수 있다.
    * 스크립트 지원 요소: `script`와 `tempalte`. 이런 게 별개로 정의되어 있어서 신기. `template`도 여기에 포함되는 게 신기.
    * 투명(transparent) 콘텐트 모델
      * 이해하기 어려웠다 😭
      * a: 태그 사이에 끼어 있는 태그 && 앞 뒤 태그 사이에 상속 관계가 형성되지 않는 경우
      * b: 부모의 콘텐트 모델에 영향을 받는 특정 태그
      * 4장에서 transparent로 정의된 요소들을 보면서 확인/얘기해 보자..
  * `title 속성(attribute)에 의존하는 것은 많은 유저 에이전트들이 이 명세에 의해 요구된 대로 접근 가능한 방법으로 속성을 노출하지 않기 때문에 (예를 들어, 현대의 폰이나 태블릿을 가진 사람들 같이, 키보드만 사용하는 유저와 터치만 사용하는 유저들을 배제하고, 툴팁이 나타나도록 하기 위해 마우스 같은 포인팅 디바이스를 요구하는 것) 현재 지양됩니다.`
  * 다국어 지원 시 translate 속성을 활용할 수 있을까? -> _상훈 다국어 사이트 제작 후 경험담 공유하기_
  * dataset: map 형태로 dom api에서 정의되고, camelCase 처리까지 되는 것 신기! jQuery에서 해주는 건 줄 알았다.
  * ARIA: `Web Accessibility Initiative – Accessible Rich Internet Applications`
    * 접근성 테스트 실제로 해 보고 싶다 -> _규진 세팅해 오기_
* 회고
  * 규진: 있는 줄도 몰랐던 속성들뿐만 아니라 알고 있던 속성들도 확실한 정의를 접함으로써 얻는 게 많은 것 같다. 오늘 분량의 뒷부분을 제대로 못 읽어서 아쉽다. 두 달 내에 전체를 못 마치더라도 천천히 꼼꼼히 읽기로 한 건 참 잘한 듯.. 마음의 짐이 덜어졌다.
  * 근후: 생각보다 많은 기능들이 있다는 것을 알게 되었음. 개발 시 가능한 것들은 간단하게 HTML 속성들을 이용하는 방법도 좋을 것 같다는 생각을 했음.
         확실히 함께 모여서 서로 모르는 것 아는 것을 공유하면서 스터디를 진행하니 더 꼼꼼하게 할 수 있는 것 같아 좋았음.
  * 의현: 여태까지 속성(attribute)에 대해 깊게 생각하지 않고 사용해왔는데, 이번 챕터를 읽으면서 내가 얼마나 어리석게 사용해왔는지 반성하게 되었다.