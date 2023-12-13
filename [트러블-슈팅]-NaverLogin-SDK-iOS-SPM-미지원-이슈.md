## 🖼️ 배경
- #9
- Tuist 사용으로 인한 Cocoapods 사용 불가

## 🫠 트러블
- NaverLogin-SDK-iOS를 네이버측에서 SPM에선 지원해주지 않고 Cocoapods로만 지원해줌


## 🏃🏻 시도했던 방법
- Tuist에서 Cocoapods을 사용할 수 있는 방법을 찾아보았으나 Tuist가 3.x 버전으로 넘어오면서 더 이상 지원해주지 않음
  - 별도의 podfile을 작성하여 pod을 적용시키면 가능하다는 글 발견

## ✅ 솔루션
- 이슈를 찾아보니 임시방편으로 다른 사용자 분이 SPM으로 감싸준 것을 발견하여 사용
- [임시방편으로 사용할 NaverLogin-SDK-iOS-SPM](https://github.com/kyungkoo/naveridlogin-ios-sp)
- 이제는 공식적으로 지원을 해준다고 합니다 ,,,,,  
<img width="826" alt="스크린샷 2023-12-13 오후 3 17 11" src="https://github.com/boostcampwm2023/iOS04-HeatPick/assets/71696675/defc8008-9dc0-47ee-8c00-10d66f33edec">



## 🔗 참고자료
- [NaverLogin-SDK-iOS SPM 미지원 이슈](https://github.com/naver/naveridlogin-sdk-ios/issues/21)
- [Tuist에서 외부라이브러리 가져오기](https://cheonsong.tistory.com/17)