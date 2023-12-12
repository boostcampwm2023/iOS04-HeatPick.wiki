## 🖼️ 배경
- 부스트캠프에서 학습한 내용을 최대한 활용 가능할 것
- 같은 화면을 나누어서 개발 하더라도 서로 영향을 받지 않아야 함
- 재사용 가능할 것
- 각 계층간의 느슨한 연결
- 확실한 책임 분리

## ✅ 결정
- RIBs
![1_XJ6AbpyQ363r2SSAzwlTqA](https://github.com/boostcampwm2023/iOS04-HeatPick/assets/71696675/2a129194-e6fd-4310-b5ce-a4f34c18c47d)


## 🤷🏻 이유
- 프로토콜를 사용하여 추상화
- composite 패턴으로 다양한 조합 가능
- 각 객체마다 단일 책임을 지기 때문에 코드 유지보수성과 가독성 향상

## 🤔 우려되는 점
- 러닝커브가 높다
- RIBs는 RxSwift가 포함되어 있는데 외부 라이브러리를 사용하면 안된다는 제한사항이 있다.
  - RxSwift를 걷어내고 Combine으로 대체된 ModernRIbs 사용
