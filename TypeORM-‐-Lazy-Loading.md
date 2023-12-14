# Lazy Loading이란?
TypeORM에서 관계를 정의할 때, 관계 필드에 Promise 타입을 사용하면 Lazy Loading을 활성화 할 수 있다.
```
  @OneToMany(() => Story, (story) => story.user, {
    cascade: true,
  })
  stories: Promise<Story[]>;
```

Lazy Loading이 활성화된 필드에 접근할 때, TypeORM은 해당 데이터를 DB에서 로드하게된다.

# Lazy Loading의 장점
Lazy Loading을 적용하면 필요하지 않은 데이터를 로드하지 않기 때문에 데이터베이스에 가해지는 부하를 줄일 수 있다. 또한 사용하지 않는 데이터를 메모리에 유지하지 않기 때문에 메모리 사용량을 최적화 할 수 있다.

# Lazy Loading의 단점
Lazy Loading의 대표적인 단점은 N+1 문제이다.  
각 엔티티에 대해 별도의 쿼리가 발생하게 되는데, 이로 인해 많은 수의 엔티티에 접근하는 경우 성능 저하가 발생할 수 있다.
![image](https://github.com/boostcampwm2023/iOS04-HeatPick/assets/51906365/8b7837cf-cae6-4846-ae52-a17a540d5c2a)  

# 성능 비교
TypeORM에서 Lazy Loading 을 적용하기 전, 실제로 eager loading과 lazy loading의 성능을 비교해보았다.

시나리오는 스토리 3개를 작성한 유저의 데이터를 검색을 통해 가져오는 상황으로 설정하였다.
![image](https://github.com/boostcampwm2023/iOS04-HeatPick/assets/51906365/684a82a6-3949-4ac9-a6f2-26513566ddbd)

측정 결과 eager loading의 경우 25.034ms, lazy loading의 경우 17.927ms의 시간이 소요된 것을 확인할 수 있었다.

이 차이는 유저의 수가 늘어날수록, 유저의 스토리 생성 개수가 늘어날수록 매우 커질것이라 예측되었고, 따라서 프로그램의 효율성을 위해 lazy loading을 적용하기로 결정하였다.


