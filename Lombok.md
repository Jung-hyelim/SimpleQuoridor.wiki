Lombok을 적용하고 간단히 정리합니다.

### Lombok
자바에서 모델객체 생성 시 setter/getter/toString/equals/hashCode 메소드를 만드는데 이럴 경우 클래스 파일의 소스가 길어지고 복잡해지는데, 이를 해결하기 위해 롬복(Lombok)을 사용한다.
클래스 안에 있는 필드에 대해 Getter, Setter, toString(), equals(), hashCode() 메소드, 생성자를 자동으로 생성 해준다.

### STS에 적용 방법
1. pom.xml에 dependency 추가
2. https://projectlombok.org/download.html 접속
3. lombok.jar 다운로드
4. cmd창에 설치 명령어 입력 / 또는 lombok.jar 더블클릭하여 실행
  * java -jar lombok.jar
5. IDE를 STS.exe 선택
6. Install/Update 버튼 클릭
7. STS.ini 추가 (자동으로 추가가 안됐을 경우 추가하기)
  * -vmargs -javaagent:lombok.jar
8. STS.exe 재시작

### intelliJ에 적용 방법(for Mac) : (window랑의 차이점은 preference vs settings 로 알고있음..)
1. preference > plugins > browse... > Lombok 검색 > plugin 설치 후 인텔리제이 재시작
2. compiler > annotation processor > enable .. > 체크
3. maven dependency 추가
