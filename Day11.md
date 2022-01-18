## 일급 컬렉션

미션 중 type을 직접 지정해서 type과 byte 크기를 저장해야 할 필요가 있었다. 단순히 Memory class 에서 `Map<String, Integer> typeMap = new HashMap<>()` 처럼 두어 관리할 수도 있었겠지만 예외처리도 필요했기 때문에 Memory Class에서 바로 관리하기에는 무리가 있다고 판단했다. 따라서 일급 컬렉션을 흉내내서 TypeStorage Class 를 만들었다.

<br>

~~사실 자바에서 일급 컬렉션은 Wrapping한 Collection 외 다른 멤버 변수가 없는 상태를 말한다. 내가 구현한 `TypeStorage` 는 `typeMap` 이외에 `typeSet` 도 있기 때문에 일급 컬렉션은 아니다. -> 일급 컬렉션 인 척 하고 싶어서 흉내내었다고 표현했다.~~ 😅

Map에서 `containsKey()` 메서드를 이용해서 이미 key값이 존재하고 있는지를 체크할 수 있었다. 따라서 Set을 사용할 필요가 없어져 TypeStorage는 일급 컬렉션으로 리팩토링 할 수 있었다. 제 코드를 보시고 조언 해주신 `후`에게 정말 감사드린다 🙏 

<br>

TypeStorage Class Code

```java
public class TypeStorage {

	private final Map<String, Integer> typeMap;

	public TypeStorage() {
		typeMap = new HashMap<>();
	}

	public void putType(String type, int length) {
		if (this.typeMap.containsKey(type)) {
			throw new IllegalArgumentException("이미 정의된 type입니다.");
		}
		validateLength(length);

		this.typeMap.put(type, length);
	}

	private void validateLength(int length) {
		if (length == 1 || length == 2 || length == 4 ||
		length == 8 || length == 16 || length == 32) {
			return;
		}
		throw new IllegalArgumentException("잘못된 length값을 입력했습니다.");
	}

	public int getTypeLength(String type) {
		for (String s : typeMap.keySet()) {
			if (s.equals(type)) {
				return typeMap.get(type);
			}
		}
		throw new IllegalArgumentException("정의되지 않은 type입니다.");
	}

}
```

Memory Class

```java

private final TypeStorage typeStorage = new TypeStorage();

public void setSize(String type, int length) {

	this.typeStorage.putType(type, length);
}
```
-> type에 대한 예외처리 로직이 모두 TypeStorage()로 들어가면서 Memory Class가 굉장히 단순화되었다.

또한 TypeStorage 객체를 들고 다니기 용이해서 StackArea Class에도 TypeStorage 객체를 들고 다니며 사용하기 간편했다.

<br>

### 일급 컬렉션

```java
public class LottoService {
	private static final int LOTTO_NUMBERS_SIZE = 6;
	
	public createLottoNumber() {
		List<Integer> lottoNumbers = createNonDuplicateNumbers();
		validateSize(lottoNumbers);
		validateDuplicate(lottoNumbers);

		//LottoService 에 대한 로직 계속 실행
		// ex) 로또 번호와 같다면 1등 당첨 ...
		//     -> 1등 금액 = 총 상금 * 0.5 / 1등 사람 수 ...

	}

	private validateSize(List<Integer> lottoNumbers) {
		if(lottoNumbers.size() != LOTTO_NUMBERS_SIZE) {
			throw new IllegalArgumentException("로또 번호는 6개만 가능합니다.");
		}

	}

	private validateDuplicate(List<Integer> lottoNumbers) {
		Set<Integer> nonDuplicateNumbers = new HashSet<>(lottoNumbers);
		if(nonDuplicateNumbers.size() != LOTTO_NUMBERS_SIZE) {
			throw new IllegalArgumentException("로또 번호는 중복될 수 없습니다.");
		}

	}
}
```

로또 번호 조건
- 6개의 숫자
- 숫자는 서로 중복 X

-> 로또 번호가 필요한 모든 장소에서 검증로직을 거쳐야 함

<br>

로또 번호 조건을 로또서비스 클래스에서 다 만족시키며 구현하기에는 클래스가 무거워짐

-> 항상 6개의 중복되지않는 숫자를 `List<Integer>`로 반환해주는 클래스를 만들면 됨. 


```java
public class LottoTicket {
	private static final int LOTTO_NUMBERS_SIZE = 6;

	private final List<Integer> lottoNumbers;
	
	public LottoTicket(List<Integer> lottoNumbers) {
		validateSize(lottoNumbers);
		validateDuplicate(lottoNumbers);
		this.lottoNumbers = lottoNumbers;
	}

	private validateSize(List<Integer> lottoNumbers) {
		if(lottoNumbers.size() != LOTTO_NUMBERS_SIZE) {
			throw new IllegalArgumentException("로또 번호는 6개만 가능합니다.");
		}

	}

	private validateDuplicate(List<Integer> lottoNumbers) {
		Set<Integer> nonDuplicateNumbers = new HashSet<>(lottoNumbers);
		if(nonDuplicateNumbers.size() != LOTTO_NUMBERS_SIZE) {
			throw new IllegalArgumentException("로또 번호는 중복될 수 없습니다.");
		}

	}
}
```

```java
public class LottoService {
	LottoTicket lottoTicket = new LottoTicket(createNonDuplicateNumbers());
	
		//LottoService 에 대한 로직 계속 실행
		// ex) 로또 번호와 같다면 1등 당첨 ...
		//     -> 1등 금액 = 총 상금 * 0.5 / 1등 사람 수 ...

}
```

<br>

**일급 컬렉션의 장점**

1. 불변을 보장
- 일급 컬렉션을 통해서 사용할 함수만 public으로 해놓고 getter()와 setter()를 아예 안 두어서 불변을 보장할 수 있음

```java
public class Orders {
	private final List<Order> orders;

	public Orders(List<Order> orders) {
		this.orders = orders;
	}

	public long getAmountSum() {
		return orders.stream()
			.mapToLong(Order::getAmount)
			.sum();
	}

}
```

Orders 객체를 사용하는 클래스에서는 값을 절대 변경하거나 추가할 수 없고 단지 getAmountSum()만 사용 가능하다. 이렇게 컬렉션으로 불변을 유지할 수 있게 된다.

2. 이름이 있는 컬렉션 -> 가독성이 좋은 코드 작성 가능
3. 일급 컬렉션을 사용하고 있는 클래스의 역할을 가볍게 할 수 있음 (클래스가 가벼워짐)

<br>

[참고자료 - jojoldu님 블로그](https://jojoldu.tistory.com/412) ,[참고자료 - tigger님 블로그](https://velog.io/@tigger/%EC%9D%BC%EA%B8%89-%EC%BB%AC%EB%A0%89%EC%85%98)
