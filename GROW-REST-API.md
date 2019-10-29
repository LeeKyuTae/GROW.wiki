<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<!--[if IE]><meta http-equiv="X-UA-Compatible" content="IE=edge"><![endif]-->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="generator" content="Asciidoctor 1.5.8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Open+Sans:300,300italic,400,400italic,600,600italic%7CNoto+Serif:400,400italic,700,700italic%7CDroid+Sans+Mono:400,700">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
</head>
<body class="book toc2 toc-left">
<div id="header">
<h1>GROW REST API GUIDE</h1>
<div id="toc" class="toc2">
<div id="toctitle">Table of Contents</div>
<ul class="sectlevel0">
<li><a href="#overview">개요</a>
<ul class="sectlevel1">
<li><a href="#overview-http-verbs">HTTP 동사</a></li>
<li><a href="#overview-http-status-codes">HTTP 상태 코드</a></li>
<li><a href="#overview-errors">오류</a></li>
</ul>
</li>
<li><a href="#resources">리소스</a>
<ul class="sectlevel2">
<li><a href="#resources-exercise-create">운동 정보 생성</a>
<ul class="sectlevel3">
<li><a href="#resources-exercise-create_response_fields">Response fields</a></li>
<li><a href="#resources-exercise-create_curl_request">Example request</a></li>
<li><a href="#resources-exercise-create_http_request">HTTP request</a></li>
<li><a href="#resources-exercise-create_http_response">Example response</a></li>
<li><a href="#resources-exercise-create_request_body">Request body</a></li>
<li><a href="#resources-exercise-create_response_body">Response body</a></li>
<li><a href="#resources-exercise-create_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-exercise-get">운동 정보 가져오기</a>
<ul class="sectlevel3">
<li><a href="#resources-exercise-get_curl_request">Example request</a></li>
<li><a href="#resources-exercise-get_response_body">Response body</a></li>
<li><a href="#resources-exercise-get_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-routine-create">루틴 기본 정보 생성</a>
<ul class="sectlevel3">
<li><a href="#resources-routine-create_response_fields">Response fields</a></li>
<li><a href="#resources-routine-create_curl_request">Example request</a></li>
<li><a href="#resources-routine-create_http_request">HTTP request</a></li>
<li><a href="#resources-routine-create_http_response">Example response</a></li>
<li><a href="#resources-routine-create_request_body">Request body</a></li>
<li><a href="#resources-routine-create_response_body">Response body</a></li>
<li><a href="#resources-routine-create_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-routine-get">루틴 정보 가져오기</a>
<ul class="sectlevel3">
<li><a href="#resources-routine-get_curl_request">Example request</a></li>
<li><a href="#resources-routine-get_http_request">HTTP request</a></li>
<li><a href="#resources-routine-get_request_body">Request body</a></li>
<li><a href="#resources-routine-get_http_response">Example response</a></li>
<li><a href="#resources-routine-get_response_body">Response body</a></li>
<li><a href="#resources-routine-get_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-add-exercise-routine">루틴에 운동 정보 등록하기</a>
<ul class="sectlevel3">
<li><a href="#resources-add-exercise-routine_curl_request">Example request</a></li>
<li><a href="#resources-add-exercise-routine_http_request">HTTP request</a></li>
<li><a href="#resources-add-exercise-routine_request_body">Request body</a></li>
<li><a href="#resources-add-exercise-routine_http_response">Example response</a></li>
<li><a href="#resources-add-exercise-routine_response_body">Response body</a></li>
<li><a href="#resources-add-exercise-routine_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-get-routine-full-infromation">루틴 상세 정보 가져오기</a>
<ul class="sectlevel3">
<li><a href="#resources-get-routine-full-infromation_curl_request">Example request</a></li>
<li><a href="#resources-get-routine-full-infromation_http_request">HTTP request</a></li>
<li><a href="#resources-get-routine-full-infromation_request_body">Request body</a></li>
<li><a href="#resources-get-routine-full-infromation_http_response">Example response</a></li>
<li><a href="#resources-get-routine-full-infromation_response_body">Response body</a></li>
<li><a href="#resources-get-routine-full-infromation_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-create-routine-category">운동 카테고리를 생성한다.</a>
<ul class="sectlevel3">
<li><a href="#resources-create-routine-category_curl_request">Example request</a></li>
<li><a href="#resources-create-routine-category_http_request">HTTP request</a></li>
<li><a href="#resources-create-routine-category_request_body">Request body</a></li>
<li><a href="#resources-create-routine-category_http_response">Example response</a></li>
<li><a href="#resources-create-routine-category_response_body">Response body</a></li>
<li><a href="#resources-create-routine-category_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-add-routine-to-category">루틴 카테고리에 루틴을 등록한다.</a>
<ul class="sectlevel3">
<li><a href="#resources-add-routine-to-category_curl_request">Example request</a></li>
<li><a href="#resources-add-routine-to-category_http_request">HTTP request</a></li>
<li><a href="#resources-add-routine-to-category_request_body">Request body</a></li>
<li><a href="#resources-add-routine-to-category_http_response">Example response</a></li>
<li><a href="#resources-add-routine-to-category_response_body">Response body</a></li>
<li><a href="#resources-add-routine-to-category_response_fields">Response fields</a></li>
</ul>
</li>
<li><a href="#resources-get-category-with-routines-info">루틴 카테고리 상세정보를 가져온다.</a>
<ul class="sectlevel3">
<li><a href="#resources-get-category-with-routines-info_curl_request">Example request</a></li>
<li><a href="#resources-get-category-with-routines-info_http_request">HTTP request</a></li>
<li><a href="#resources-get-category-with-routines-info_request_body">Request body</a></li>
<li><a href="#resources-get-category-with-routines-info_http_response">Example response</a></li>
<li><a href="#resources-get-category-with-routines-info_response_body">Response body</a></li>
<li><a href="#resources-get-category-with-routines-info_response_fields">Response fields</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<h1 id="overview" class="sect0"><a class="link" href="#overview">개요</a></h1>
<div class="sect1">
<h2 id="overview-http-verbs"><a class="link" href="#overview-http-verbs">HTTP 동사</a></h2>
<div class="sectionbody">
<div class="paragraph">
<p>본 REST API에서 사용하는 HTTP 동사(verbs)는 가능한한 표준 HTTP와 REST 규약을 따릅니다.</p>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">동사</th>
<th class="tableblock halign-left valign-top">용례</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>GET</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">리소스를 가져올 때 사용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>POST</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">새 리소스를 만들 때 사용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>PUT</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기존 리소스를 수정할 때 사용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>PATCH</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기존 리소스의 일부를 수정할 때 사용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>DELETE</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기존 리소스를 삭제할 떄 사용</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect1">
<h2 id="overview-http-status-codes"><a class="link" href="#overview-http-status-codes">HTTP 상태 코드</a></h2>
<div class="sectionbody">
<div class="paragraph">
<p>본 REST API에서 사용하는 HTTP 상태 코드는 가능한한 표준 HTTP와 REST 규약을 따릅니다.</p>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">상태 코드</th>
<th class="tableblock halign-left valign-top">용례</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>200 OK</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">요청을 성공적으로 처리함</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>201 Created</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">새 리소스를 성공적으로 생성함. 응답의 <code>Location</code> 헤더에 해당 리소스의 URI가 담겨있다.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>204 No Content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기존 리소스를 성공적으로 수정함.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>400 Bad Request</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">잘못된 요청을 보낸 경우. 응답 본문에 더 오류에 대한 정보가 담겨있다.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>404 Not Found</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">요청한 리소스가 없음.</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect1">
<h2 id="overview-errors"><a class="link" href="#overview-errors">오류</a></h2>
<div class="sectionbody">
<div class="paragraph">
<p>에러 응답이 발생했을 때 (상태 코드 &gt;= 400), 본문에 해당 문제를 기술한 JSON 객체가 담겨있다. 에러 객체는 다음의 구조를 따른다.</p>
</div>
<div class="dlist">
<dl>
<dt class="hdlist1">include</dt>
<dd>
<p>예를 들어, 잘못된 요청으로 이벤트를 만들려고 했을 때 다음과 같은 <code>400 Bad Request</code> 응답을 받는다.</p>
</dd>
<dt class="hdlist1">include</dt>
</dl>
</div>
</div>
</div>
<h1 id="resources" class="sect0"><a class="link" href="#resources">리소스</a></h1>
<div class="sect2">
<h3 id="resources-exercise-create"><a class="link" href="#resources-exercise-create">운동 정보 생성</a></h3>
<div class="paragraph">
<p>'POST' 요청을 사용해서 운동 정보를 등록할 수 있다.</p>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_response_fields"><a class="link" href="#resources-exercise-create_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exercisePartials</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 적용 부위</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseMotions</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 동작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseTool</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 기구</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_curl_request"><a class="link" href="#resources-exercise-create_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/exercise' -i -X POST \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json' \
    -d '{
  "exerciseName" : "더블 펀치 어셈블",
  "exercisePartials" : [ "Chest", "Arm" ],
  "exerciseMotions" : [ "Press", "Squat" ],
  "exerciseTool" : "Barbell"
}'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_http_request"><a class="link" href="#resources-exercise-create_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /exercise HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080
Content-Length: 170

