# Duality
쌍대성이라고 불리는 용어. Pull 방식과 Push 방식을 쌍대성이라고 한다. (궁극적인 기능은 똑같으나, 반대 방향으로 표현)<br/>
List<Integer> list = Arrays.asList(1,2,3 ... 10); 을 통해서 1~10을 찍는 예제를 통해서 Pull 방식과 Push 방식을 알아보자.

* Pulling 방식

```
	Iterable<Integer> iter = () -> new Iterator<Integer>() {
		int i = 0;
		final static int MAX = 10;

		@Override
		public Integer next() {
			// TODO Auto-generated method stub
			return ++i;
		}

		@Override
		public boolean hasNext() {
			// TODO Auto-generated method stub
			return i < MAX;
		}
	};
	
	for(Integer i : iter) {
		System.out.println(i);
	}
	
	for(Iterator<Integer> it = iter.iterator(); it.hasNext();) {
		System.out.println(it.next());
	}
```

* 위의 방식으로 구현할 수 있는데, 이런 방식을 Pulling 방식이라고 한다. (내가 그 다음 것을 줘! 해서 갖고오고 있다. -> it.next())<br/>
* 어떤 소스를 사용하는 쪽에서 끌어오는 방식 <br/>
* 이와 반대로 Observable이라는 개념이 있는데 이 방식으로 구현한 것이 Pushing 방식이라고 한다.
