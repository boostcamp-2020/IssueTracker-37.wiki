# 2020-11-10 데일리 스크럼🕙

## 전날 한 일
**`J059 김학준`**
- 이슈생성 페이지 구현
- 로직을 페이지 단에 작성하여 뷰와 로직을 분리

**`J098 송원석`**
- 라벨 생성 페이지 구현
- 관련 컴포넌트(LabelItem, LabelForm 등) 구현
- 페어프로그래밍
- ImgTitleCount props 추가
- 

**`J118 오지훈`**
- Issue 생성 페이지 구현
- react Hooks API 학습

**`J149 이수민`**
- 라벨 생성 페이지 구현
- 관련 컴포넌트(LabelItem, LabelForm 등) 구현
- 페어프로그래밍
- Dropdown 리팩토링 - DropdownButton 컴포넌트 구현
- 버그 수정


## 오늘 할 일
**`J059 김학준`**

- 팀원들과 상의후 필요한 훅 작성
- 이슈생성 페이지 마무리 API 연결. 
- 코드 리펙토링

**`J098 송원석`**
- 라벨 생성 구현
- milestone 페이지 구현

**`J118 오지훈`**
- 코드 리팩토링
- 이슈 생성 페이지 마무리
- 이슈 상세 페이지 일부 구현

**`J149 이수민`**
- 라벨 생성 페이지에서 LabelForm 재사용하여 생성 폼 구현 및 작동 테스트
- DropdownButton 리팩토링 완료하기
- milestone 페이지 구현

## Issue
- ImgTitle (Img + Span) vs ImgTitleCount(SVG + Span + ?Span)
    - ImgTitle : 이미지 + 제목
    - ImgTitleCount : 이모티콘 + 제목 + count(displayCount: 'none' 주면 사라짐)