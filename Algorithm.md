
# 알고리즘 에러 정리
<h3>4월4일<br/>
<h5>contain메소드 부분에서 탐색할 때 맨 첫번째로 값이 동일하다면 true를 반환 하게 놔야 하는데
<pre><code>
if(left == null && right == null) //다음 노드가 없다면 false
    return false;
if(this.value == value) //값이 있다면 true
    return true;
</code></pre></br>
이렇게 구현해서 맨 마지막 노드가 값이 있어도 false를 반환하게 된다. 맨 먼저 값이 맞는지 검사해야한다