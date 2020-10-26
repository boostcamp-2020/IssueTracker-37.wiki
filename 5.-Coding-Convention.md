### 코딩 컨벤션

- 상수는 영문 대문자 스네이크 표기법을 사용
- 변수, 함수에는 카멜 케이스를 사용한다.
- 외부 모듈과 내부모듈을 구분하여 사용한다. 외부모듈과 내부모듈 선언시 공백으로 구분한다.
```
   const express = require('express');
   const cors = require('cors');
   
   const User = require('../model/user');
   const Post = require('../model/post');
```