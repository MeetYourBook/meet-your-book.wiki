## Github Wiki

팀원들과 이야기를 나누고 이번 프로젝트 진행 과정을 Github wiki에 기록하기로 했습니다.
Github Wiki란 Github 저장소에 연결된 독립적인 문서화 도구입니다. MarkDown을 지원하고 페이지 간 링크를 걸 수 있어서 프로젝트 가이드나 튜토리얼을 작성하는 공간으로 많이 사용됩니다.

![](images/Github%20Wiki%20문서화/file-20240805233226989.png)

이런 식으로 문서를 작성하고 page를 만들면

![](images/Github%20Wiki%20문서화/file-20240805233343935.png)

이렇게 페이지들이 생성됩니다. 추가적으로 오른쪽 하단에 wiki에 주소가 있는데 이 주소를 clone해서 다른 에디터에서 작성한 후 commit하고 push를 할 수도 있습니다. 그런데 문뜩 obsidian에서 wiki 문서를 쉽게 작성할 수 있지 않을까? 라는 생각이 들었습니다.


## Github Wiki를 옵시디언에서 작성하기


```
git clone https://github.com/MeetYourBook/meet-your-book.wiki.git
```

옵시디언에서 wiki를 편집하기 위해 wiki를 clone합시다. 

![](images/Github%20Wiki%20문서화/file-20240805234507005.png)

클론한 후 새로운 valut 경로를 클론한 폴더로 지정해줍니다. 그러면 wiki에 있는 MD 파일들이 옵시디언에 로딩 됩니다. 이제 쉽게 쓰려면 여기서 MD를 편집하고 터미널에서 commit,push 명령을 날리면 되지만 우리는 옵시디언을 쓰고있기 때문에 플러그인을 찾아봅시다. 옵시디언은 정말 많은 유저들이 플러그인 제작에 노력을 기울이고 있기 때문에 git과 관련된 플러그인은 아마 100% 있을겁니다.

![](images/Github%20Wiki%20문서화/file-20240806000030058.png)

커뮤니티 플러그인에서 Git이라는 플러그인을 검색하고 설치후에 활성화 해줍시다. 그리고 `cmd + p` 를 눌러서 `open source control view` 라는 명령어를 찾고 누르면 우리가 IDE에서 자주 보던 git 사이드바가 나타납니다. 이걸 이용하면 굳이 터미널로 가지 않고도 wiki에 쉽게 push를 날릴 수 있을겁니다. 

![](images/Github%20Wiki%20문서화/file-20240806000432805.png)

그런데 한가지 더 문제가 있습니다. 옵시디언에서 이미지를 업로드하면 위 사진처럼 링크가 생기는데 
`![[images.png]]` 라는 형식은 Github wiki에서 인식을 못하기 때문에 앞에 !가 없어야 합니다. 이미지도 자유롭게 업로드하기 위해서 조금만 더 설정을 해줍시다.


![](images/Github%20Wiki%20문서화/스크린샷%202024-08-06%20오전%2012.10.29.png)

`cmd + ,` 를 누르고 옵시디언 설정창에 들어가서 위 사진처럼 옵션을 수정해줍시다.

![](images/Github%20Wiki%20문서화/file-20240806001256885.png)

그리고 다시 커뮤니티 플러그인에 들어가서 Custom Attachment Location이라는 플러그인을 다운받고 플러그인 설정에 들어가서 Location for New Attachments의 경로를 `./images/$(filename)`으로 변경해줍시다. 그러면 이제 이미지를 포함한 모든 attachment가 `/images` 안에 저장되게 됩니다. 추가로 깃헙 위키도 용량 제한이 있기 때문에(아마도?) 이미지 압축  플러그인이 있다면 적용해서 commit을 하면 좋을 것 같습니다. 위 설정들을 모두 마치면 이미지를 복사해서 옵시디언에 붙여넣어도 링크 문제가 생기지 않게 됩니다. (image 파일도 꼭 commit을 해줘야 합니다!) 
쓰다 보니깐 내용이 조금 길어졌습니다. 이미지 관리에서 골치아팠는데 애초에 Obsidian이 Local기반 프로그램이기 때문에 꼭 Github Wiki를 위한 문서작성이 아니라도 한 번씩 머리를 아프게 합니다. 팀원들이 이 글을 보고 wiki 작성을 열심히 했으면 좋겠네요.
