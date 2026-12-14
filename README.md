# notion-widgets

노션보이(@notionboy_)가 클로드로 만든 노션 임베드용 위젯 모음이에요.
노션에서 `/임베드` → 아래 주소 붙여넣기 → **링크 임베드**로 넣어 쓰세요.

| 위젯 | 주소 |
|---|---|
| 시계 | https://parkht0210.github.io/notion-widgets/clock/ |
| 달력 | https://parkht0210.github.io/notion-widgets/calendar/ |
| 디데이 | https://parkht0210.github.io/notion-widgets/dday/ |
| 올해 진행률 (매년 자동으로 넘어감) | https://parkht0210.github.io/notion-widgets/year/ |
| 2027년 진행률 | https://parkht0210.github.io/notion-widgets/year2027/ |
| 노션걸 컬러 팔레트 | https://parkht0210.github.io/notion-widgets/palette/ |
| 노션 폰트 생성기 (노션보이 & 노션걸) | https://parkht0210.github.io/notion-widgets/font/ |

## 옵션 (주소 뒤에 붙이기)
- 모든 위젯: `?color=E11086` 포인트 색 바꾸기(# 없이 6자리), `?shadow=0` 그림자 끄기
- 시계: `?h24=1` 24시간 표시
- 달력: `?start=mon` 월요일 시작
- 2027년 진행률: 2027년이 오기 전에는 새해 카운트다운(D-○), 2027년에는 진행률, 끝나면 100%를 보여줘요. `?year=2028`로 연도를 바꿀 수 있어요.
- 디데이: 위젯 오른쪽 위 **✎ 설정**을 눌러 이름과 기준 날짜를 바로 바꿀 수 있어요. '기준 날을 1일로 세기'를 켜면 기념일처럼 'N일째'로 세요.
  - 설정은 그 기기·브라우저에 저장돼요. 노션 앱과 웹, 다른 기기에서는 따로 설정해야 해요.
  - 어디서나 같은 날짜로 보이게 하려면 주소에 `?title=여행&date=2027-01-20`(기념일은 `&count=1`)을 붙이세요. 기본값은 크리스마스예요.

- 노션걸 컬러 팔레트: 글자 입력 → 글자색·배경색 고르기 → **공식 복사하기** → 노션에서 `/인라인 수학 공식`에 붙여넣기. 노션 기본 10색 말고 원하는 색을 다 쓸 수 있어요. 고른 색·글씨체는 그 브라우저에 기억돼요.

- 노션 폰트 생성기: 글자 입력 → 크기·글자색 고르기 → **13가지 폰트 중 하나 클릭**하면 수학 공식이 자동으로 복사돼요 → 노션에서 `/수학 공식` 또는 `/인라인 수학 공식`에 붙여넣기. 노션 기본 3가지 글꼴 말고 13가지 폰트를 원하는 자리에 쓸 수 있어요. Blackboard Bold·Calligraphic·Script는 영어 대문자 전용이라 자동으로 대문자로 바꿔요. 한글은 기본 글씨로 보여요.

예) `https://parkht0210.github.io/notion-widgets/dday/?title=시험&date=2027-03-15`
