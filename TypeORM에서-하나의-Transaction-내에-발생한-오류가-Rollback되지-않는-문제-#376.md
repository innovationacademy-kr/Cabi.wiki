# 1. 현재 상황           

<br/><br/>

## 발생하는 문제           

<br/>

/v3/api/lent/:cabinet_id API로 대여를 요청할 때 대여가 가능한 상황이라면
1. lent table에 값을 추가한다. 
2. 현재 상태에 따라 다음 상태를 업데이트 하는 동작이 수행된다. 
3. 해당 대여 요청으로 캐비넷이 꽉차거나 이미 만료 시간이 설정된 사물함을 대여하게 되면 만료시간을 설정하는 동작이 이루어진다. 

즉, 하나의 API에서 DB에 업데이트 되는 정보가 2가지 이상이므로  `Consistency`가 깨지는 문제가 발생할 수 있습니다.
ex) ⚠️ 1번 요청은 성공을 했는데 2번 요청을 수행하다가 오류가 발생하면 상태가 변경되지 않은 상태로 대여 기록이 남아있는 문제가 발생.    

<br/><br/>

## 문제 해결 방법   

이 문제를 해결하기 위해 위 일련의 과정을 하나의 `Transaction`으로 묶어 도중에 하나의 요청이라도 실패를 하게 되면 변경사항을 모두 `Rollback`을 시키도록 해결하려고 했습니다. 그러나....    

<br/><br/><br/>


# 2. 요청 수행 결과가 Rollback되지 않는다?!  

<br/>

## 기존 코드
`async createMany(users: User[]) {`
  `const queryRunner = this.dataSource.createQueryRunner();`

  `await queryRunner.connect();`
  `await queryRunner.startTransaction();`
  `try {`
    `await queryRunner.manager.save(users[0]);`
    `await queryRunner.manager.save(users[1]);`

    `await queryRunner.commitTransaction();`
  `} catch (err) {`
    `// since we have errors lets rollback the changes we made`
    `await queryRunner.rollbackTransaction();`
  `} finally {`
    `// you need to release a queryRunner which was manually instantiated`
    `await queryRunner.release();`
  `}`
`}`
