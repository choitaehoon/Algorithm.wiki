
#  알고리즘 이론 정리<br/>
<h5> 퀵정렬<br/>
1.기준값을 맨 뒤로 잡을때<br/>
맨앞에서 부터 검사 하는데 기준값 보다 작으면 1구역에 있다는 것이다 1구역 변수를 ++i 해주고 j와 swap한다 이 동작을 end-1까지한다<br/>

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


