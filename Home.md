Welcome to the kusitms8dev_Server wiki!

API 명세서

### BASE URL : http://3.37.7.7:3000

## User
* [`/user/login` - 로그인](로그인)
* [`/user/register` - 회원가입](회원가입)
* [`/user/register/check?email={email}` - 이메일 중복확인](이메일중복확인)

## Board
* [`/board` - 게시글 작성](게시글작성)
* [`/board?user={u_idx}&category={category}` - 게시판 조회](게시판조회)
* [`/board/{b_idx}` - 게시글 조회](게시글조회)
* [`/board/scrap` - 게시글 스크랩 변경](게시글스크랩변경)
* [`/board/like` - 게시글 좋아요(공감) 변경](게시글좋아요(공감)변경)

## Report
* [`/report` - 파견보고서 리스트 조회](파견보고서리스트조회)
* [`/report/{r_idx}` - 파견보고서 조회](파견보고서조회)
* [`/report/statistics` - 파견현황 통계조회](파견현황통계조회)

## Comment
* [`/comment` - 댓글 작성](댓글작성)
* [`/comment/like` - 댓글 좋아요(공감) 변경](댓글좋아요(공감)변경)

## Scrap
* [`/scrap?user={u_idx}` - 스크랩 항목 조회](스크랩항목조회)

## Like
* [`/like?user={u_idx}` - 공감한 글 조회](공감한글조회)