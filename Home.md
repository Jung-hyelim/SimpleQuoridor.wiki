Welcome to the SimpleQuoridor wiki!

이 곳에 쿼리도 프로젝트의 스펙을 정의합니다.

* java version : 1.8
* spring framework version : 4.3.1
* junit : 4.7
* lombok : 1.16.14
* jackson : 2.8.6
* swagger2 : 2.6.1


***


* 스펙
  - 맵 (17*17 maps)
  - 플레이어 (p1, p2)
  - 장애물 (1인당 10개씩 wall)

- 이벤트
  1. 게임시작? (버튼클릭으로 게임시작) : 최초페이지 필요
  2. 유저는 무조건 2p로 세팅 (처음은 1p)
    * 현재 누구차례인지 항상 나타낼 수 있도록 함.
  3. 말이동
    * 맵 클릭 (클라이언트 validate 안함 : 서버에서 체크)
  4. 장애물설치
    * 클릭 (클라이언트 알아서 ㄱㄱ)

- 이벤트 로직 순서
  1. 맵을 그린다. (갱신)
  2. 이벤트를 받는다.
  3. 서버에게 맵정보를 넘긴다.
  4. 콜백을 받아서 1번동작을 다시한다.

- 맵 맵핑 정보
  * 0 : 아무것도 없는 map
  * 1 : 아무것도 없는 wall
  * 2 : wall 설치되어 있음
  * 3 : wall 설치할 위치
  * 4 : player1 현재 위치
  * 5 : player2 현재 위치
  * 6 : 이동할 위치

- json (TODO : 혜림)
> {
> "maps" : "List<String>",
> "player" : "String",
> "actions" : "String"
> }

