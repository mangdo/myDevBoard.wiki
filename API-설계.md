<table>
  <tr>
    <td>기능</td>
    <td>Method</td>
    <td>URL</td>
    <td>요청</td>
    <td>응답</td>
  </tr>
  
  <tr>
    <td>게시글 목록 조회</td>
    <td>GET</td>
    <td>/api/posts</td>
    <td>  </td>
    <td> { <br> [{<br>&nbsp;&nbsp; 'id' : 2, <br>&nbsp;&nbsp; 'title' : '게시글 제목2',<br>&nbsp;&nbsp; 'created_at' : 날짜 <br>}, <br>
                 {<br>&nbsp;&nbsp; 'id' : 1, <br>&nbsp;&nbsp; 'title' : '게시글 제목1',<br>&nbsp;&nbsp; 'created_at' : 날짜 <br>}]<br>} </td>
  </tr>

  <tr>
    <td>게시글 등록</td>
    <td>POST</td>
    <td>/api/posts</td>
    <td>{ <br> 'title' : '게시글의 제목입니다', <br> 'content' : '게시글의 내용입니다.' <br> }</td>
    <td> 작성 성공 여부 </td>
  </tr>

  <tr>
    <td>특정 게시글 조회</td>
    <td>GET</td>
    <td>/api/posts/{id}</td>
    <td>{ <br> 'id' : 1 <br> }</td>
    <td>{ <br>&nbsp;&nbsp; 'id' : 1, <br>&nbsp;&nbsp; 'title' : '게시글 제목1',<br>&nbsp;&nbsp; 'created_at' : 날짜 <br>} </td>
  </tr>

  <tr>
    <td>특정 게시글 삭제</td>
    <td>DELETE</td>
    <td>/api/posts/{id}</td>
    <td>{ <br> 'id' : 1 <br> }</td>
    <td> 삭제 성공 여부 </td>
  </tr>

  <tr>
    <td>특정 게시글 수정 (선택사항)</td>
    <td>PUT</td>
    <td>/api/posts/{id}</td>
    <td>{ <br> 'id' : 1 <br> }</td>
    <td> 수정 성공 여부 </td>
  </tr>

  <tr>
    <td>목록 페이지</td>
    <td>GET</td>
    <td>/</td>
    <td>  </td>
    <td> index.html </td>
  </tr>

  <tr>
    <td>등록 페이지</td>
    <td>GET</td>
    <td>/posts/register</td>
    <td>  </td>
    <td> register.html </td>
  </tr>

  <tr>
    <td>조회 페이지</td>
    <td>GET</td>
    <td>/posts/detail</td>
    <td>  </td>
    <td> detail.html </td>
  </tr>

  <tr>
    <td>수정 페이지 (선택사항) </td>
    <td>GET</td>
    <td>/posts/update</td>
    <td>  </td>
    <td> update.html </td>
  </tr>

</table>