{
  "exerciseName" : "더블 펀치 어셈블",
  "exercisePartials" : [ "Chest", "Arm" ],
  "exerciseMotions" : [ "Press", "Squat" ],
  "exerciseTool" : "Barbell"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_http_response"><a class="link" href="#resources-exercise-create_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: http://localhost:8080/exercise/1
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 191

{
  "exerciseId" : 1,
  "exerciseName" : "더블 펀치 어셈블",
  "exercisePartials" : [ "Chest", "Arm" ],
  "exerciseMotions" : [ "Press", "Squat" ],
  "exerciseTool" : "Barbell"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_request_body"><a class="link" href="#resources-exercise-create_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "exerciseName" : "더블 펀치 어셈블",
  "exercisePartials" : [ "Chest", "Arm" ],
  "exerciseMotions" : [ "Press", "Squat" ],
  "exerciseTool" : "Barbell"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_response_body"><a class="link" href="#resources-exercise-create_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "exerciseId" : 1,
  "exerciseName" : "더블 펀치 어셈블",
  "exercisePartials" : [ "Chest", "Arm" ],
  "exerciseMotions" : [ "Press", "Squat" ],
  "exerciseTool" : "Barbell"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-create_response_fields"><a class="link" href="#resources-exercise-create_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exercisePartials</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 적용 부위</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseMotions</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 동작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseTool</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 기구</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-exercise-get"><a class="link" href="#resources-exercise-get">운동 정보 가져오기</a></h3>
<div class="paragraph">
<p>'GET' 요청을 사용해서 운동 정보를 가져올 수 있다.</p>
</div>
<div class="sect3">
<h4 id="resources-exercise-get_curl_request"><a class="link" href="#resources-exercise-get_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/exercise?exerciseId=1' -i -X GET \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-get_response_body"><a class="link" href="#resources-exercise-get_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "exerciseId" : 1,
  "exerciseName" : "벤치 프레스",
  "exercisePartials" : [ "Chest" ],
  "exerciseMotions" : [ "Press" ],
  "exerciseTool" : "Barbell"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-exercise-get_response_fields"><a class="link" href="#resources-exercise-get_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exercisePartials</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 적용 부위</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseMotions</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 동작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseTool</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 기구</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-routine-create"><a class="link" href="#resources-routine-create">루틴 기본 정보 생성</a></h3>
<div class="paragraph">
<p>'POST' 요청을 사용해서 루틴 정보를 등록할 수 있다.</p>
</div>
<div class="sect3">
<h4 id="resources-routine-create_response_fields"><a class="link" href="#resources-routine-create_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>responses[].routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>responses[].routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴명</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="resources-routine-create_curl_request"><a class="link" href="#resources-routine-create_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/routine' -i -X POST \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json' \
    -d '{
  "categoryId" : 4,
  "routineName" : "FINAL test"
}'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-create_http_request"><a class="link" href="#resources-routine-create_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /routine HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080
Content-Length: 57

{
  "categoryId" : 4,
  "routineName" : "FINAL test"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-create_http_response"><a class="link" href="#resources-routine-create_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: http://localhost:8080/routine/22
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 302

{
  "responses" : [ {
    "routineId" : 18,
    "routineName" : "테스트 루틴123"
  }, {
    "routineId" : 19,
    "routineName" : "테스트 루틴444"
  }, {
    "routineId" : 20,
    "routineName" : "fianl test"
  }, {
    "routineId" : 22,
    "routineName" : "FINAL test"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-create_request_body"><a class="link" href="#resources-routine-create_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "categoryId" : 4,
  "routineName" : "FINAL test"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-create_response_body"><a class="link" href="#resources-routine-create_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "responses" : [ {
    "routineId" : 18,
    "routineName" : "테스트 루틴123"
  }, {
    "routineId" : 19,
    "routineName" : "테스트 루틴444"
  }, {
    "routineId" : 20,
    "routineName" : "fianl test"
  }, {
    "routineId" : 22,
    "routineName" : "FINAL test"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-create_response_fields"><a class="link" href="#resources-routine-create_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>responses[].routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>responses[].routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴명</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-routine-get"><a class="link" href="#resources-routine-get">루틴 정보 가져오기</a></h3>
<div class="paragraph">
<p>'GET' 요청을 사용해서 루틴 정보를 등록할 수 있다.</p>
</div>
<div class="sect3">
<h4 id="resources-routine-get_curl_request"><a class="link" href="#resources-routine-get_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/routine?routineId=5' -i -X GET \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-get_http_request"><a class="link" href="#resources-routine-get_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /routine?routineId=5 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-get_request_body"><a class="link" href="#resources-routine-get_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code></code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-get_http_response"><a class="link" href="#resources-routine-get_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 62

{
  "routineId" : 5,
  "routineName" : "명준 시크릿"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-get_response_body"><a class="link" href="#resources-routine-get_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "routineId" : 5,
  "routineName" : "명준 시크릿"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-routine-get_response_fields"><a class="link" href="#resources-routine-get_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루티명</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-add-exercise-routine"><a class="link" href="#resources-add-exercise-routine">루틴에 운동 정보 등록하기</a></h3>
<div class="paragraph">
<p>'POST' 요청을 사용해서 운동 정보를 루틴에 등록할 수 있다.</p>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_curl_request"><a class="link" href="#resources-add-exercise-routine_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/routine/exercise' -i -X POST \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json' \
    -d '{
  "routineId" : 5,
  "exerciseId" : 3
}'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_http_request"><a class="link" href="#resources-add-exercise-routine_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /routine/exercise HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080
Content-Length: 44

{
  "routineId" : 5,
  "exerciseId" : 3
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_request_body"><a class="link" href="#resources-add-exercise-routine_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "routineId" : 5,
  "exerciseId" : 3
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_http_response"><a class="link" href="#resources-add-exercise-routine_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 62

{
  "routineId" : 5,
  "routineName" : "명준 시크릿"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_response_body"><a class="link" href="#resources-add-exercise-routine_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "routineId" : 5,
  "routineName" : "명준 시크릿"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-exercise-routine_response_fields"><a class="link" href="#resources-add-exercise-routine_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루티명</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-get-routine-full-infromation"><a class="link" href="#resources-get-routine-full-infromation">루틴 상세 정보 가져오기</a></h3>
<div class="paragraph">
<p>'GET' 요청을 사용해서 루틴에 대한 모든 정보를 가져온다.</p>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_curl_request"><a class="link" href="#resources-get-routine-full-infromation_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/routine/exercise-list?routineId=5' -i -X GET \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_http_request"><a class="link" href="#resources-get-routine-full-infromation_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /routine/exercise-list?routineId=5 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_request_body"><a class="link" href="#resources-get-routine-full-infromation_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code></code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_http_response"><a class="link" href="#resources-get-routine-full-infromation_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 622

{
  "routineId" : 5,
  "routineName" : "명준 시크릿",
  "exerciseList" : [ {
    "exerciseId" : 2,
    "exerciseName" : "스쿼트",
    "exercisePartials" : [ "Leg" ],
    "exerciseMotions" : [ "Squat" ],
    "exerciseTool" : "Barbell"
  }, {
    "exerciseId" : 1,
    "exerciseName" : "벤치 프레스",
    "exercisePartials" : [ "Chest" ],
    "exerciseMotions" : [ "Press" ],
    "exerciseTool" : "Barbell"
  }, {
    "exerciseId" : 3,
    "exerciseName" : "데드 리프트",
    "exercisePartials" : [ "Back" ],
    "exerciseMotions" : [ "Raise" ],
    "exerciseTool" : "Barbell"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_response_body"><a class="link" href="#resources-get-routine-full-infromation_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "routineId" : 5,
  "routineName" : "명준 시크릿",
  "exerciseList" : [ {
    "exerciseId" : 2,
    "exerciseName" : "스쿼트",
    "exercisePartials" : [ "Leg" ],
    "exerciseMotions" : [ "Squat" ],
    "exerciseTool" : "Barbell"
  }, {
    "exerciseId" : 1,
    "exerciseName" : "벤치 프레스",
    "exercisePartials" : [ "Chest" ],
    "exerciseMotions" : [ "Press" ],
    "exerciseTool" : "Barbell"
  }, {
    "exerciseId" : 3,
    "exerciseName" : "데드 리프트",
    "exercisePartials" : [ "Back" ],
    "exerciseMotions" : [ "Raise" ],
    "exerciseTool" : "Barbell"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-routine-full-infromation_response_fields"><a class="link" href="#resources-get-routine-full-infromation_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴에 포함된 운동 정보</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[].exerciseId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 고유 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[].exerciseName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[].exercisePartials</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 적용 부위</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[].exerciseMotions</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 동작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>exerciseList[].exerciseTool</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">운동 사용 기구</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-create-routine-category"><a class="link" href="#resources-create-routine-category">운동 카테고리를 생성한다.</a></h3>
<div class="paragraph">
<p>'POST' 요청을 사용해서 루틴카테고리를 등록한다.</p>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_curl_request"><a class="link" href="#resources-create-routine-category_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/category' -i -X POST \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json' \
    -d '{
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest3"
}'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_http_request"><a class="link" href="#resources-create-routine-category_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /category HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080
Content-Length: 67

{
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest3"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_request_body"><a class="link" href="#resources-create-routine-category_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest3"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_http_response"><a class="link" href="#resources-create-routine-category_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: http://localhost:8080/category/21
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 455

[ {
  "categoryId" : 16,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest1"
}, {
  "categoryId" : 14,
  "categoryType" : "CUSTOM",
  "categoryName" : "제발123"
}, {
  "categoryId" : 15,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest"
}, {
  "categoryId" : 17,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest2"
}, {
  "categoryId" : 21,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest3"
} ]</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_response_body"><a class="link" href="#resources-create-routine-category_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>[ {
  "categoryId" : 16,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest1"
}, {
  "categoryId" : 14,
  "categoryType" : "CUSTOM",
  "categoryName" : "제발123"
}, {
  "categoryId" : 15,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest"
}, {
  "categoryId" : 17,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest2"
}, {
  "categoryId" : 21,
  "categoryType" : "CUSTOM",
  "categoryName" : "finalTest3"
} ]</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-create-routine-category_response_fields"><a class="link" href="#resources-create-routine-category_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].categoryId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].categoryName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].categoryType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 타입 : 커스텀(일반 유저 가능), 추천(관리자 가능)</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-add-routine-to-category"><a class="link" href="#resources-add-routine-to-category">루틴 카테고리에 루틴을 등록한다.</a></h3>
<div class="paragraph">
<p>'POST' 요청을 사용해서 루틴카테고리에 루틴을 등록한다.</p>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_curl_request"><a class="link" href="#resources-add-routine-to-category_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/category/routine' -i -X POST \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json' \
    -d '{
  "categoryId" : 7,
  "routineId" : 6
}'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_http_request"><a class="link" href="#resources-add-routine-to-category_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /category/routine HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080
Content-Length: 44

{
  "categoryId" : 7,
  "routineId" : 6
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_request_body"><a class="link" href="#resources-add-routine-to-category_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "categoryId" : 7,
  "routineId" : 6
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_http_response"><a class="link" href="#resources-add-routine-to-category_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 91

{
  "categoryId" : 7,
  "categoryType" : "CUSTOM",
  "categoryName" : "TEST CATEGORY"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_response_body"><a class="link" href="#resources-add-routine-to-category_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "categoryId" : 7,
  "categoryType" : "CUSTOM",
  "categoryName" : "TEST CATEGORY"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-add-routine-to-category_response_fields"><a class="link" href="#resources-add-routine-to-category_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 타입 : 커스텀(일반 유저 가능), 추천(관리자 가능)</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="resources-get-category-with-routines-info"><a class="link" href="#resources-get-category-with-routines-info">루틴 카테고리 상세정보를 가져온다.</a></h3>
<div class="paragraph">
<p>'GET' 요청을 사용해서 루틴카테고리 정보를 가져온다.</p>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_curl_request"><a class="link" href="#resources-get-category-with-routines-info_curl_request">Example request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code class="language-bash hljs" data-lang="bash">$ curl 'http://localhost:8080/category/routines?categoryId=7' -i -X GET \
    -H 'Content-Type: application/json;charset=UTF-8' \
    -H 'Accept: application/hal+json'</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_http_request"><a class="link" href="#resources-get-category-with-routines-info_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /category/routines?categoryId=7 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/hal+json
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_request_body"><a class="link" href="#resources-get-category-with-routines-info_request_body">Request body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code></code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_http_response"><a class="link" href="#resources-get-category-with-routines-info_http_response">Example response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/hal+json;charset=UTF-8
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Length: 254

{
  "categoryId" : 7,
  "categoryType" : "CUSTOM",
  "categoryName" : "TEST CATEGORY",
  "routineList" : [ {
    "routineId" : 5,
    "routineName" : "명준 시크릿"
  }, {
    "routineId" : 6,
    "routineName" : "테스트 루틴"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_response_body"><a class="link" href="#resources-get-category-with-routines-info_response_body">Response body</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code>{
  "categoryId" : 7,
  "categoryType" : "CUSTOM",
  "categoryName" : "TEST CATEGORY",
  "routineList" : [ {
    "routineId" : 5,
    "routineName" : "명준 시크릿"
  }, {
    "routineId" : 6,
    "routineName" : "테스트 루틴"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="resources-get-category-with-routines-info_response_fields"><a class="link" href="#resources-get-category-with-routines-info_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>categoryType</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리 타입 : 커스텀(일반 유저 가능), 추천(관리자 가능)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineList[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리에 포함된 루틴 정보</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineList[].routineId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>routineList[].routineName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">루틴 이름</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
<div id="footer">
<div id="footer-text">
Last updated 2019-10-29 18:48:55 +0900
</div>
</div>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.13.1/styles/github.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.13.1/highlight.min.js"></script>
<script>hljs.initHighlighting()</script>
</body>
</html>