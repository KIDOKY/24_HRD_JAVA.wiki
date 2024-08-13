# 객체 지향 프로그래밍 기초
## 자바01 자바 시작하기
1. 염희균 교수님 github 주소(https://github.com/heegyun/HRD_java),
2. 염희균 교수님 24년도 깃헙 주소(https://github.com/heegyun/24_HRD_JAVA)


***
**1장**
* 자바 환경설정(https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows)
* 이클립스 설치 <**ECLIPSE FOUNDATION** (https://www.eclipse.org/)>
* **Programmers, CodeUp, Notion** 사이트 참고
* (https://github.com/naver/d2codingfont) <개발자용 d2코딩폰트>
* [첫번째 예제](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/Hello.java)
* java api 사이트 참고<ctrl + f를 사용해서 단어 찾으면 됨>


***
## 자바02 변수와 타입
**2장**
* **변수(variable) 타입**
1. > 기본 타입: byte, short, char, int, long
2. > 실수 타입: float, double
3. > 논리 타입: boolean
4. > 문자열 타입: String
* **println() method로 변수 값 출력<System.out.println() 이용>**
1. > [VarTest1](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day01/VarTest1.java)
2. > [VarTest2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day01/VarTest2.java)
3. > [VarTest3](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day01/VarTest3.java)
4. > [VarTest4](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day01/VarTest4.java)
5. > [VarTest5](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day01/VarTest5.java)
* **Scanner 클래스를 사용하여 사용자 입력 받기 < Scanner scanner = new Scanner(System.in);>**

***
## 자바03 연산자
**3장**
* **부호/증감 연산자** (+, -, ++, --)
* **산술 연산자** (+, -, *, /, %)
* **overflow와 underflow** : 데이터 타입의 범위를 초과하는 계산
* **비교 연산자** (==, !=, >, <, >=, <=)
* **논리 연산자** (&&, ||, !)
* **비트 논리/이동 연산자**(&, |, ^, ~, <<, >>, >>>)
* **대입 연산자**(=, +=, -=, *=, /=, %=)
* **삼항 연산자**(? :)
* **연산이 수행되는 순서**: 연산자의 우선순위와 결합 규칙

***
## 자바04 조건문과 반복문
**4장**
* **조건문<if 문, if-else문>**
1. > [IfExam](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/IfExam.java)
2. > [IfExam2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/IfExam2.java)
3. > [IfExam3](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/IfExam3.java)
* **switch 문**: switch문을 사용하여 변수 값에 따라 다양한 코드 블록 실행
* **반복문<for 문>**: 정해진 횟수만큼 반복
1. > [ForExam1](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/ForExam1.java)
2. > [ForExam2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/ForExam2.java)
3. > [RandomExam](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/RandomExam.java)
* **반복문<while 문>**: 조건이 참일 때 반복
1. > [WhileExam1](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/WhileExam1.java)
2. > [WhileExam2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/WhileExam2.java)
3. > [WhileExam3](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/WhileExam3.java)
* **반복문<do-while 문>**: 조건 검사 후 실행, 최소 한 번 실행
1. > [DoWhileExam1](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/DoWhileExam1.java)
2. > [DoWhileExam2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/DoWhileExam2.java)
* **제어문<break 문>**: 반복문 또는 switch문에서 탈출
1. > [game](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/Game.java)
* **제어문<continue 문>**: 현재 반복을 건너뛰고 다음 반복으로 이동
1. > [Game3](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day02/Game3.java)

***
## 자바05 참조 타입
**5장**
* **참조 타입: <==, != 연산자>, <null 값, NullPointerException>**
* **String 타입**
1. > [Member](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Member.java)
2. > [MemberService](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/MemberService.java)
3. > [MemberTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/MemberTest.java)
* **배열(Array) 타입, 다차원 배열**
1. > [ArrayCreateByValueListExample1](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/ArrayCreateByValueListExample.java)
2. > [ArrayCreateByValueListExample2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/ArrayCreateByValueListExample2.java)
3. > [ArrayCreateByValueListExample3](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/ArrayCreateByValueListExample3.java)
4. > [ArrayCreateByValueListExample4](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/ArrayCreateByValueListExample4.java)
* **열거(Enum) 타입**: enum 타입을 사용하여 고정된 상수 집합 정의
1. > [Week](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Week.java)
2. > [WeekExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/WeekExample.java)

***
## 자바06 클래스
**6장**
* **객체 생성과 클래스 변수/선언**
* **필드 선언과 사용**
1. > [Car](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Car.java)
2. > [CarExam](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/CarExam.java)
3. > [JobApp](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/JobApp.java)
4. > [Person](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Person.java)
* **생성자/메소드 선언과 호출**
1. > [Calculator](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Calculator.java)
2. > [CalculatorTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/CalculatorTest.java)
* **인스턴스 멤버와 정적 멤버, final 필드와 상수**
1. > [Account](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/bankprogram/Account.java)
2. > [BankApplication](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/bankprogram/BankApplication.java)
3. > [Airplane](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Airplane.java)
4. > [SupersonicAirplane](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SupersonicAirplane.java)
5. > [SupersonicAirplaneExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SupersonicAirplaneExample.java)
6. > [JobApp2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/JobApp2.java)
7. > [Company2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Company2.java)
* **패키지**
* **접근 제한자**
* **Getter와 Setter**
1. > [Tire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Tire.java)
2. > [HankookTire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/HankookTire.java)
3. > [KumhoTire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/KumhoTire.java)
4. > [CarExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/CarExample.java)
* **싱글톤 패턴**

***
## 자바07 상속
**7장**
* **클래스 상속과 부모 생성자 호출**
1. > [Phone](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Phone.java)
2. > [SmartPhone](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SmartPhone.java)
3. > [SmartPhoneExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SmartPhoneExample.java)
4. > [GameCharacterTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/GameCharacterTest.java)
* **메소드 재정의**
* **final 클래스와 final 메소드**
* **객체 타입 확인<instanceof 연산자>**
1. > [GameCharacterTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/GameCharacterTest.java)
* **추상 클래스**

***
## 자바08 인터페이스
**8장**
* **인터페이스와 구현 클래스 선언**: 인터페이스는 'interface' 키워드를 사용하여 선언함. 인터페이스는 추상 메소드와 상수만을 가질 수 있음. 구현 클래스는 'implements' 키워드를 사용하여 인터페이스를 구현함. 인터페이스의 모든 메소드를 구현해야 함.
1. > [ActionExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/ActionExample.java)
2. > [AnimalTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/AnimalTest.java)
* **private 메소드**: 인터페이스는 'private' 메소드를 정의할 수 있음. 'private' 메소드는 인터페이스 내부에서만 사용되며, 구현 클래스에서 직접 호출할 수 없음. 이는 코드의 재사용성을 높이고, 인터페이스의 메소드 구현을 보다 깔끔하게 유지할 수 있게 함.
1. > [ButtonExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/ButtonExample.java)
* **다중 인터페이스<implements>**
1. > [DaoExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/DaoExample.java)
2. > [DriverTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/DriverTest.java)
3. > [Main](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Main.java)
4. > [PrintText](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/PrintText.java)
5. > [Printable](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Printable.java)
6. > [TV](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/TV.java)
7. > [SoundableExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/SoundableExample.java)
* **인터페이스 상속**
* **다형성**
* **객체 타입 확인<instanceof 연산자>**
1. > [SchoolApp](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/SchoolApp.java)
2. > [Person](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Person.java)
3. > [Staff](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Staff.java)
4. > [Student](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Student.java)
5. > [Teacher](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Teacher.java)
* **외전**
1. > [SwingTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/SwingTest.java)

***
## 자바09 중첩 선언과 익명 객체
**9장**
* **중첩 클래스**: 다른 클래스 내부에 정의된 클래스를 의미.
* **인스턴스, 정적 멤버 클래스**: 인스턴스 멤버 클래스는 외부 클래스의 인스턴스에 속하며, 외부 클래스의 인스턴스 변수와 메서드에 접근할 수 있음. 정적 멤버 클래스는 외부 클래스의 인스턴스와 독립적으로 동작하며, 외부 클래스의 인스턴스 변수와 메서드에 접근할 수 없음.
* **로컬 클래스**: 메서드와 블록 안에서 정의된 클래스
* **바깥 멤버 접근**: 인스턴스 멤버 클래스는 외부 클래스의 인스턴스 멤버와 접근 가능하며, 인스턴스 멤버에 접근하기 위해 바깥 클래스의 인스턴스가 필요. 정적 멤버 클래스는 외부 클래스의 정적 멤버만 접근 가능하며, 바깥 클래스의 인스턴스와는 독립적으로 동작함.
* **중첩 인터페이스**: 클래스 내부에 정의된 인터페이스. 중첩 인터페이스는 바깥 클래스의 정적 멤버로 취급됨.
* **익명 객체**: 이름이 없는 클래스를 인스턴스화하는 방법임. 즉시 사용되며 한 번만 사용되는 클래스임.

***
## 자바10 라이브러리와 모듈
**10장**
* **라이브러리**
* **모듈**
* **응용프로그램 모듈화**
* **모듈 배포용 JAR 파일**
* **패키지 은닉**
* **전이 의존**
* **집합 모듈**
* **리플렉션 허용**
* **자바 표준 모듈**

***
## 외전: 실전 객체 지향 프로그래밍<쇼핑몰 프로그램 개발>
1. > [CellPhone](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/CellPhone.java)
2. > [IShop](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/IShop.java)
3. > [MyShop](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/MyShop.java)
4. > [PayType](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/PayType.java)
5. > [Product](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/Product.java)
6. > [ShopLauncher](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/ShopLauncher.java)
7. > [SmartTV](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/SmartTV.java)
8. > [User](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/User.java)

***
## 자바11 예외 처리
**11장**
* **예외와 예외 클래스**
1. > [InsufficientException](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/InsufficientException.java)
* **예외 처리 코드**
1. > [DataInOutStream](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/DataInOutStream.java)
2. > [FileWriterExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/FileWriterExample.java)
* **예외 종류에 따른 처리**
* **리소스 자동 닫기**
* **예외 떠넘기기**
1. > [AccountExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/AccountExample.java)
2. > [ReadExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/ReadExample.java)
* **사용자 정의 예외**

***
## 자바18 데이터 입출력
**18장**
* **입출력 스트림**
* **바이트 출력 스트림**
* **바이트 입력 스트림**
* **문자 입출력 스트림**
* **보조 스트림**
* **문자 변환 스트림**
* **성능 향상 스트림**
* **기본 타입 스트림**
* **프린트 스트림**
* **객체 스트림**
* **File과 Files 클래스**