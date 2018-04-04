# Duality
쌍대성이라고 불리는 용어. Pull 방식과 Push 방식을 쌍대성이라고 한다. (궁극적인 기능은 똑같으나, 반대 방향으로 표현)<br/>
`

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
`