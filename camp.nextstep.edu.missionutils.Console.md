### camp.nextstep.edu.missionutils.Console 이 무엇일까?

**우아한 테크코스에서 직접 만들어서 사용하는 라이브러인듯 하다.**

- **readLine()**
- **getInstance()**
- **isClosed()**

이렇게 3개의 메소드가 있다.

---

- 사용자가 입력하는 값은 `camp.nextstep.edu.missionutils.Console`의 `readLine()`을 활용한다.

이런 요구사항이 있었으니 `readLine()` 부터 알아보도록 하자

```java
public static String readLine() {
		return getInstance().nextLine();
}
```

```java
private static Scanner getInstance() {
		if (Objects.isNull(scanner) || isClosed()) {
				scanner = new Scanner(System.in);
		}
		return scanner;
}
```

살펴보면, `getInstance().nextLine()` 을 반환하고 있다.

그러면 `getInstance()` 메소드는 무엇일까

찾아보면 **Scanner** 객체를 생성하는 메소드이다!

**그렇게 `scanner.nextLine();` 을 사용하는 것이다.!**

그럼 어떤 메소드가 더 있을까?

`private static boolean isClosed()` 이라는 메소드가 있다.

```java
private static boolean isClosed() {
		try {
				final Field sourceClosedField = Scanner.class.getDeclaredField("sourceClosed");
				sourceClosedField.setAccessible(true);
				return sourceClosedField.getBoolean(scanner);
		} catch (final Exception e) {
				System.out.println("unable to determine if the scanner is closed.");
		}
		return true;
}
```

어렵다.

찾아보도록 하자.

`**getDeclaredField` 는 특정 인스턴스의 멤버변수, 메소드 등에 접근할 수 있다고 한다.**

그리고 Scanner 클래스를 들어가서 살펴보면

`private boolean sourceClosed = false;` 이렇게 적혀있는 모습을 확인할 수 있는데

`Scanner.class.getDeclaredField("sourceClosed");` 여기에 적혀있는 `sourceClosed` 와 같은 부분이다!

즉, `final Field sourceClosedField = Scanner.class.getDeclaredField("sourceClosed");` 를 통해서 `sourceClosedField`  가 `private boolean sourceClosed = false;` 라는 멤버 변수에 접근할 수 있었다.

**`setAccessible` 는 멤버변수의 값에 대한 접근을 허용해주는 역할을 하는 것이다.**

따라서 `sourceClosedField.setAccessible(true);` 이것을 통해서 멤버 변수 값에 대한 접근을 허용하는 것이다.

`return sourceClosedField.getBoolean(scanner);` 이는 Filed 클래스의 getBoolean()을 이용하는 듯 한데 대략적으로 scanner의 객체 존재 여부를 리턴하는 것이다.

```java
final Field sourceClosedField = Scanner.class.getDeclaredField("sourceClosed");
//멤버 변수에 접근할 수 있도록 해준다.
sourceClosedField.setAccessible(true);
//멤버 변수의 값에 접근을 허용해준다.
return sourceClosedField.getBoolean(scanner);
//scanner객체의 여부를 리턴한다.
```

이렇게 해석할 수 있을 듯 하다.

### 정리

- **readLine()        → Scanner 객체의 readLine() 동일하게 사용할 수 있도록 해주는 메소드이다.**
- **getInstance()   → Scanner 객체를 생성해주는 메소드이다.**
- **isClosed()         → Scanner 객체의 여부를 반환하는 메소드이다.**