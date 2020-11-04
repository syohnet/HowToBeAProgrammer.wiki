번역 프로젝트에 기여해주셔서 감사합니다.:tada:
전체 article 이 모두 번역된 후에, 원 repository 에 PR 하여 반영됩니다.   
참고. [braydie/HowToBeAProgrammer - Translations of the Guide ](https://github.com/braydie/HowToBeAProgrammer/issues/45)

- 첫 Contribution 이라면, 아래 아티클을 읽어보세요. 본 가이드에서는 Git 사용 세부 내용을 포함하고 있지 않습니다. 
  - [First Contribution 첫 기여 (한글 번역본)](https://github.com/firstcontributions/first-contributions/blob/master/translations/README.ko.md)
  - [OpenSource Guide(한글 번역본)](http://opensource.guide/ko/)


## 번역 진행 가이드
1. 저장소(Repository) Fork 합니다.
2. 번역할 아티클을 Translation issue 로 등록합니다. 
   - 이미 작업 중인 아티클인지 먼저 확인해주세요. 중복 작업을 피하고 충돌(conflict) 방지를 위해서입니다.
     - 만약 내가 번역하려고 하는 article 이 등록되어 있다면, `예상완료일자`가 지났는지 확인해주세요. 예상완료일자가 지났다면, 이슈할당자(Assignee)에게 comment로 작업 중인지 물어봐주세요. 작업 중이 아니라면 같은 제목으로 새롭게 이슈를 생성하시면 됩니다.
     - 작업 중이지 않은 이전 이슈는 maintainer가 close합니다.
  - Translation issue template 을 선택해, 가이드에 맞게 적어주세요. 
3. [wiki 용어집]()을 참고하여 작업을 진행합니다. 
4. Kr branch 에 PR 합니다. 
5. PR 리뷰에 맞게 작업 내용을 수정합니다. 
6. PR 반영 완료 

---
## 번역본 교정
- 번역본을 교정하는 기여도 받습니다.
- 번역 진행 가이드와 순서는 같습니다. 

---
## Pull Request하는 방법
- PR 한 후에 Maintainer가 리뷰한 후 내용 수정을 요청할 수 있습니다. (참고.[PR을 업데이트 하는 방법](https://pandas-docs.github.io/pandas-docs-travis/development/contributing.html#updating-your-pull-request))

### PR 전 확인해주세요 
- PR 관련한 [issue를 먼저 생성]()해주세요.
- 중복된 PR 이 없는지 확인해주세요.
- 작업파일명은 repository의 파일명은 같게 해주세요.

### 모든 PR은
- PR 내용에는 `#이슈 번호` 를 포함해 적어주세요. 
- Maintainer가 수정할 수 있도록 `Allow edits from maintainers` 항목을 체크해주세요. 
<img src="image/pr-check-allow-edits-from-maintainers-option.png" alt="Check Allow edits from maintainers" height="480">

---
참고자료. 
- [첫 기여하기 by firstcontributions](https://github.com/firstcontributions/first-contributions/blob/master/translations/README.ko.md)
- [Github Guide - Creating a pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)
- [pandas - contributing guide](https://pandas-docs.github.io/pandas-docs-travis/development/contributing.html#updating-your-pull-request)