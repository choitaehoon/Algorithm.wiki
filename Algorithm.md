
#  알고리즘 이론 정리<br/>
퀵정렬<br/>
1.기준값을 맨 뒤로 잡을때<br/>
맨앞에서 부터 검사 하는데 기준값 보다 작으면 1구역에 있다는 것이다 1구역 변수를 i = start-1 해주고 j와 swap한다 이 동작을 end-1까지한다<br/>

	static int partition(int[] a, int start, int end) 
	{ 
		int value = a[end]; 
		int i = start - 1;
		for (int j = start; j <= end - 1; ++j)
			if (a[j] < value)
				swap(a, ++i, j);
		swap(a, i + 1, end); 
		return i + 1;
	}
2.기준 값이 맨 앞으로 잡을 때<br/>
맨 뒤부터 검사 하는데 기준 값이 보다 작으면 1구역에 있다는 것이다 . 1구역 변수를 end-1 해주고 j와 swap한다. 이동장을 start-1 까지 한다 <br/>
<pre><code>
	static int partition(int[] a, int start, int end) { 
		int value = a[start];
		int i=end+1; 
		for(int j=end; j>=start+1; --j)
			if(value < a[j])
				swap(a, --i, j);
		swap(a, i-1, start);
		return i-1;
	}

</pre></code>