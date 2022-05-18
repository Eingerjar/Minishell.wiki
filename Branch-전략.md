# Branch 전략

회의를 통해서 git flow 방식으로 진행을 하기로 했습니다.
![99CD994C5E69CCF223](https://user-images.githubusercontent.com/26912254/168967672-a6838f25-e111-4a58-b926-6954c8f1b08f.png)

위와 같은 5가지 브랜치를 사용하여 운영하게 됩니다.   

`master` : 중심이되는 브랜치로 실제로 배포가 이루어지고 있는 브랜치 입니다.   
`develop` : 개발자들이 이 브랜치를 기준으로 기능들을 개발한 후 합(Merge)칩니다.   
`feature` : 단위 기능을 개발하는 브랜치로 개발이 완료되면 develop로 합칩니다.   
`release` : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치 입니다.   
`hotfix` : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치 입니다.   

5가지 브랜치 중에 Minishell프로젝트에서 필요한 브랜치만을 선택하고 추가적으로 필요한 study브랜치를 만들기로 하였다.   

`master` : 설명은 위와 같음.   
`develop` : 설명은 위와 같음.   
`study` : 미니쉘을 만들면서 공부한 내용을 저장하는 브랜치(master branch와 별개로 운영됨).  
`feature` : 설명은 위와 같음.   
`hotfix` : 설명은 위와 같음.   

위와같은 브랜치를 사용하여 진행할 예정입니다.