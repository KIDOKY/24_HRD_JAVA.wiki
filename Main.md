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
* JSON(https://github.com/stleary/JSON-java)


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
* **부호/증감 연산자**: (+, -, ++, --)
* **산술 연산자**: (+, -, *, /, %)
* **overflow와 underflow** : 데이터 타입의 범위를 초과하는 계산
* **비교 연산자**: (==, !=, >, <, >=, <=)
* **논리 연산자**: (&&, ||, !)
* **비트 논리/이동 연산자**: (&, |, ^, ~, <<, >>, >>>)
* **대입 연산자**: (=, +=, -=, *=, /=, %=)
* **삼항 연산자**: (? :)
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

* **객체 생성과 클래스 변수/선언**: 객체 생성은 'new'키워드를 사용하여 클래스의 인스턴스를 생성함. 
클래스 변수는 'static'키워드를 사용하여 클래스 전체에서 공유되는 변수를 정의함.
* **필드 선언과 사용**: 필드 선언은 클래스 내에서 객체의 상태를 저장하는 변수이고 접근 제한자와 데이터 타입을 명시함. 
필드 사용은 객체를 통해 필드에 접근하거나 수정함.
1. > [Car](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Car.java)
2. > [CarExam](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/CarExam.java)
3. > [JobApp](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/JobApp.java)
4. > [Person](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Person.java)
* **생성자/메소드 선언과 호출**: 생성자는 객체가 생성될 때 호출되는 특별한 메소드로 객체의 초기화를 담당하고 클래스 이름과 동일하며 반환 타입이 없음. 
메소드는 객체의 동작을 정의하는 함수로 객체의 상태를 변경하거나 정보를 반환함.
1. > [Calculator](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/Calculator.java)
2. > [CalculatorTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day03/CalculatorTest.java)
* **인스턴스 멤버와 정적 멤버, final 필드와 상수**: 인스턴스 멤버는 객체별로 존재하는 필드와 메소드임. 
정적 멤버는 'static'키워드를 사용하여 클래스에 속하는 필드와 메소드로 객체와 무관하게 클래스가 메모리에 로드될 때 생성됨. 
final 필드와 상수는 'final'키워드를 사용하여 수정할 수 없는 필드를 정의하고 보통 상수 값을 표현할 때 사용함.
1. > [Account](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/bankprogram/Account.java)
2. > [BankApplication](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/bankprogram/BankApplication.java)
3. > [Airplane](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Airplane.java)
4. > [SupersonicAirplane](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SupersonicAirplane.java)
5. > [SupersonicAirplaneExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SupersonicAirplaneExample.java)
6. > [JobApp2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/JobApp2.java)
7. > [Company2](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Company2.java)
* **패키지** : 관련된 클래스를 그룹화하여 코드의 구조를 명확히 하고 이름 충돌을 방지하고 'package'키워드를 사용하여 클래스 파일의 상단에 정의함.
* **접근 제한자**:
1. > 'public'은 모든 클래스에서 접근 가능. 
2. > 'protected'는 같은 패키지나 상속받은 클래스에서 접근 가능. 
3. > 'default'는 같은 패키지 내에서만 접근 가능. 
4. > 'private'는 같은 클래스 내에서만 접근 가능.
* **Getter와 Setter**: 'Getter'는 필드의 값을 반환하는 메소드임. 'Setter'는 필드의 값을 설정하는 메소드임.
1. > [Tire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Tire.java)
2. > [HankookTire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/HankookTire.java)
3. > [KumhoTire](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/KumhoTire.java)
4. > [CarExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/CarExample.java)
* **싱글톤 패턴**: 특정 클래스에 대해 오직 하나의 인스턴스만을 생성하고, 전역적으로 그 인스턴스에 접근할 수 있도록 하는 디자인 패턴임.

***
## 자바07 상속
**7장**

* **클래스 상속과 부모 생성자 호출**: 클래스 상속은 'extends'키워드를 사용하여 한 클래스가 다른 클래스를 상속받아 재사용하거나 확장할 수 있음. 
부모 생성자 호출은 자식 클래스의 생성자에서 'super()'를 사용하여 부모 클래스의 생성자를 호출할 수 있고, 
기본적으로 자식 클래스 생성자는 부모 클래스의 기본 생성자를 호출함.
1. > [Phone](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/Phone.java)
2. > [SmartPhone](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SmartPhone.java)
3. > [SmartPhoneExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/SmartPhoneExample.java)
4. > [GameCharacterTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/GameCharacterTest.java)
* **메소드 재정의**: 메소드 재정의(Overriding)는 자식 클래스에서 부모 클래스의 메소드를 다시 정의하여 상속받은 메소드의 동작을 변경할 수 있음. 
'@Override'애너테이션을 사용하여 명시적으로 재정의를 표시할 수 있음.
* **final 클래스와 final 메소드**: final 클래스는 상속을 허용하지 않는 클래스로 'final'키워드를 사용하여 정의함. 
final 메소드는 오버라이딩을 허용하지 않는 메소드로 'final'키워드를 사용하여 정의함.
* **객체 타입 확인<instanceof 연산자>**: instanceof 연산자는 객체가 특정 클래스의 인스턴스인지 또는 그 클래스의 서브클래스의 인스턴스인지 확인할 때 사용함.
1. > [GameCharacterTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day04/GameCharacterTest.java)
* **추상 클래스**: 'abstract'키워드를 사용하여 정의하며 인스턴스를 직접 생성할 수 없음. 
추상 클래스는 하나 이상의 추상 메소드를 포함할 수 있으며 이를 상속받은 자식 클래스에서 구현해야 함.

***
## 자바08 인터페이스
**8장**

* **인터페이스와 구현 클래스 선언**: 인터페이스는 'interface' 키워드를 사용하여 선언함. 인터페이스는 추상 메소드와 상수만을 가질 수 있음. 
구현 클래스는 'implements' 키워드를 사용하여 인터페이스를 구현함. 인터페이스의 모든 메소드를 구현해야 함.
1. > [ActionExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/ActionExample.java)
2. > [AnimalTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/AnimalTest.java)
* **private 메소드**: 인터페이스는 'private' 메소드를 정의할 수 있음. 'private' 메소드는 인터페이스 내부에서만 사용되며, 구현 클래스에서 직접 호출할 수 없음. 
이는 코드의 재사용성을 높이고, 인터페이스의 메소드 구현을 보다 깔끔하게 유지할 수 있게 함.
1. > [ButtonExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/ButtonExample.java)
* **다중 인터페이스<implements>**: 하나의 클래스가 여러 개의 인터페이스를 동시에 구현할 수 있음. 각 인터페이스의 모든 메소드를 구현해야 함.
1. > [DaoExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/DaoExample.java)
2. > [DriverTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/DriverTest.java)
3. > [Main](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Main.java)
4. > [PrintText](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/PrintText.java)
5. > [Printable](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/Printable.java)
6. > [TV](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/TV.java)
7. > [SoundableExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day05/SoundableExample.java)
* **인터페이스 상속**: 인터페이스는 다른 인터페이스를 상속할 수 있으며 상속받은 인터페이스는 상위 인터페이스의 모든 메소드를 포함함.
* **다형성**: 인터페이스를 사용하여 다형성을 구현할 수 있음. 동일한 인터페이스를 구현하는 다양한 클래스의 객체를 동일한 타입으로 다룰 수 있음.
* **객체 타입 확인<instanceof 연산자>**: instanceof 연산자는 객체가 특정 인터페이스를 구현하는지 확인할 때 사용함. 이를 통해 객체가 특정 타입의 인스턴스인지 확인할 수 있음.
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
* **인스턴스, 정적 멤버 클래스**: 인스턴스 멤버 클래스는 외부 클래스의 인스턴스에 속하며, 외부 클래스의 인스턴스 변수와 메서드에 접근할 수 있음. 
정적 멤버 클래스는 외부 클래스의 인스턴스와 독립적으로 동작하며, 외부 클래스의 인스턴스 변수와 메서드에 접근할 수 없음.
* **로컬 클래스**: 메서드와 블록 안에서 정의된 클래스임.
* **바깥 멤버 접근**: 인스턴스 멤버 클래스는 외부 클래스의 인스턴스 멤버와 접근 가능하며, 인스턴스 멤버에 접근하기 위해 바깥 클래스의 인스턴스가 필요함. 
정적 멤버 클래스는 외부 클래스의 정적 멤버만 접근 가능하며, 바깥 클래스의 인스턴스와는 독립적으로 동작함.
* **중첩 인터페이스**: 클래스 내부에 정의된 인터페이스. 중첩 인터페이스는 바깥 클래스의 정적 멤버로 취급됨.
* **익명 객체**: 이름이 없는 클래스를 인스턴스화하는 방법임. 즉시 사용되며 한 번만 사용되는 클래스임.

***
## 자바10 라이브러리와 모듈
**10장**

* **라이브러리**: 자바에서 라이브러리는 재사용 가능한 코드 집합으로 클래스를 포함한 JAR 파일 형태로 배포됨. 
일반적으로 외부 라이브러리나 자바 표준 라이브러리가 이에 해당함.
* **모듈**: 자바 9에서 도입된 모듈 시스템은 코드의 구조를 더 잘 정의하고 의존성을 명확히 하여 애플리케이션을 더 쉽게 관리하고 유지보수할 수 있도록 함. 
모듈은 'module-info.java'파일을 사용하여 정의함.
* **응용프로그램 모듈화**: 애플리케이션을 여러 모듈로 나누어 각 모듈이 독립적이면서도 명확하게 정의된 인터페이스를 통해 상호작용하도록 함. 
이렇게 하면 코드의 재사용성과 유지보수성이 향상됨.
* **모듈 배포용 JAR 파일**: 모듈을 배포할 때는 모듈화된 JAR 파일을 사용하여 모듈의 메타데이터를 포함시킴. 
'module-info.class'파일이 JAR의 루트에 위치하여 모듈의 정보를 제공함.
* **패키지 은닉**: 모듈 시스템을 사용하여 패키지와 클래스의 접근을 제어할 수 있음. 모듈 외부에서 접근할수 없는 내부 API를 정의하고 필요한 패키지만 외부에 공개할 수 있음.
* **전이 의존**: 자바 모듈 시스템에서 모듈 A가 모듈 B를 'requires'하고 모듈 B가 모듈 C를 'requires'하면 모듈 A는 모듈 C를 직접적으로 명시하지 않더라도 모듈 C에 의존하게 됨. 이는 모듈 의존성을 명확히 하고 전이 의존성 관리에 도움을 줌.
* **집합 모듈**: 자바 9에서 도입된 개념으로 모듈을 그룹화하여 큰 모듈을 구성할 수 있는 기능을 제공함. 그러나 이 기능은 표준 자바 API에는 포함되지 않았음. 
일부 자바 플랫폼에서는 이 기능을 활용할 수 있음.
* **리플렉션 허용**: 자바 모듈 시스템에서 모듈 간 리플렉션을 제어할 수 있음. 모듈은 자신의 패키지를 공개하거나 리플렉션을 통해 다른 모듈의 접근을 허용할 수 있음.
이는 보안과 접근 제어를 강화하는데 도움을 줌.
* **자바 표준 모듈**: 자바 9부터 자바 SE 플랫폼은 모듈화되어 제공됨. 
* 주요 표준 모듈에는 
1. > java.base
2. > java.sql
3. > java.logging
4. > java.xml 등이 있으며 각 모듈은 자바 SE의 일부 기능을 제공함.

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

* **예외와 예외 클래스**: 예외는 프로그램 실행 중 발생할 수 있는 예외 상황을 나타내는 객체임. 예외는 일반적으로 예기치 못한 상황이나 오류를 처리하기 위해 사용됨. 
예외 클래스는 'Throwable'클래스를 상속받은 두 가지 주요 클래스가 있음. 'Exception'은 일반적인 예외를 나타내고 런타임 예외와 체크드 예외를 포함함. 'RuntimeException'은 런타임 예외를 나타냄. 주로 프로그래밍 오류로 인해 발생하며 체크드 예외와 달리 컴파일 타임에 처리되지 않아도 됨.
1. > [InsufficientException](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/InsufficientException.java)
* **예외 처리 코드**: 예외가 발생할 수 있는 코드 블록을 'try'블록으로 감싸고, 발생할 수 있는 예외를 'catch'블록에서 처리함. 
필요에 따라 'finally'블록을 추가하여 예외 발생 여부와 관계없이 실행할 코드를 작성할 수 있음.
1. > [DataInOutStream](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/DataInOutStream.java)
2. > [FileWriterExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/FileWriterExample.java)
* **예외 종류에 따른 처리**: 체크트 예외는 컴파일 타임에 처리해야 하는 예외로 'IOException', 'SQLException'등이 있음. 메소드 선언에서 'throws'를 사용하여 체크드 예외를 명시해야 함. 런타임 예외는 컴파일 타임에 처리할 필요가 없는 예외로 'NullPointerException', 'ArrayIndexOutOfBoundsException'등이 있음. 
'try-catch'로 처리하지 않아도 컴파일 오류가 발생하지 않음.
* **리소스 자동 닫기**: 'try-with-resources'문을 사용하여 자동으로 리소스를 닫을 수 있음. 'AutoCloseable' 또는 'Closeable' 인터페이스를 구현한 객체를 사용하면, 'try' 블록이 종료될 때 자동으로 리소스가 닫힘.
* **예외 떠넘기기**: 메소드가 처리하지 않은 예외를 호출한 메소드로 전달할 수 있음. 이를 통해 메소드 서명에서 'throws'키워드를 사용하여 예외를 선언함.
1. > [AccountExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/AccountExample.java)
2. > [ReadExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day06/ReadExample.java)
* **사용자 정의 예외**: 'Exception'클래스를 상속하여 사용자 정의 예외를 만들 수 있음. 이렇게 하면 특정 상황에서 발생하는 예외를 명확하게 처리할 수 있음.

***
## 자바14 멀티 스레드
**14장**

* **멀티 스레드 개념**: 여러 스레드를 이용해 동시에 여러 작업을 처리하는 멀티 스레딩의 기본 개념을 다룸. 
프로그램의 성능을 향상시키고 응답성을 높이는 방법을 학습함.
* **메인 스레드**: 자바 애플리케이션이 실행될 때 자동으로 생성되는 메인 스레드의 역할을 이해함. 
프로그램의 시작점이며 다른 스레드의 생성과 실행을 관리함.
* **작업 스레드 생성과 실행**: 메인 스레드 외에 추가로 작업을 처리할 스레드를 생성하고 실행하는 방법을 배움. 
'Thread'클래스와 'Runnable'인터페이스를 사용하여 스레드를 작성하고 실행해봄.
* **스레드 이름**: 스레드에 이름을 부여하여 디버깅이나 로그 관리 시 스레드를 쉽게 식별할 수 있는 방법을 학습함. 
스레드 이름은 'Thread'클래스와 'setName()'과 'getName()'메소드를 통해 설정하고 조회할 수 있음.
* **스레드 상태**: 스레드의 생명주기를 이해하고 각 상태를 제어하는 방법을 배움. 스레드의 상태를 확인하고 적절히 관리하는 것이 중요함.
* **스레드 동기화**: 여러 스레드가 동시에 공유 자원에 접근할 때 발생할 수 있는 문제를 방지하기 위해 동기화 기법을 학습함. 
'synchronized'키워드를 사용하여 스레드 간의 충돌을 방지하는 방법을 다룸.
* **스레드 안전 종료**: 스레드가 안전하게 종료될 수 있도록 관리하는 방법을 배움. 
스레드를 강제로 종료하는 것은 위험할 수 있으므로 안전하게 종료 신호를 보내는 방법을 알아봄.
* **데몬 스레드**: 메인 스레드가 종료될 때 자동으로 종료되는 데몬 스레드의 개념과 사용 방법을 학습함. 
주로 백그라운드 작업에 사용되며 'setDaemon()'메소드를 통해 설정할 수 있음.
* **스레드풀**: 스레드를 효율적으로 관리하기 위해 여러 스레드를 미리 생성해 두고 필요할 때 재사용하는 스레드풀의 개념을 학습함. 
Java의 'ExecutorService'를 이용해 스레드풀을 구현하는 방법을 다룸.

***
## 자바15 컬렉션 자료구조
**15장**

* **컬렉션 프레임워크**: 객체를 저장하고 조작하는 표준화된 방법을 제공하는 라이브러리임. 
* 주요 인터페이스로는 
1. > collection: 모든 컬렉션의 기본 인터페이스
2. > List: 순서가 있는 요소의 집합
3. > Set: 중복되지 않는 요소의 집합
4. > Map: 키와 값의 쌍으로 저장되는 데이터 구조
* 주요 구현 클래스는 
1. > ArrayList
2. > LinkedList 
3. > HashSet
4. > TreeSet
5. > HashMap
6. > TreeMap
7. > LinkedHashMap
* **List 컬렉션**: 순서가 있는 컬렉션으로 중복된 요소를 허용함.
* 주요 구현 클래스로는
1. > <ArrayList>: 동적 배열을 사용하고 검색 및 인덱스 기반 접근이 빠름
2. > <LinkedList>: 이중 연결 리스트를 사용하고 삽입 및 삭제가 빠름'가 있음
1. > [ListExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day08/ListExample.java)
* **Set 컬렉션**: 중복된 요소를 허용하지 않는 컬렉션임. 
* 주요 구현 클래스로는
1. > HashSet: 해시 테이블을 사용, 빠른 검색 및 삽입 
2. > LinkedHashSet: 해시 테이블과 링크드 리스트를 사용, 순서 보장
3. > TreeSet: 이진 검색 트리를 사용, 요소가 정렬됨'이 있고 특징은 순서가 보장되지 않거나 정렬된 순서를 보장함
* **Map 컬렉션**: Map은 키와 값의 쌍으로 데이터를 저장함. 
* 주요 구현 클래스로는
1. > HashMap: 해시 테이블을 사용, 빠른 검색함
2. > LinkedHashMap: 해시 테이블과 링크드 리스트를 사용, 순서 보장함
3. > TreeMap: 이진 검색 트리를 사용, 정렬된 순서'가 있음
4. 특징은 키는 유일해야 하며, 값은 중복될 수 있음.
* **검색 기능을 강화시킨 컬렉션**: 
1. > Collections.binarySearch(List<T> list, T key): 정렬된 리스트에서 이진 검색 수행
2. > Stream API: 복잡한 검색 및 필터링 작업을 수행할 수 있는 유용한 기능 제공
* **LIFO와 FIFO 컬렉션**: LIFO (Last In, First Out)로는 
1. > Stack: 마지막에 추가된 요소가 가장 먼저 제거됨
* FIFO (First In, First Out)로는
1. > Queue: 가장 먼저 추가된 요소가 가장 먼저 제거됨
* 주요 구현 클래스로는
1. > LinkedList (FIFO 큐 구현)
2. > PriorityQueue: 우선순위에 따라 요소를 처리
* **동기화된 컬렉션**: 멀티스레드 환경에서 안전하게 사용할 수 있도록 synchronized된 컬렉션을 제공함. 
* 주요 클래스로는
1. > Collections.synchronizedList(List<T> list)
2. > Collections.synchronizedSet(Set<T> set) 
3. > Collections.synchronizedMap(Map<K, V> map)
* **수정할 수 없는 컬렉션**: 변경할 수 없는 읽기 전용 컬렉션을 제공함.
* 주요 클래스로는
1. > Collections.unmodifiableList(List<T> list)
2. > Collections.unmodifiableSet(Set<T> set)
3. > Collections.unmodifiableMap(Map<K, V> map)

***
## 자바18 데이터 입출력
**18장**

* **입출력 스트림**: 자바의 입출력 시스템은 스트림(stream) 기반으로 설계되어 있음. 스트림은 데이터의 흐름을 추상화한 것임. 
1. > 입력 스트림('InputStream'): 데이터를 읽는데 사용함.
2. > 출력 스트림('OutputStream'): 데이터를 쓰는데 사용함.
1. > [InputStreamTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/InputStreamTest.java)
2. > [ServerExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/ServerExample.java)
* **바이트 출력 스트림**: 바이트 단위로 데이터를 출력하는 스트림임. 'OutputStream'클래스를 상속하는 다양한 클래스가 있으며 주요 클래스는 다음과 같음. 
1. > FileOutputStream: 파일에 바이트를 쓸 때 사용함. 
2. > BufferedOutStream: 성능을 향상시키기 위해 버퍼링을 사용함.
1. > [FileOut](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/FileOut.java)
* **바이트 입력 스트림**: 바이트 단위로 데이터를 읽는 스트림임. 'InputStream'클래스를 상속하는 다양한 클래스가 있으며 주요 클래스는 다음과 같음. 
1. > FileInputStream: 파일에서 바이트를 읽을 때 사용함. 
2. > BufferedInputStream: 성능을 향상시키기 위해 버퍼링을 사용함.
* **문자 입출력 스트림**: 문자 단위로 데이터를 읽고 쓰는 스트림임. 'Reader'와 'Writer'클래스를 상속하며 문자 인코딩을 처리함. 
1. > FileReader: 파일에서 문자를 읽을 때 사용함. 
2. > FileWriter: 파일에 문자를 쓸 때 사용함. 
3. > BufferedReader: 버퍼링을 통해 성능을 향상시킴. 
4. > BufferedWriter: 버퍼링을 통해 성능을 향상시킴.
1. > [FileCopyAndConsoleOut](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/FileCopyAndConsoleOut.java)
* **보조 스트림**: 다른 스트림을 보조하여 기능을 추가하는 스트림임. 예를 들어, 데이터의 읽기/쓰기를 보다 효율적으로 하거나 데이터 형식을 변환하는데 사용됨.
'BufferedInputStream'/'BufferedOutputStream'은 성능 향상을 위해 데이터를 버퍼링함.
'DataInputStream'/'DataOutputStream'는 기본 데이터 타입을 읽고 쓸 수 있도록 지원함.
* **문자 변환 스트림**: 문자 인코딩과 디코딩을 처리하는 스트림임. 'InputStreamReader'와 'OutputStreamWriter'를 사용하여 바이트 스트림과 문자 스트림 간의 변환을 수행함.
* **성능 향상 스트림**: 성능을 향상시키기 위해 버퍼링 또는 다른 기술을 사용하는 스트림임. 'BufferedInputStream', 'BufferedOutputStream', 'BufferedReader', 'BufferedWriter'등이 포함됨. 버퍼를 사용하여 성능을 크게 향상시킬 수 있음.
* **기본 타입 스트림**: 자바의 기본 데이터 타입을 효율적으로 읽고 쓸 수 있는 스트림임. 
'DataInputStream'은 기본 데이터 타입을 읽는 데 사용함. 
'DataOutputStream'은 기본 데이터 타입을 쓰는 데 사용함.
* **프린트 스트림**: 데이터를 포맷하여 출력하는 스트림임. 'printStream'과 'PrintWriter'를 사용하여 다양한 데이터 형식을 쉽게 출력할 수 있음.
* **객체 스트림**: 객체를 직렬화하여 파일에 저장하거나 파일에서 읽어 객체를 복원하는데 사용함. 'ObjectInputStream'과 'ObjectOutputStream'을 사용하여 객체를 읽고 쓸 수 있음.
* **File과 Files 클래스**: 
File 클래스는 파일과 디렉토리를 다루기 위한 클래스이고 파일의 존재 여부 확인, 파일 생성, 삭제, 파일 속성 조회 등을 제공함.
Files 클래스는 자바 7부터 제공되는 'java.nio.file'패키지의 클래스임. 파일과 디렉토리를 보다 현대적이고 효율적인 방법으로 처리할 수 있음.
1. > [FilesExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/FilesExample.java)

***
## 자바19 네트워크 입출력
**19장**

* **IP 주소 얻기**: 로컬 호스트와 원격 서버의 IP 주소를 확인하고, IPv4와 IPv6의 차이점을 설명함.
1. > [InetAddressExam](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/InetAddressExam.java)
* **TCP 네트워킹**: 신뢰성 있는 데이터 전송을 위해 사용되는 TCP 프로토콜의 특징을 이해하고, 클라이언트와 서버 간 통신을 구현함. 
Java의 Socket과 ServerSocket 클래스를 사용하여 실제 네트워킹 프로그램을 작성함.
1. > [EchoClient](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/EchoClient.java)
2. > [EchoServer](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/EchoServer.java)
* **UDP 네트워킹**: TCP와 달리 비연결성 프로토콜인 UDP의 특징을 학습하고, DatagramSocket과 DatagramPacket 클래스를 이용해 데이터 송수신을 구현함. 
주로 빠른 전송이 필요한 경우 사용됨.
* **서버의 동시 요청 처리**: 여러 클라이언트의 요청을 동시에 처리하기 위한 멀티스레드 서버를 구현함. 동시성 문제와 스레드 안전성의 중요성에 대해 이해함.
* **JSON 데이터 형식**: 네트워크에서 주고 받는 데이터를 구조화된 형식으로 표현하기 위해 JSON을 사용함. 
JSON의 기본 구조를 학습하고 이를 이용해 데이터를 송수신 및 파싱하는 방법을 배움.
* **TCP 채팅 프로그램**: 앞에서 배운 TCP 네트워킹 개념을 활용해 간단한 채팅 프로그램을 구현함. 클라이언트와 서버 간 실시간으로 메시지를 주고받는 기능을 작성함.
1. > [ClientExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/ClientExample.java)
2. > [ConsoleChatServer](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day07/ConsoleChatServer.java)
3. > [ConsoleChatClient](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day08/ConsoleChatClient.java)
4. > [MultiClient](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day08/MultiClient.java)
5. > [MultiServer](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day08/MultiServer.java)

***
## 자바20 컬렉션 자료구조
**20장**

* JDBC 개요
* 데이터 저장
1. > [DBTest](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/DBTest.java)
2. > [BoardInsertExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/BoardInsertExample.java)
3. > [UserinsertExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/UserinsertExample.java)
* 데이터 수정
* 데이터 삭제
* 데이터 읽기
1. > [BoardSelectExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/BoardSelectExample.java)
2. > [UserSelectExample](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/UserSelectExample.java)
3. > [PersonSelect](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/PersonSelect.java)
4. > [Person](https://github.com/KIDOKY/24_HRD_JAVA/blob/main/day09/Person.java)
* 프로시저와 함수 호출
* 트랜잭션 처리
* 게시판 구현