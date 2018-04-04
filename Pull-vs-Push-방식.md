# Duality
쌍대성이라고 불리는 용어. Pull 방식과 Push 방식을 쌍대성이라고 한다. (궁극적인 기능은 똑같으나, 반대 방향으로 표현)<br/>

List<Integer> list = Arrays.asList(1,2,3); 은 Iterable<Integer> iter = Arrays.asList(1,2,3); 으로도 구현할 수 있다. <br/>
Collection은 Iterable을 상속받고 있으므로, Iterable의 기능을 갖고있다. <br/>
Collection이 아니더라도, for-each에는 Iterable을 구현하고 있는 object가 있다면 사용할 수 있다. <br/>


`	Iterable<Integer> iter = () -> new Iterator<Integer>() {`
		`int i = 0;`
		`final static int MAX = 10;`

		`@Override`
		`public Integer next() {`
			`// TODO Auto-generated method stub`
			`return ++i;`
		`}`

		`@Override`
		`public boolean hasNext() {`
			`// TODO Auto-generated method stub`
			`return i < MAX;`
		`}`
	`};`
	
	`for(Integer i : iter) {`
		`System.out.println(i);`
	`}`
	
`//	for(Iterator<Integer> it = iter.iterator(); it.hasNext();) {`
`//		System.out.println(it.next());`
`//	}`

</br>

